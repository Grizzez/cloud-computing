# Storingsmelder
Enzo Antheunis
Een klein meldingensysteem voor storingen. Je meldt een storing via een
formulier, je ziet de openstaande meldingen in een lijst, en je sluit ze af als
ze opgelost zijn.

Deze applicatie is het startpunt voor **Cloud computing (B-UCLL-MGN13A)**. Je
werkt er het hele semester mee. De applicatie zelf verandert bijna niet, wat
verandert is hoe en waar ze draait.

---

## Wat er in deze repo zit

```
app.py              de applicatie
requirements.txt    de pakketten die ze nodig heeft
templates/          de HTML van de webpagina
Dockerfile          bouwt het image van de applicatie
compose.yaml        start applicatie en database lokaal met Docker Compose
k8s/                de Kubernetes-manifests (zie "Op Kubernetes zetten")
oefening/           oefenbestanden uit de labo's (whoami), niet nodig voor de applicatie
cluster/            Traefik installeren zonder helm op je eigen pc (zie "Traefik installeren")
```

---

## Wat de applicatie nodig heeft

| | |
|---|---|
| Python | 3.11 of hoger |
| Pakketten | staan in `requirements.txt` |
| Poort | 8000, tenzij je `PORT` anders instelt |

## Instellingen

Alles wordt geregeld met environment variables. Er staat niets vast in de code,
en er is geen configuratiebestand dat je moet aanpassen.

| Variabele | Standaard | Wat het doet |
|---|---|---|
| `DATABASE_URL` | leeg | Leeg betekent opslaan in een SQLite-bestand. Vul je hier een PostgreSQL-adres in, dan gebruikt de applicatie die database |
| `SQLITE_PAD` | `/data/storingen.db` | Waar het SQLite-bestand komt te staan |
| `APP_TITEL` | `Storingsmelder` | De titel bovenaan de pagina |
| `PORT` | `8000` | De poort waarop de applicatie luistert |

### Twee standen

De applicatie draait met of zonder aparte database.

**Zonder `DATABASE_URL`** schrijft ze naar een SQLite-bestand. Dat werkt meteen
en je hebt niets anders nodig. Let op waar dat bestand terechtkomt, want daar
kom je later op terug.

**Met `DATABASE_URL`** praat ze met PostgreSQL. Bijvoorbeeld:

```
DATABASE_URL=postgresql://storing:geheim@db:5432/storingen
```

Je hoeft de tabel niet zelf aan te maken. De applicatie doet dat bij het
opstarten als ze nog niet bestaat.

---

## Controleren of ze draait

Naast de gewone pagina is er een adres dat kort antwoordt of alles in orde is:

```
GET /health
```

Draait alles, dan krijg je `{"status": "ok", ...}` met code 200. Kan de
applicatie haar database niet bereiken, dan krijg je code 503. Dat adres komt
later in het semester nog van pas.

---

## Wat je er dit semester mee doet

| Blok | Wat je doet |
|---|---|
| Week 1 tot 4 | Je zet deze applicatie in een container en laat ze samen met een database draaien |
| Week 5 tot 9 | Je zet diezelfde applicatie op een Kubernetes-cluster en maakt ze bereikbaar in je browser |
| Week 10 tot 11 | Je laat een pipeline het image bouwen en klaarzetten |

Je begint dus nooit opnieuw. Elke opdracht bouwt verder op de vorige.

---

## Deze repo is van jou

Je hebt hem gemaakt vanaf het sjabloon, dus dit is jouw kopie. Werk erin, commit
elke les, en push. Indienen doe je met de link naar een commit. Hoe dat precies
gaat, staat in de opdrachtbundel op Toledo.

## Op Kubernetes zetten

De applicatie draait op een Kubernetes-cluster, samen met een PostgreSQL-database.
De cluster haalt het image zelf op uit GitHub Container Registry, je hoeft dus
niets te bouwen.

### Wat je nodig hebt

- Een draaiende Kubernetes-cluster met een standaard StorageClass. Getest op Docker Desktop (kind, Kubernetes 1.36.1, één node). Controleer met `kubectl get storageclass`: daar hoort er een als `(default)` te staan.
- `kubectl`, verbonden met die cluster. Controleer met `kubectl get nodes`: de node hoort op `Ready` te staan.
- Traefik als Ingress controller. Zie hieronder hoe je die installeert.
- Git, om de repo te clonen.

### Wat er in `k8s/` staat

| Bestand | Wat het doet |
|---|---|
| `configmap.yaml` | ConfigMap `app-config`: alle instellingen die niet geheim zijn (titel, databasenaam, gebruikersnaam, hostnaam van de database) |
| `secret.example.yaml` | Voorbeeld van het Secret `db-secret`, met een lege waarde. Hieruit maak je `secret.yaml` |
| `secret.yaml` | **Staat niet in deze repo.** Het echte Secret met het databasewachtwoord. Dit maak je zelf aan, zie hieronder |
| `deployment.yaml` | Deployment `storingsmelder`: twee Pods met het image `ghcr.io/grizzez/storingsmelder:1.1` op poort 8000 |
| `service.yaml` | Service `storingsmelder`: vast aanspreekpunt op poort 80, stuurt door naar poort 8000 van de Pods |
| `db-deployment.yaml` | Deployment `db`: één Pod met `postgres:18`, met strategie `Recreate` |
| `db-service.yaml` | Service `db`: maakt de database bereikbaar op poort 5432 onder de naam `db` |
| `db-pvc.yaml` | PersistentVolumeClaim `db-data`: 1 GiB permanente opslag voor de database |
| `ingress.yaml` | Ingress `storingsmelder`: maakt de applicatie bereikbaar op `storingen.localhost` via Traefik |

In de manifests staat geen enkel wachtwoord meer. De Deployments verwijzen alleen
naar de ConfigMap en het Secret.

De applicatie vindt haar database **op naam**. `DATABASE_URL` wordt in
`deployment.yaml` opgebouwd uit losse stukken:

```
postgresql://$(POSTGRES_USER):$(POSTGRES_PASSWORD)@$(DB_HOST):5432/$(POSTGRES_DB)
```

Gebruiker, databasenaam en host (`db`, de naam van de database-Service) komen uit
de ConfigMap, alleen het wachtwoord komt uit het Secret. Zo staat elke waarde
maar op één plaats. Er staat geen namespace in de manifests, dus alles werkt in
elke namespace waarin je het toepast.

### Traefik installeren

De applicatie is bereikbaar op **http://storingen.localhost**. Daarvoor moet er
een Ingress controller draaien. Ik gebruik Traefik. Die hoort bij de cluster en
niet bij de applicatie, daarom staat hij niet in `k8s/`. Je installeert hem één
keer per cluster:

```powershell
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm install traefik traefik/traefik --namespace traefik --create-namespace --wait
```

Controleer met `kubectl get ingressclass`. Daar hoort `traefik` te staan.

Op mijn laptop blokkeert Windows (Smart App Control) `helm.exe`. Daarom heb ik
Helm in de cluster zelf laten draaien, als een Job die dezelfde drie commando's
uitvoert:

```powershell
kubectl apply -f cluster/traefik-installeren.yaml
kubectl logs -n kube-system job/traefik-installeren -f
kubectl delete -f cluster/traefik-installeren.yaml
```

Wacht tot de logs `STATUS: deployed` tonen voor je het laatste commando doet.
Dat ruimt de Job en zijn rechten op, Traefik blijft staan. Werkt `helm` bij jou
gewoon, gebruik dan de drie helm-commando's hierboven.

### Opzetten

**1. Repo clonen**

```powershell
git clone https://github.com/Grizzez/cloud-computing.git
cd cloud-computing
```

**2. Het Secret aanmaken.** Dit moet je eerst doen, zonder dit bestand start de
database niet.

```powershell
Copy-Item k8s/secret.example.yaml k8s/secret.yaml
```

Open `k8s/secret.yaml` en vul een wachtwoord in bij `POSTGRES_PASSWORD`, tussen
de aanhalingstekens. Gebruik alleen letters en cijfers: tekens zoals `@`, `:` of
`/` breken de `DATABASE_URL`. Dit bestand staat in `.gitignore` en gaat dus
nooit naar GitHub.

**3. Alles toepassen**

```powershell
kubectl create namespace proef
kubectl apply -f k8s/ -n proef
```

`kubectl apply` past de bestanden in alfabetische volgorde toe. Daardoor wordt
`secret.example.yaml` eerst toegepast en meteen daarna overschreven door jouw
`secret.yaml`. Dat is de bedoeling.

**4. Wachten tot alles draait**

```powershell
kubectl rollout status deployment/storingsmelder -n proef
kubectl get pods -n proef
kubectl get pvc -n proef
```

Je hoort drie Pods op `Running` te zien (één `db`, twee `storingsmelder`) en de
claim `db-data` op `Bound`.

Zie je in het begin even `CrashLoopBackOff` of `CreateContainerConfigError`? Dat
is normaal. De Deployments bestaan heel even voor de ConfigMap en het Secret, en
de applicatie stopt als de database nog niet klaar is. Kubernetes start alles
vanzelf opnieuw. Wacht een halve minuut.

### Controleren

Open **http://storingen.localhost** in je browser. Bovenaan staat de titel uit de
ConfigMap, "Enzo Storingsmelder (Kubernetes)". Een `port-forward` is niet meer
nodig, het verkeer loopt via Traefik op poort 80.

Krijg je vlak na het opstarten een `503`, dan draait de applicatie nog niet.
Wacht een halve minuut en ververs.

Met curl moet je de hostnaam zelf meegeven, want Windows en curl weten niet dat
`.localhost` naar je eigen pc wijst. De browser weet dat wel:

```powershell
curl.exe -H "Host: storingen.localhost" http://localhost/health
```

Je hoort dit te krijgen:

```
{"opslag":"PostgreSQL","status":"ok"}
```

### Opslag

De database bewaart haar data op een PersistentVolumeClaim, gemount op
`/var/lib/postgresql` (het pad dat Docker Hub aanraadt voor PostgreSQL 18).

- Wordt de database-Pod vervangen, bijvoorbeeld met
  `kubectl delete pod -l app=db -n proef`, dan blijven de meldingen bewaard.
- `kubectl delete -f k8s/` verwijdert ook de claim, want `db-pvc.yaml` staat in
  die map. De StorageClass van Docker Desktop heeft reclaim policy `Delete`, dus
  dan is de data definitief weg.
- De database-Deployment gebruikt strategie `Recreate`: de oude Pod stopt eerst,
  daarna start de nieuwe. Zo draaien er nooit twee PostgreSQL-servers tegelijk
  op dezelfde datamap.
- PostgreSQL stelt het wachtwoord alleen in bij de eerste start. Verander je later
  het wachtwoord in `secret.yaml`, dan moet je de claim verwijderen
  (`kubectl delete pvc db-data`) en opnieuw beginnen, anders krijg je
  `password authentication failed`.

### Opruimen

```powershell
kubectl delete namespace proef
```

Dat verwijdert de namespace en alles wat erin staat, ook de claim en de data.

---

## Lokaal met Docker Compose

Wil je zonder cluster werken, dan kan dat nog met Docker Compose. Docker Desktop
moet draaien.

```powershell
Copy-Item .env.example .env
```

Vul in `.env` de gegevens voor PostgreSQL in. Dit bestand gaat niet mee naar
GitHub. Start daarna:

```powershell
docker compose up -d --build
```

De applicatie staat dan op [http://localhost:8000](http://localhost:8000).
Stoppen doe je met `docker compose down`. De databasegegevens blijven bewaard in
het volume, zolang je geen `docker compose down -v` gebruikt.
