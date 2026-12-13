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

- Een draaiende Kubernetes-cluster. Getest op Docker Desktop (kind, Kubernetes 1.36.1, één node).
- `kubectl`, verbonden met die cluster. Controleer met `kubectl get nodes`: de node hoort op `Ready` te staan.
- Git, om de repo te clonen.

### Wat er in `k8s/` staat

| Bestand | Wat het doet |
|---|---|
| `deployment.yaml` | Deployment `storingsmelder`: twee Pods met het image `ghcr.io/grizzez/storingsmelder:1.1` op poort 8000 |
| `service.yaml` | Service `storingsmelder`: vast aanspreekpunt op poort 80, stuurt door naar poort 8000 van de Pods |
| `db-deployment.yaml` | Deployment `db`: één Pod met `postgres:18` |
| `db-service.yaml` | Service `db`: maakt de database bereikbaar op poort 5432 onder de naam `db` |

De applicatie vindt haar database **op naam**. In `DATABASE_URL` staat als host
`db`, de naam van de database-Service. Kubernetes vertaalt die naam via DNS naar
de juiste Pod, ook als die Pod vervangen wordt en een nieuw IP-adres krijgt. Omdat
er geen namespace in de manifests staat, werkt dat in elke namespace waarin je ze
toepast.

### Opzetten

```powershell
git clone https://github.com/Grizzez/cloud-computing.git
cd cloud-computing
kubectl create namespace proef
kubectl apply -f k8s/ -n proef
```

Wacht tot alles draait:

```powershell
kubectl rollout status deployment/storingsmelder -n proef
kubectl get pods -n proef
```

Je hoort drie Pods op `Running` te zien: één `db` en twee `storingsmelder`.

Zie je bij `storingsmelder` een paar herstarts of even `CrashLoopBackOff`? Dat is
normaal. De applicatie maakt bij het opstarten haar tabel aan en stopt als de
database nog niet klaar is. Kubernetes start ze vanzelf opnieuw, en zodra
PostgreSQL draait, blijft ze draaien. Wacht een halve minuut.

### Controleren

De Services zijn alleen binnen de cluster bereikbaar. Open daarom een tunnel naar
je eigen computer. Dit commando blijft draaien, laat het venster open:

```powershell
kubectl port-forward service/storingsmelder 8000:80 -n proef
```

In een tweede PowerShell-venster:

```powershell
curl.exe http://localhost:8000/health
```

Je hoort dit te krijgen:

```
{"opslag":"PostgreSQL","status":"ok"}
```

`PostgreSQL` betekent dat de applicatie echt met de database in de cluster
praat. Open daarna [http://localhost:8000](http://localhost:8000) in je browser
en meld een storing.

### Opruimen

```powershell
kubectl delete namespace proef
```

Dat verwijdert de namespace en alles wat erin staat.

### Goed om te weten

- Het databasewachtwoord staat nog rechtstreeks in `db-deployment.yaml` en in
  `DATABASE_URL` in `deployment.yaml`. Dat is voor deze opdracht toegestaan en
  wordt in opdracht 3 naar een Kubernetes Secret verplaatst.
- De database heeft nog geen permanente opslag. Wordt de `db`-Pod vervangen, dan
  zijn de meldingen weg. Ook dat komt in opdracht 3.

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
