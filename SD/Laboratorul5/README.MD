# LAB 5 – Modelarea Dashboard-ului și definirea API-ului

## Scopul laboratorului

Scopul acestui laborator este modelarea datelor și definirea API-ului HTTP pentru aplicația Personal Investment Dashboard. În cadrul laboratorului sunt descrise entitățile principale, relațiile dintre acestea, endpoint-urile necesare, modelele de cereri și răspunsuri, precum și generarea documentației OpenAPI.

Se păstrează deciziile arhitecturale stabilite în laboratoarele 1–4, inclusiv utilizarea unui furnizor extern de date bursiere, procesul de colectare a datelor și mecanismul de cache.

Fluxul general al proiectului este:

`Data model → Endpoints → Source definitions → OpenAPI → Client flow`

---

# 1. Descrierea modelului de date

## 1.1. Entitățile principale

Pentru funcționarea aplicației Personal Investment Dashboard sunt necesare următoarele entități:

| Entitate | Descriere |
|---|---|
| Stock | Reprezintă o acțiune disponibilă pe piață. |
| PriceSnapshot | Păstrează ultimul preț acceptat pentru fiecare acțiune. |
| DailyPriceBar | Păstrează istoricul zilnic al prețurilor. |
| Watchlist | Reprezintă lista privată de acțiuni a utilizatorului. |
| WatchlistItem | Reprezintă o acțiune adăugată în Watchlist. |
| SyncRun | Înregistrează procesele de sincronizare cu furnizorul extern de date. |

## 1.2. Descrierea entităților și a câmpurilor

### 1. Stock

Entitatea Stock conține informațiile despre acțiunile disponibile în sistem.

| Câmp | Semnificație | Exemplu | Valoare lipsă |
|---|---|---|---|
| stock_id | Identificator unic al acțiunii | stk_001 | Nu este permisă |
| symbol | Simbol bursier | AAPL | Nu este permisă |
| name | Denumirea companiei | Apple Inc. | Nu este permisă |
| exchange | Bursa la care este listată | NASDAQ | Nu este permisă |
| currency | Moneda utilizată | USD | Nu este permisă |
| sector | Domeniul de activitate | Technology | Poate lipsi |
| active | Indică dacă acțiunea este activă | true | Nu este permisă |
| instrument_type | Tipul instrumentului | COMMON_STOCK | Nu este permisă |
| updated_at | Data ultimei actualizări | 2026-12-01T15:00:00Z | Nu este permisă |

### 2. PriceSnapshot

Entitatea PriceSnapshot păstrează ultima observație de preț acceptată pentru o acțiune.

| Câmp | Semnificație | Exemplu | Valoare lipsă |
|---|---|---|---|
| price_id | Identificator unic | px_9001 | Nu este permisă |
| stock_id | Acțiunea asociată | stk_001 | Nu este permisă |
| price | Ultimul preț acceptat | 201.25 | Poate lipsi |
| currency | Moneda prețului | USD | Nu este permisă |
| provider_time | Ora furnizată de provider | 2026-12-01T15:00:00Z | Nu este permisă |
| accepted_at | Ora acceptării în sistem | 2026-12-01T15:00:03Z | Nu este permisă |
| source | Sursa datelor | Market Data Provider | Nu este permisă |
| market_status | Starea pieței | OPEN | Poate lipsi |
| active | Indică dacă observația este acceptată | true | Nu este permisă |

Dacă prețul nu este disponibil sau datele sunt prea vechi, sistemul returnează valoarea `null`, nu valoarea zero.

### 3. DailyPriceBar

Entitatea DailyPriceBar păstrează istoricul prețurilor pentru fiecare acțiune.

| Câmp | Semnificație | Exemplu | Valoare lipsă |
|---|---|---|---|
| bar_id | Identificator unic | bar_1001 | Nu este permisă |
| stock_id | Acțiunea asociată | stk_001 | Nu este permisă |
| interval_start | Începutul intervalului | 2026-12-01T00:00:00Z | Nu este permisă |
| open | Prețul de deschidere | 200.10 | Poate lipsi |
| high | Prețul maxim | 201.40 | Poate lipsi |
| low | Prețul minim | 199.80 | Poate lipsi |
| close | Prețul de închidere | 201.25 | Poate lipsi |
| volume | Volumul tranzacțiilor | 125000 | Poate lipsi |
| currency | Moneda | USD | Nu este permisă |
| provider_time | Timpul furnizorului | 2026-12-01T15:00:00Z | Nu este permisă |
| accepted_at | Momentul acceptării | 2026-12-01T15:00:04Z | Nu este permisă |

### 4. Watchlist

Watchlist reprezintă lista privată de acțiuni a utilizatorului.

| Câmp | Semnificație | Exemplu | Valoare lipsă |
|---|---|---|---|
| watchlist_id | Identificatorul listei | wl_501 | Nu este permisă |
| owner_subject | Identificatorul utilizatorului autentificat | usr_abc123 | Nu este permisă |
| name | Numele listei | My Watchlist | Nu este permisă |
| created_at | Data creării | 2026-11-01T10:00:00Z | Nu este permisă |
| updated_at | Data ultimei modificări | 2026-12-01T15:00:00Z | Nu este permisă |

### 5. WatchlistItem

WatchlistItem reprezintă o acțiune adăugată în lista utilizatorului.

| Câmp | Semnificație | Exemplu | Valoare lipsă |
|---|---|---|---|
| watchlist_item_id | Identificator unic | wli_7001 | Nu este permisă |
| watchlist_id | Lista asociată | wl_501 | Nu este permisă |
| stock_id | Acțiunea adăugată | stk_001 | Nu este permisă |
| added_at | Data adăugării | 2026-12-01T15:05:00Z | Nu este permisă |
| position | Poziția în listă | 1 | Nu este permisă |

### 6. SyncRun

SyncRun înregistrează procesele de sincronizare realizate de Collector cu furnizorul extern de date.

| Câmp | Semnificație | Exemplu | Valoare lipsă |
|---|---|---|---|
| sync_run_id | Identificatorul sincronizării | sync_300 | Nu este permisă |
| provider | Furnizorul de date | Market Data Provider | Nu este permisă |
| started_at | Începutul sincronizării | 2026-12-01T15:00:00Z | Nu este permisă |
| finished_at | Sfârșitul sincronizării | 2026-12-01T15:00:05Z | Poate lipsi |
| status | Starea procesului | SUCCESS | Nu este permisă |
| records_received | Numărul înregistrărilor primite | 500 | Nu este permisă |
| records_accepted | Numărul înregistrărilor acceptate | 498 | Nu este permisă |
| error_code | Codul erorii | null | Poate lipsi |

## 1.3. Relațiile dintre entități

Relațiile dintre entități sunt următoarele:

- Un Stock poate avea mai multe PriceSnapshot.
- Un Stock poate avea mai multe DailyPriceBar.
- Un utilizator poate deține o listă Watchlist.
- O Watchlist poate conține mai multe WatchlistItem.
- Fiecare WatchlistItem este asociat unui singur Stock.
- Un SyncRun poate produce și valida date pentru mai multe acțiuni.

Utilizatorul autentificat este considerat o identitate externă. Nu este necesar un tabel local User și nu sunt necesare endpoint-uri pentru autentificare.

## 1.4. Diagrama ER

```mermaid
erDiagram
    EXTERNAL_AUTHENTICATED_USER ||--o| WATCHLIST : owns
    WATCHLIST ||--o{ WATCHLIST_ITEM : contains
    STOCK ||--o{ WATCHLIST_ITEM : included_in
    STOCK ||--o{ PRICE_SNAPSHOT : has
    STOCK ||--o{ DAILY_PRICE_BAR : has
    SYNC_RUN ||--o{ PRICE_SNAPSHOT : validates
    SYNC_RUN ||--o{ DAILY_PRICE_BAR : produces

    EXTERNAL_AUTHENTICATED_USER {
        string subject PK
    }

    WATCHLIST {
        string watchlist_id PK
        string owner_subject FK
        string name
        datetime created_at
        datetime updated_at
    }

    WATCHLIST_ITEM {
        string watchlist_item_id PK
        string watchlist_id FK
        string stock_id FK
        datetime added_at
        int position
    }

    STOCK {
        string stock_id PK
        string symbol UK
        string name
        string exchange
        string currency
        string sector
        boolean active
        string instrument_type
        datetime updated_at
    }

    PRICE_SNAPSHOT {
        string price_id PK
        string stock_id FK
        decimal price
        string currency
        datetime provider_time
        datetime accepted_at
        string source
        string market_status
        boolean active
    }

    DAILY_PRICE_BAR {
        string bar_id PK
        string stock_id FK
        datetime interval_start
        decimal open
        decimal high
        decimal low
        decimal close
        int volume
        string currency
        datetime provider_time
        datetime accepted_at
    }

    SYNC_RUN {
        string sync_run_id PK
        string provider
        datetime started_at
        datetime finished_at
        string status
        int records_received
        int records_accepted
        string error_code
    }
```

## 1.5. Valori stocate și valori calculate

Este important să facem diferența dintre datele stocate în baza de date și valorile calculate de aplicație.

**Valori stocate:**

- Simbolul și numele companiei.
- Prețurile acceptate.
- Volumul tranzacțiilor.
- Ora furnizorului de date.
- Ora acceptării datelor.
- Informațiile despre Watchlist.
- Informațiile despre sincronizare.

**Valori calculate:**

- `age_seconds` – vechimea datelor în secunde.
- `change_percent` – modificarea procentuală a prețului.
- `watchlist_count` – numărul acțiunilor din Watchlist.
- `trending_rank` – poziția acțiunii în lista Trending.
- `availability` – disponibilitatea datelor.
- `next_cursor` – informația pentru următoarea pagină.

## 1.6. Regula de clasificare Trending

Lista Trending conține acțiunile care prezintă cea mai mare activitate pe piață.

Clasificarea se bazează pe trei factori:

1. Modificarea procentuală a prețului.
2. Volumul tranzacțiilor.
3. Numărul tranzacțiilor, dacă această informație este disponibilă.

Formula utilizată este:

```text
trending_score =
0.50 * normalized_abs_change +
0.35 * normalized_relative_volume +
0.15 * normalized_trade_count
```

Acțiunile sunt ordonate descrescător după `trending_score`.

Datele vechi sau invalide nu sunt incluse în lista Trending.

## 1.7. Reguli privind prospețimea datelor

Sistemul păstrează două momente importante:

- `provider_time` – momentul în care furnizorul a generat observația.
- `accepted_at` – momentul în care sistemul a acceptat observația.

Conform arhitecturii stabilite în laboratoarele anterioare, datele furnizorului pot avea o întârziere de aproximativ 15 minute.

Un preț mai vechi de 20 de minute este considerat indisponibil și nu trebuie afișat ca preț actual.

Sistemul nu înlocuiește niciodată un preț indisponibil cu zero.

---

# 2. Descrierea endpoint-urilor client

## 2.1. Inventarul endpoint-urilor

API-ul este organizat în versiunea `/api/v1/`.

| Acțiunea utilizatorului | Metodă și cale | Parametri sau corp | Succes | Acces |
|---|---|---|---|---|
| Vizualizarea pieței | GET `/api/v1/market/overview` | currency | 200 | Public |
| Vizualizarea Trending | GET `/api/v1/stocks/trending` | limit, cursor | 200 | Public |
| Filtrarea acțiunilor | GET `/api/v1/stocks` | q, sector, exchange, active, sort, limit, cursor | 200 | Public |
| Căutarea acțiunilor | GET `/api/v1/stocks/search` | q, limit, cursor | 200 | Public |
| Detalii despre acțiune | GET `/api/v1/stocks/{symbol}` | symbol | 200 | Public |
| Ultimul preț | GET `/api/v1/stocks/{symbol}/price` | symbol | 200 | Public |
| Istoricul prețurilor | GET `/api/v1/stocks/{symbol}/history` | interval, from, to, limit, cursor | 200 | Public |
| Citirea Watchlist | GET `/api/v1/watchlist` | limit, cursor | 200 | Privat |
| Adăugarea unei acțiuni | POST `/api/v1/watchlist/items` | symbol | 201 | Privat |
| Eliminarea unei acțiuni | DELETE `/api/v1/watchlist/items/{symbol}` | symbol | 204 | Privat |

## 2.2. Parametri și validări

Parametrii utilizați de API sunt:

| Parametru | Descriere | Validare |
|---|---|---|
| symbol | Simbolul bursier | Obligatoriu, maximum 15 caractere |
| q | Textul căutat | Între 1 și 100 caractere |
| sector | Sectorul companiei | Opțional |
| exchange | Bursa | Implicit NASDAQ |
| active | Starea acțiunii | Implicit true |
| sort | Criteriul de sortare | symbol, name, change_percent sau volume |
| limit | Numărul rezultatelor | Implicit 20, minimum 1, maximum 100 |
| cursor | Identificatorul paginii următoare | Opțional |
| interval | Intervalul istoricului | 5m sau 1d |
| from | Începutul perioadei | Dată validă |
| to | Sfârșitul perioadei | Dată validă, mai mare decât from |

## 2.3. Modele de cereri și răspunsuri

### A. Market Overview

Request:

```http
GET /api/v1/market/overview
```

Response:

```json
{
  "market": "NASDAQ",
  "currency": "USD",
  "marketStatus": "OPEN",
  "asOf": "2026-12-01T15:00:03Z",
  "advancers": 1820,
  "decliners": 1320,
  "unchanged": 294,
  "trendingCount": 20,
  "dataAvailability": "available"
}
```

### B. Trending Stocks

Request:

```http
GET /api/v1/stocks/trending?limit=2
```

Response:

```json
{
  "items": [
    {
      "symbol": "NVDA",
      "name": "NVIDIA Corporation",
      "exchange": "NASDAQ",
      "currency": "USD",
      "lastPrice": 142.35,
      "changePercent": 3.8,
      "volume": 45200000,
      "trendingRank": 1,
      "availability": "available",
      "providerTime": "2026-12-01T15:00:00Z"
    },
    {
      "symbol": "AAPL",
      "name": "Apple Inc.",
      "exchange": "NASDAQ",
      "currency": "USD",
      "lastPrice": 201.25,
      "changePercent": 1.2,
      "volume": 22500000,
      "trendingRank": 2,
      "availability": "available",
      "providerTime": "2026-12-01T15:00:00Z"
    }
  ],
  "page": {
    "limit": 2,
    "nextCursor": "cursor_002",
    "hasMore": true
  }
}
```

### C. Filtrarea acțiunilor

Request:

```http
GET /api/v1/stocks?sector=Technology&exchange=NASDAQ&limit=2
```

Response:

```json
{
  "items": [
    {
      "symbol": "AAPL",
      "name": "Apple Inc.",
      "exchange": "NASDAQ",
      "sector": "Technology",
      "currency": "USD",
      "active": true
    },
    {
      "symbol": "MSFT",
      "name": "Microsoft Corporation",
      "exchange": "NASDAQ",
      "sector": "Technology",
      "currency": "USD",
      "active": true
    }
  ],
  "page": {
    "limit": 2,
    "nextCursor": null,
    "hasMore": false
  }
}
```

### D. Căutarea unei acțiuni

Request:

```http
GET /api/v1/stocks/search?q=apple
```

Response:

```json
{
  "items": [
    {
      "symbol": "AAPL",
      "name": "Apple Inc.",
      "exchange": "NASDAQ",
      "sector": "Technology",
      "currency": "USD",
      "active": true
    }
  ],
  "page": {
    "limit": 20,
    "nextCursor": null,
    "hasMore": false
  }
}
```

### E. Detalii despre o acțiune

Request:

```http
GET /api/v1/stocks/AAPL
```

Response:

```json
{
  "symbol": "AAPL",
  "name": "Apple Inc.",
  "exchange": "NASDAQ",
  "sector": "Technology",
  "currency": "USD",
  "active": true,
  "instrumentType": "COMMON_STOCK"
}
```

### F. Ultimul preț acceptat

Request:

```http
GET /api/v1/stocks/AAPL/price
```

Response:

```json
{
  "symbol": "AAPL",
  "price": 201.25,
  "currency": "USD",
  "availability": "available",
  "providerTime": "2026-12-01T15:00:00Z",
  "acceptedAt": "2026-12-01T15:00:03Z",
  "ageSeconds": 180,
  "marketStatus": "OPEN"
}
```

Dacă datele sunt mai vechi de 20 de minute, răspunsul va indica indisponibilitatea prețului.

### G. Istoricul prețurilor

Request:

```http
GET /api/v1/stocks/AAPL/history?interval=5m&from=2026-12-01T14:50:00Z&to=2026-12-01T15:00:00Z
```

Response:

```json
{
  "symbol": "AAPL",
  "interval": "5m",
  "currency": "USD",
  "items": [
    {
      "time": "2026-12-01T14:50:00Z",
      "open": 199.9,
      "high": 200.4,
      "low": 199.7,
      "close": 200.2,
      "volume": 81000
    },
    {
      "time": "2026-12-01T14:55:00Z",
      "open": 200.2,
      "high": 201.4,
      "low": 200.0,
      "close": 201.25,
      "volume": 125000
    }
  ],
  "page": {
    "limit": 100,
    "nextCursor": null,
    "hasMore": false
  }
}
```

### H. Citirea Watchlist

Request:

```http
GET /api/v1/watchlist
Authorization: Bearer <access_token>
```

Response:

```json
{
  "watchlistId": "wl_501",
  "name": "My Watchlist",
  "items": [
    {
      "symbol": "AAPL",
      "name": "Apple Inc.",
      "addedAt": "2026-12-01T15:05:00Z",
      "position": 1
    }
  ],
  "page": {
    "limit": 20,
    "nextCursor": null,
    "hasMore": false
  }
}
```

### I. Watchlist goală

Dacă utilizatorul nu a adăugat nicio acțiune, serverul returnează o listă goală.

Response:

```json
{
  "watchlistId": "wl_501",
  "name": "My Watchlist",
  "items": [],
  "page": {
    "limit": 20,
    "nextCursor": null,
    "hasMore": false
  }
}
```

### J. Adăugarea unei acțiuni în Watchlist

Request:

```http
POST /api/v1/watchlist/items
Authorization: Bearer <access_token>
Content-Type: application/json
```

Body:

```json
{
  "symbol": "AAPL"
}
```

Response:

```json
{
  "watchlistItemId": "wli_7001",
  "symbol": "AAPL",
  "name": "Apple Inc.",
  "addedAt": "2026-12-01T15:05:00Z",
  "position": 1
}
```

### K. Eliminarea unei acțiuni din Watchlist

Request:

```http
DELETE /api/v1/watchlist/items/AAPL
Authorization: Bearer <access_token>
```

Response:

```http
204 No Content
```

## 2.4. Gestionarea erorilor

Toate erorile folosesc aceeași structură JSON.

Exemplu:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Parametrul limit trebuie să fie între 1 și 100.",
    "requestId": "req_8f31"
  }
}
```

Codurile HTTP utilizate sunt:

| Cod HTTP | Semnificație |
|---|---|
| 200 | Cerere executată cu succes |
| 201 | Resursă creată |
| 204 | Resursă eliminată |
| 400 | Parametri sau date invalide |
| 401 | Utilizator neautentificat |
| 403 | Acces interzis |
| 404 | Resursa nu a fost găsită |
| 409 | Conflict, de exemplu acțiunea există deja |
| 429 | Prea multe cereri |
| 503 | Serviciu temporar indisponibil |

## 2.5. Politicile comune ale API-ului

### 1. Versiunea API

Versiunea API este inclusă în URL:

`/api/v1/`

O modificare compatibilă este adăugarea unui câmp opțional într-un răspuns existent.

O modificare incompatibilă este eliminarea unui câmp obligatoriu sau schimbarea tipului acestuia. În acest caz va fi creată o versiune nouă, de exemplu `/api/v2/`.

### 2. Autentificarea

Pentru accesul la resursele private se utilizează autentificarea Bearer JWT.

Tokenul este transmis în header:

```http
Authorization: Bearer <access_token>
```

Identitatea utilizatorului este obținută din token, nu din corpul cererii.

### 3. Paginarea

Pentru liste se utilizează paginarea bazată pe cursor.

Parametrii principali sunt:

- `limit` – numărul de rezultate solicitate.
- `cursor` – identificatorul paginii următoare.

Răspunsul conține:

- `nextCursor` – cursorul pentru următoarea pagină.
- `hasMore` – indică dacă există rezultate suplimentare.

Valoarea implicită pentru limit este 20, iar valoarea maximă este 100.

### 4. Rate limiting

În cazul în care serverul returnează codul `429 Too Many Requests`, clientul trebuie să respecte header-ul `Retry-After`.

Clientul va utiliza un mecanism de backoff exponențial pentru a evita trimiterea repetată a cererilor.

### 5. Controlul accesului

Watchlist este o resursă privată.

Serverul verifică proprietarul listei la fiecare citire, adăugare sau eliminare.

Un utilizator nu poate accesa sau modifica lista altui utilizator.

### 6. Integrarea Collector

Collector comunică direct cu furnizorul extern de date bursiere.

Aceste apeluri reprezintă integrări interne ale serverului și nu sunt endpoint-uri accesibile browserului.

Procesul este următorul:

1. Collector solicită date de la furnizor.
2. Datele primite sunt normalizate.
3. Sunt verificate validitatea și prospețimea datelor.
4. Înregistrările acceptate sunt salvate în Market Data Store.
5. Procesele și erorile sunt înregistrate în SyncRun.
6. API-ul citește datele acceptate și le transmite clientului.

Copiile păstrate în cache nu necesită endpoint-uri separate pentru client.

---

# 3. Generarea și verificarea OpenAPI

## 3.1. Tehnologia utilizată

Pentru implementarea API-ului am ales FastAPI, deoarece permite:

- Definirea rapidă a endpoint-urilor HTTP.
- Validarea parametrilor și a corpului cererilor.
- Definirea modelelor de date.
- Gestionarea erorilor.
- Generarea automată a documentului OpenAPI.
- Vizualizarea documentației prin Swagger UI.

## 3.2. Structura proiectului

```text
Lab5/
│
├── main.py
├── requirements.txt
├── generate_openapi.py
├── openapi.json
└── SOLUTION.md
```

## 3.3. Fișierul requirements.txt

```text
fastapi>=0.115,<1.0
uvicorn[standard]>=0.30,<1.0
pydantic>=2.8,<3.0
```

## 3.4. Fișierul main.py

În fișierul `main.py` sunt definite rutele API, modelele de cereri și răspunsuri, validările, autentificarea și gestionarea erorilor.

Handler-ele sunt demonstrative (stub-uri). Ele permit verificarea structurii API fără a implementa încă logica completă de acces la baza de date sau integrarea reală cu furnizorul bursier.

## 3.5. Fișierul generate_openapi.py

Acest fișier generează documentul OpenAPI direct din definițiile FastAPI.

```python
import json
from main import app

openapi_schema = app.openapi()

with open("openapi.json", "w", encoding="utf-8") as file:
    json.dump(
        openapi_schema,
        file,
        ensure_ascii=False,
        indent=2
    )

print("Documentul OpenAPI a fost generat cu succes!")
```

## 3.6. Comenzile de instalare și generare

Instalarea dependențelor:

```bash
pip install -r requirements.txt
```

Generarea documentului OpenAPI:

```bash
python generate_openapi.py
```

Pornirea aplicației:

```bash
uvicorn main:app --reload
```

Documentația Swagger UI poate fi accesată la:

```text
http://127.0.0.1:8000/docs
```

Documentul OpenAPI în format JSON poate fi accesat la:

```text
http://127.0.0.1:8000/openapi.json
```

## 3.7. Verificarea documentului OpenAPI

După generarea fișierului `openapi.json`, acesta poate fi deschis în Swagger Editor:

https://editor.swagger.io/

Au fost verificate următoarele aspecte:

- Existența tuturor celor 10 endpoint-uri.
- Corectitudinea metodelor HTTP.
- Corectitudinea căilor API.
- Existența modelelor de cereri și răspunsuri.
- Validarea parametrilor.
- Structura comună a erorilor.
- Autentificarea pentru endpoint-urile private.
- Exemplele pentru liste filtrate.
- Exemplul pentru o listă goală.
- Exemplul pentru o eroare de validare.

În cazul în care apar diferențe între documentația OpenAPI și inventarul endpoint-urilor, modificările se fac în fișierul sursă `main.py`, apoi documentul OpenAPI este generat din nou.

---

# 4. Parcurgerea unui flux al clientului

Fluxul analizat este:

`Open Trending Stocks → Open Stock Details → Add Stock to Watchlist`

Utilizatorul deschide lista Trending, selectează o acțiune pentru a vedea mai multe informații despre aceasta și apoi o adaugă în Watchlist.

## 4.1. Endpoint-urile necesare și ordinea apelurilor

| Ordine | Metodă | Endpoint | Scop |
|---|---|---|---|
| 1 | GET | `/api/v1/market/overview` | Obținerea informațiilor generale despre piață |
| 2 | GET | `/api/v1/stocks/trending` | Obținerea listei Trending |
| 3 | GET | `/api/v1/stocks/AAPL` | Obținerea detaliilor despre acțiunea selectată |
| 4 | GET | `/api/v1/stocks/AAPL/price` | Obținerea ultimului preț acceptat |
| 5 | GET | `/api/v1/stocks/AAPL/history` | Obținerea istoricului prețurilor |
| 6 | POST | `/api/v1/watchlist/items` | Adăugarea acțiunii în Watchlist |

## 4.2. Desfășurarea fluxului

### Pasul 1. Deschiderea Dashboard-ului

Clientul solicită informațiile generale despre piață:

```http
GET https://api.investment-dashboard.com/api/v1/market/overview
```

Răspunsul conține starea pieței, numărul acțiunilor în creștere și în scădere și informațiile despre disponibilitatea datelor.

### Pasul 2. Deschiderea listei Trending

Clientul solicită lista acțiunilor cu cea mai mare activitate:

```http
GET https://api.investment-dashboard.com/api/v1/stocks/trending?limit=20
```

Serverul returnează acțiunile ordonate descrescător după scorul Trending.

### Pasul 3. Selectarea unei acțiuni

Utilizatorul selectează acțiunea AAPL.

Clientul solicită informațiile generale:

```http
GET https://api.investment-dashboard.com/api/v1/stocks/AAPL
```

Răspunsul conține numele companiei, simbolul, bursa, sectorul și moneda.

### Pasul 4. Obținerea ultimului preț

Pentru a afișa informațiile actuale, clientul solicită:

```http
GET https://api.investment-dashboard.com/api/v1/stocks/AAPL/price
```

Răspunsul conține ultimul preț acceptat, ora furnizorului și vechimea datelor.

### Pasul 5. Obținerea istoricului prețurilor

Pentru graficul evoluției prețului, clientul solicită:

```http
GET https://api.investment-dashboard.com/api/v1/stocks/AAPL/history?interval=5m&from=2026-12-01T14:50:00Z&to=2026-12-01T15:00:00Z
```

Serverul returnează valorile istorice necesare construirii graficului.

### Pasul 6. Adăugarea în Watchlist

Utilizatorul apasă butonul Add to Watchlist.

Clientul trimite cererea:

```http
POST https://api.investment-dashboard.com/api/v1/watchlist/items
Authorization: Bearer <access_token>
Content-Type: application/json
```

Body:

```json
{
  "symbol": "AAPL"
}
```

Dacă operația reușește, serverul returnează codul `201 Created` și informațiile despre noul element.

## 4.3. Comportamentul interfeței

### În timpul încărcării

- Se afișează indicatori de încărcare.
- Lista Trending nu este afișată ca fiind completă până la primirea răspunsului.
- În pagina unei acțiuni se afișează un indicator pentru preț și grafic.

### La încărcarea cu succes

- Se afișează informațiile despre piață.
- Se afișează lista Trending.
- Se afișează detaliile acțiunii selectate.
- Se afișează ultimul preț acceptat.
- Se afișează graficul istoricului.
- După adăugarea în Watchlist, interfața confirmă operația.

### În cazul unei liste goale

Dacă nu există rezultate, interfața afișează un mesaj informativ, de exemplu:

`Nu au fost găsite acțiuni care să corespundă criteriilor selectate.`

Pentru o Watchlist goală, se afișează:

`Watchlist-ul este gol. Adaugă prima acțiune pentru a o urmări.`

### În cazul unei erori

- Pentru eroarea 400 se afișează un mesaj despre parametrii incorecți.
- Pentru eroarea 401 se solicită autentificarea.
- Pentru eroarea 403 se afișează un mesaj de acces interzis.
- Pentru eroarea 404 se afișează mesajul că acțiunea nu a fost găsită.
- Pentru eroarea 429 se respectă timpul indicat în `Retry-After`.
- Pentru eroarea 503 se afișează un mesaj că serviciul este temporar indisponibil.

Interfața nu trebuie să afișeze valori false sau să transforme prețurile indisponibile în zero.

---

# Concluzie

În cadrul laboratorului 5 am definit modelul de date pentru aplicația Personal Investment Dashboard și am stabilit relațiile dintre entitățile principale.

Am proiectat endpoint-urile REST necesare pentru vizualizarea pieței, afișarea acțiunilor Trending, filtrarea și căutarea acțiunilor, vizualizarea detaliilor și istoricului prețurilor, precum și gestionarea Watchlist-ului privat.

Am definit modelele de cereri și răspunsuri, regulile de validare, codurile HTTP, autentificarea, paginarea și gestionarea erorilor.

Pentru implementare am ales FastAPI, care permite generarea automată a documentului OpenAPI din definițiile sursă. În final, am descris fluxul clientului de la deschiderea listei Trending până la adăugarea unei acțiuni în Watchlist.

Astfel, laboratorul demonstrează legătura dintre modelul de date, proiectarea API-ului, generarea documentației OpenAPI și utilizarea endpoint-urilor de către client.
