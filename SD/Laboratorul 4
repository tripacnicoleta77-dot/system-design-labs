# Laboratorul 4: Scalarea căii de citire a Dashboard-ului

## Scopul laboratorului

Aplicarea conceptelor din Lecția 5.

În acest laborator se realizează:
- Scalarea serviciului Dashboard și a bazei de date Market Data Store.
- Alegerea metodei de distribuire a cererilor către instanțele disponibile.
- Proiectarea a două cazuri de utilizare pentru Cache, folosind memoria locală și Redis.
- Definirea regulilor de actualizare și expirare a datelor.
- Actualizarea diagramei Container View din laboratorul 3.

Se păstrează cerințele de calitate stabilite în laboratorul 2 și limitele sistemului definite în laboratorul 3.

---

## 1. Scalarea serviciului și distribuirea cererilor

### 1.1. Calcularea capacității necesare pentru Stock price

În cazul celor 3.000 de utilizatori, sistemul generează 600 de cereri pe secundă (RPS) pentru citirea prețurilor acțiunilor (Stock price).

Pentru acest laborator trebuie inclusă o rezervă de capacitate de 20%.

Calculăm capacitatea necesară:

```text
Capacitate necesară = 600 x 1,20
                    = 720 RPS
```

Prin urmare, sistemul trebuie să poată procesa 720 RPS.

O singură instanță Dashboard poate procesa în siguranță 250 RPS, respectând cerința de latență.

Calculăm numărul minim de instanțe necesare în condiții normale:

```text
Număr instanțe = ceil(720 / 250)
               = ceil(2,88)
               = 3 instanțe
```

Totuși, cerința laboratorului precizează că sistemul trebuie să păstreze capacitatea necesară chiar și atunci când o instanță se oprește.

Verificăm capacitatea după pierderea unei instanțe:

```text
3 instanțe rămase x 250 RPS = 750 RPS
```

750 RPS este mai mare decât capacitatea necesară de 720 RPS.

Prin urmare, trebuie să pornim inițial cu patru instanțe:

```text
Număr total instanțe = 3 + 1
                     = 4 instanțe
```

**Decizie finală:** Sistemul va avea minimum 4 instanțe Dashboard în stare READY. Dacă una dintre instanțe se oprește, celelalte trei vor putea procesa până la 750 RPS, păstrând rezerva de capacitate necesară.

### 1.2. Configurarea scalării orizontale (HPA)

Aleg scalarea orizontală, deoarece aplicația Dashboard poate rula pe mai multe instanțe independente, care execută aceeași funcționalitate.

Horizontal Pod Autoscaler (HPA) monitorizează utilizarea resurselor și poate crește numărul de instanțe atunci când cererea crește.

Configurația propusă, folosind valorile din exemplul HPA al Lecției 5:

| Parametru | Valoare |
|---|---|
| Număr inițial de instanțe | 4 |
| Număr minim de instanțe | 4 |
| Număr maxim de instanțe | 10 |
| CPU request | 500m |
| Memory request | 512Mi |
| CPU limit | 1 CPU |
| Memory limit | 1Gi |
| Țintă utilizare CPU | 60% |
| Readiness probe | `/ready` |

HPA monitorizează utilizarea CPU și poate adăuga instanțe atunci când încărcarea crește.

Readiness probe verifică dacă o instanță este pregătită să primească cereri.

Doar instanțele sănătoase și pregătite vor primi cereri noi.

Capacitatea de 250 RPS pentru fiecare instanță este considerată valabilă pentru resursele indicate, conform ipotezelor laboratorului.

### 1.3. Alegerea Load Balancer-ului

Aleg un Load Balancer de nivel 7 (L7), folosind metoda Round Robin.

L7 funcționează la nivel HTTP și poate analiza cererile înainte de a le transmite către o instanță Dashboard.

Metoda Round Robin distribuie cererile pe rând între instanțele disponibile.

Exemplu:

```text
Cererea 1 -> Dashboard Instance 1
Cererea 2 -> Dashboard Instance 2
Cererea 3 -> Dashboard Instance 3
Cererea 4 -> Dashboard Instance 4
Cererea 5 -> Dashboard Instance 1
Cererea 6 -> Dashboard Instance 2
```

**De ce am ales această metodă?**

- Toate instanțele Dashboard execută aceeași aplicație.
- Cererile pentru Stock price au un cost de procesare asemănător.
- Round Robin distribuie uniform numărul de cereri.
- L7 poate utiliza verificări HTTP de sănătate și disponibilitate pentru a evita transmiterea cererilor către instanțe care nu sunt funcționale.

**Limitarea principală:**

Round Robin distribuie cererile în funcție de numărul acestora, nu în funcție de timpul sau resursele necesare procesării lor.

Dacă unele cereri durează mai mult decât altele, instanțele pot avea încărcări diferite, chiar dacă au primit același număr de cereri.

### 1.4. Datele care trebuie păstrate după pierderea unei instanțe

Instanțele Dashboard trebuie să fie fără stare proprie pentru datele importante ale aplicației (stateless).

Informațiile importante trebuie păstrate în afara instanțelor individuale.

| Tipul informației | Locul de stocare | Trebuie păstrată după pierderea instanței? |
|---|---|---|
| Conturile utilizatorilor | User Database | Da |
| Watchlist-urile utilizatorilor | User Database | Da |
| Prețurile acceptate ale acțiunilor | Market Data Store | Da |
| Timpul furnizorului de date | Market Data Store | Da |
| Prețurile istorice | Market Data Store | Da |
| Progresul sincronizării | Stocare persistentă | Da |
| Datele temporare ale cererilor | Memoria instanței | Nu |
| Calculele temporare | Memoria instanței | Nu |
| Înregistrările cache L1 | Memoria instanței | Nu |

Cache-ul L1 poate pierde orice înregistrare în orice moment.

Dacă o instanță se oprește, o altă instanță poate reconstrui informațiile din Redis sau din Market Data Store.

Sesiunile utilizatorilor nu trebuie să depindă exclusiv de memoria unei singure instanțe. Informațiile necesare pentru autentificare trebuie să poată fi verificate independent de fiecare instanță.

Astfel, o altă instanță poate continua procesarea cererilor după defectarea uneia dintre ele.

---

## 2. Scalarea Market Data Store

### 2.1. Calcularea capacității necesare pentru baza de date

Capacitatea necesară pentru citirea Stock price, inclusiv rezerva de 20%, este de 720 RPS.

Market Data Store are inițial un singur nod, care poate procesa maximum 400 de cereri publice de citire pe secundă, respectând cerința de latență.

Fiecare Read Replica poate procesa, de asemenea, 400 RPS.

Write Leader este rezervat pentru:
- Scrierea datelor acceptate de la furnizor.
- Citirile care necesită cea mai recentă valoare acceptată.

Write Leader nu este inclus în capacitatea obișnuită pentru citirile publice.

Calculăm numărul necesar de Read Replicas:

```text
Număr Read Replicas = ceil(720 / 400)

                    = ceil(1,8)

                    = 2
```

Verificăm capacitatea totală:

```text
2 Read Replicas x 400 RPS = 800 RPS
```

Capacitatea de 800 RPS este suficientă pentru cerința de 720 RPS.

**Decizia finală:**

- 1 Write Leader.
- 2 Read Replicas.
- Total: 3 instanțe pentru baza de date.
- Capacitate totală pentru citirile publice obișnuite: 800 RPS.

Market Data Collector transmite datele acceptate către Write Leader.

Write Leader transmite modificările către cele două Read Replicas.

Citirile obișnuite pentru Stock price și History sunt direcționate către Read Replicas.

Citirile care necesită cea mai recentă valoare acceptată sunt direcționate către Write Leader.

Replicile pot avea întârzieri de sincronizare (replication lag). Din acest motiv, citirile care necesită date foarte recente nu trebuie direcționate către o replică ce nu a primit încă ultimele modificări.

**Limitare în caz de defectare:** Două Read Replicas oferă suficientă capacitate pentru cerința normală de 720 RPS, însă dacă una dintre ele se oprește, replica rămasă poate procesa doar 400 RPS. Pentru a păstra capacitatea de 720 RPS și după pierderea unei replici, ar fi necesară o a treia Read Replica.

### 2.2. Diagrama Container View actualizată

Diagrama păstrează componentele principale din laboratorul 3 și adaugă Load Balancer, patru instanțe Dashboard, Redis și instanțele Market Data Store.

```mermaid
flowchart TB
    User["Utilizator autentificat"]
    Provider["Market Data Provider"]

    subgraph System["Personal Investment Dashboard"]

        Web["Web Application"]

        LB["L7 Load Balancer<br/>Round Robin"]

        subgraph Dashboard["Dashboard Application - 4 instanțe READY"]
            D1["Dashboard Instance 1<br/>L1 Memory Cache"]
            D2["Dashboard Instance 2<br/>L1 Memory Cache"]
            D3["Dashboard Instance 3<br/>L1 Memory Cache"]
            D4["Dashboard Instance 4<br/>L1 Memory Cache"]
        end

        Redis[("Redis<br/>Shared L2 Cache")]

        UserDB[("User Database<br/>Conturi și Watchlist-uri")]

        Collector["Market Data Collector"]
        Scheduler["Scheduler"]

        subgraph MarketStore["Market Data Store"]
            Leader[("Write Leader<br/>Prețuri acceptate și timpii furnizorului")]
            R1[("Read Replica 1")]
            R2[("Read Replica 2")]

            Leader -->|"Modificări replicate"| R1
            Leader -->|"Modificări replicate"| R2
        end

        Web -->|"Cereri HTTP"| LB

        LB --> D1
        LB --> D2
        LB --> D3
        LB --> D4

        D1 --> UserDB
        D2 --> UserDB
        D3 --> UserDB
        D4 --> UserDB

        D1 --> Redis
        D2 --> Redis
        D3 --> Redis
        D4 --> Redis

        D1 -->|"Citiri publice obișnuite"| R1
        D2 -->|"Citiri publice obișnuite"| R2
        D3 -->|"Citiri publice obișnuite"| R1
        D4 -->|"Citiri publice obișnuite"| R2

        D1 -->|"Citiri ale ultimei valori"| Leader
        D2 -->|"Citiri ale ultimei valori"| Leader
        D3 -->|"Citiri ale ultimei valori"| Leader
        D4 -->|"Citiri ale ultimei valori"| Leader

        Scheduler --> Collector
        Collector -->|"Validare și salvare date acceptate"| Leader
    end

    User --> Web
    Collector <-->|"Cereri și răspunsuri API"| Provider
```

### 2.3. Explicarea arhitecturii actualizate

Web Application primește cererile utilizatorilor autentificați și le transmite către L7 Load Balancer.

Load Balancer distribuie cererile HTTP între cele patru instanțe Dashboard READY, folosind metoda Round Robin.

Fiecare instanță Dashboard are propriul cache local L1, stocat în memorie.

Redis este partajat de toate instanțele Dashboard și funcționează ca nivel secund de cache (L2).

User Database păstrează informațiile private, inclusiv conturile și Watchlist-urile utilizatorilor. Aceste informații nu sunt incluse în cache-ul public partajat.

Market Data Store conține un Write Leader și două Read Replicas.

Market Data Collector primește informații de la Market Data Provider, le validează și salvează prețurile acceptate și timpii furnizorului prin Write Leader.

Write Leader transmite modificările către cele două Read Replicas.

Dacă o instanță Dashboard se oprește, o altă instanță poate procesa cererile, deoarece informațiile importante sunt stocate în afara instanței defectate.

---

## 3. Memorarea în cache a două operații publice

Am ales două operații publice pentru care se poate utiliza cache:

1. Stock price – prețul acțiunilor.
2. History – istoricul prețurilor acțiunilor.

Ambele operații conțin informații publice despre piață și nu includ date personale ale utilizatorilor.

Voi utiliza două niveluri de cache:

- **L1:** Cache local în memoria fiecărei instanțe Dashboard.
- **L2:** Cache Redis partajat între toate instanțele Dashboard.

Ordinea citirii este următoarea:

```text
Cererea utilizatorului
        |
        v
Verificare L1 local
        |
        +---- HIT ----> Returnare rezultat
        |
        +---- MISS
                 |
                 v
           Verificare Redis
                 |
                 +---- HIT ----> Completare L1 și returnare rezultat
                 |
                 +---- MISS
                          |
                          v
                  Citire Market Data Store
                          |
                          +---- SUCCES
                          |       |
                          |       v
                          |   Completare Redis și L1
                          |       |
                          |       v
                          |   Returnare rezultat
                          |
                          +---- EROARE
                                  |
                                  v
                            Returnare indisponibil
```

Se utilizează strategia Cache-Aside. Aplicația citește sursa durabilă atunci când ambele niveluri de cache nu conțin rezultatul și completează cache-urile după o citire reușită.

### 3.1. Cazul de utilizare 1: Stock price

**Ce operații repetate elimină cache-ul?**

Mai mulți utilizatori pot solicita aproximativ în același timp prețul aceleiași acțiuni.

Fără cache, fiecare cerere ar necesita o citire din Market Data Store.

Prin memorarea în cache se evită citirile repetate din baza de date pentru același preț public al acțiunii.

Cache-ul conține doar informații publice despre acțiune, precum simbolul, prețul, moneda și marcajele temporale.

**Contractul cache-ului**

| Decizie | Specificație |
|---|---|
| Cheie | `stock-price:v1:{market}:{symbol}:{currency}` |
| Exemplu cheie | `stock-price:v1:NASDAQ:AAPL:USD` |
| Valoare | Simbol, preț, monedă, timpul sursei, cached_at și status |
| Sursa datelor | Prețurile acceptate din Market Data Store |
| Durata L1 | 3 secunde |
| Durata Redis | 10 secunde |
| Actualitate | Copia din cache este valabilă maximum 10 secunde |
| Limita datelor vechi | Nu se returnează automat date expirate |
| Limita sursei | Vârsta maximă acceptată a prețului: 15 minute |
| Expirare | După 10 secunde, înregistrarea este considerată expirată |

Cheia include piața, simbolul acțiunii și moneda, deoarece aceste valori pot modifica rezultatul.

Nu include ID-ul utilizatorului, deoarece prețul acțiunii este public și identic pentru utilizatorii care solicită aceeași piață, același simbol și aceeași monedă.

Câmpul `source_time` indică momentul în care datele au fost generate de furnizor.

Câmpul `cached_at` indică momentul în care aplicația a copiat rezultatul în cache.

Aceste două marcaje temporale trebuie păstrate separat.

**Reguli de actualitate a datelor**

- Vârsta copiei din cache de maximum 10 secunde: rezultatul poate fi returnat ca fiind disponibil în cache, dacă prețul sursei respectă limita de vechime.
- Vârsta copiei mai mare de 10 secunde: înregistrarea este considerată expirată și se efectuează o citire din sursa durabilă.
- Vârsta prețului din sursă de maximum 15 minute: prețul poate fi returnat împreună cu statutul corespunzător al datelor întârziate.
- Vârsta prețului din sursă mai mare de 15 minute: se returnează mesajul de indisponibilitate.

Un cache recent nu înseamnă automat că prețul furnizat este actual.

**Comportamentul în caz de eroare**

- L1 indisponibil sau gol: aplicația continuă cu Redis.
- Redis indisponibil sau gol: aplicația încearcă să citească Market Data Store, dacă există capacitate disponibilă.
- Market Data Store indisponibil: se returnează `Stock price unavailable`.
- Preț mai vechi de 15 minute: se returnează `Stock price unavailable`, nu valoarea zero și nici un preț vechi fără avertizare.

### 3.2. Diagrama Sequence pentru Stock price

Diagrama prezintă:
- O citire reușită din L1.
- O lipsă în L1 urmată de o citire reușită din Redis.
- Lipsa datelor în ambele niveluri de cache.
- Citirea din sursa durabilă și completarea cache-ului.
- Indisponibilitatea Redis.
- Indisponibilitatea Market Data Store și returnarea mesajului corespunzător.

```mermaid
sequenceDiagram
    actor User as Utilizator
    participant App as Dashboard Application
    participant L1 as L1 Local Memory
    participant Redis as Redis L2
    participant DB as Market Data Store

    User->>App: Solicită prețul Stock AAPL
    App->>L1: GET stock-price:v1:NASDAQ:AAPL:USD

    alt L1 conține date valide
        L1-->>App: Preț Stock din cache
        App-->>User: Returnează prețul
    else L1 nu conține date
        L1-->>App: Înregistrare inexistentă
        App->>Redis: GET stock-price:v1:NASDAQ:AAPL:USD

        alt Redis conține date valide
            Redis-->>App: Preț Stock din cache
            App->>L1: Completează L1 cu cached_at original
            App-->>User: Returnează prețul
        else Redis nu conține date
            Redis-->>App: Înregistrare inexistentă
            App->>DB: Citește prețul Stock acceptat

            alt Sursa este disponibilă și prețul este valid
                DB-->>App: Preț și source_time
                App->>App: Verifică vechimea datelor
                App->>Redis: SET JSON EX 10

                alt Redis este disponibil
                    Redis-->>App: OK
                else Redis indisponibil
                    Redis--xApp: Eroare la salvarea în cache
                end

                App->>L1: Completează cache-ul local
                App-->>User: Returnează prețul și timpul sursei

            else Sursa indisponibilă sau preț prea vechi
                DB--xApp: Sursa indisponibilă sau date prea vechi
                App-->>User: Stock price unavailable
            end
        end
    end
```

Dacă Redis nu este disponibil, aplicația poate continua să citească din Market Data Store, dacă există capacitate disponibilă pentru cererile de rezervă.

O eroare la salvarea în Redis nu anulează o citire reușită din sursa durabilă. Aplicația poate returna rezultatul și îl poate păstra temporar în L1.

### 3.3. Cazul de utilizare 2: History

**Ce operații repetate elimină cache-ul?**

Mai mulți utilizatori pot solicita aceleași informații istorice despre prețurile unei acțiuni.

De exemplu, mai mulți utilizatori pot solicita istoricul prețurilor AAPL pentru aceeași perioadă și același interval de timp.

Fără cache, Dashboard ar citi repetat aceleași înregistrări istorice din Market Data Store.

Prin memorarea în cache se evită aceste citiri repetate din baza de date.

Pentru acest caz, voi memora în cache lumânări istorice complete de 5 minute.

**Contractul cache-ului**

| Decizie | Specificație |
|---|---|
| Cheie | `history:v1:{market}:{symbol}:{interval}:{from}:{to}:{currency}:{adjustment}:{dataset_version}` |
| Exemplu cheie | `history:v1:NASDAQ:AAPL:5m:2026-11-11T11:00Z:2026-11-11T12:00Z:USD:raw:v1` |
| Valoare | Simbol, interval, lumânări istorice, timpii sursei și cached_at |
| Sursa datelor | Prețurile istorice acceptate din Market Data Store |
| Durata L1 | 30 secunde |
| Durata Redis | 300 secunde |
| Actualitate | Copia din cache este valabilă maximum 300 secunde |
| Limita datelor vechi | Nu se returnează automat date expirate |
| Expirare | După 300 secunde, înregistrarea este considerată expirată |

Cheia include toți parametrii care pot modifica rezultatul istoric:

- Piața.
- Simbolul acțiunii.
- Intervalul de timp.
- Timpul de început și timpul de sfârșit.
- Moneda.
- Modul de ajustare a prețurilor.
- Versiunea setului de date.

În rezultatul memorat în cache sunt incluse doar lumânările complete de 5 minute. Lumânarea curentă, care nu este încă finalizată, nu este inclusă.

Cheia nu conține ID-ul utilizatorului, deoarece informațiile istorice despre piață sunt publice.

**Reguli de actualitate a datelor**

- Vârsta copiei din cache de maximum 300 secunde: rezultatul poate fi returnat ca fiind actual în limita politicii de cache.
- Vârsta copiei mai mare de 300 secunde: înregistrarea este considerată expirată și se citește sursa durabilă.
- Marcajele temporale originale ale sursei sunt păstrate în datele returnate.
- Salvarea în cache nu modifică timpul reprezentat de o lumânare istorică.

**Comportamentul în caz de eroare**

- L1 indisponibil sau gol: se verifică Redis.
- Redis indisponibil sau gol: se citește Market Data Store dacă există capacitate disponibilă.
- Market Data Store indisponibil: se returnează `Historical data unavailable`.
- Dacă citirea din sursă eșuează, rezultatul nu trebuie înlocuit cu o listă goală sau cu prețuri istorice inventate.

### 3.4. Diagrama Sequence pentru History

```mermaid
sequenceDiagram
    actor User as Utilizator
    participant App as Dashboard Application
    participant L1 as L1 Local Memory
    participant Redis as Redis L2
    participant DB as Market Data Store

    User->>App: Solicită History AAPL cu interval 5m
    App->>L1: GET History key

    alt L1 conține date valide
        L1-->>App: Lumânări istorice din cache
        App-->>User: Returnează History
    else L1 nu conține date
        L1-->>App: Înregistrare inexistentă
        App->>Redis: GET History key

        alt Redis conține date valide
            Redis-->>App: Lumânări istorice din cache
            App->>L1: Completează L1 cu cached_at original
            App-->>User: Returnează History
        else Redis nu conține date
            Redis-->>App: Înregistrare inexistentă
            App->>DB: Citește lumânările complete de 5 minute

            alt Sursa durabilă este disponibilă
                DB-->>App: Lumânări istorice și timpii sursei
                App->>Redis: SET JSON EX 300

                alt Redis este disponibil
                    Redis-->>App: OK
                else Redis indisponibil
                    Redis--xApp: Eroare la salvarea în cache
                end

                App->>L1: Completează cache-ul local
                App-->>User: Returnează History

            else Sursa indisponibilă
                DB--xApp: Date istorice indisponibile
                App-->>User: Historical data unavailable
            end
        end
    end
```

### 3.5. De ce sunt potrivite aceste cazuri de utilizare?

Ambele operații selectate conțin informații publice despre piață.

Prin urmare, rezultatele pot fi partajate între utilizatori fără a expune informații personale.

Următoarele informații nu trebuie incluse în cache-ul public partajat:

- Datele conturilor utilizatorilor.
- Informațiile de autentificare.
- Watchlist-urile private.
- Preferințele personale de investiții.
- Informațiile individuale despre portofoliul utilizatorului.

User Database rămâne sursa durabilă pentru informațiile private ale utilizatorilor.

---

## 4. Regulile de încălzire a cache-ului și de rezervă (Warmup și Fallback)

### 4.1. Încălzirea cache-ului înainte de deschiderea pieței

Înainte de deschiderea pieței, sistemul trebuie să pregătească un număr limitat de chei publice solicitate frecvent.

Pentru Stock price:

- Se selectează maximum 500 dintre cele mai solicitate simboluri publice.
- Se citesc prețurile acceptate din Market Data Store.
- Se completează Redis cu prețurile valide.
- Cache-urile locale L1 sunt completate treptat, pe măsură ce instanțele Dashboard primesc cereri.

Pentru History:

- Se pregătește același grup limitat de simboluri.
- Se utilizează un interval standard care reprezintă ultima zi de tranzacționare completă.
- Se folosește intervalul de 5 minute.
- Se memorează doar lumânările istorice complete.

Procesul de warmup nu trebuie să includă informații private ale utilizatorilor sau Watchlist-uri individuale.

Procesul este limitat prin următoarele reguli:

- Maximum 500 de simboluri Stock.
- Maximum 500 de chei History corespunzătoare.
- Maximum 20 de citiri simultane din sursă.
- Executare cu prioritate redusă, care se oprește temporar atunci când cererile normale ale utilizatorilor au nevoie de capacitatea disponibilă a bazei de date.

Astfel, procesul de warmup nu consumă toate resursele Market Data Store.

### 4.2. Încălzirea cache-ului după recuperare

După repornirea Redis sau după restabilirea disponibilității acestuia, sistemul trebuie să reconstruiască treptat același grup limitat de chei publice solicitate frecvent.

Procesul trebuie să respecte următorii pași:

1. Identificarea celor mai solicitate chei publice.
2. Citirea datelor valide din Market Data Store.
3. Completarea Redis.
4. Permiterea instanțelor Dashboard să completeze cache-urile L1 prin cereri normale.
5. Monitorizarea latenței bazei de date și a întârzierii de replicare în timpul recuperării.

Sistemul nu trebuie să încerce să încarce simultan toate simbolurile posibile și toate combinațiile de date istorice.

### 4.3. Warmup incomplet

Dacă procesul de warmup nu este finalizat, aplicația continuă să utilizeze strategia normală Cache-Aside.

O cheie care lipsește este considerată un cache miss.

Dashboard încearcă să citească Market Data Store dacă există capacitate disponibilă pentru citirile de rezervă.

Dacă sursa durabilă poate furniza un rezultat valid, utilizatorul îl primește, iar cache-ul este completat.

Dacă sursa nu poate furniza rezultatul, utilizatorul vede un mesaj explicit de indisponibilitate.

### 4.4. Capacitate de rezervă epuizată

Defectarea cache-ului poate determina trimiterea unui număr foarte mare de cereri către Market Data Store.

Pentru a evita supraîncărcarea bazei de date, cererile de rezervă către sursă trebuie limitate și controlate.

Market Data Store are o capacitate totală de 800 RPS pentru citirile publice obișnuite.

Sistemul nu trebuie să permită depășirea capacității sigure măsurate.

Atunci când limita cererilor de rezervă este atinsă:

- Noile citiri din sursă sunt respinse sau amânate temporar.
- Aplicația returnează HTTP `503 Service Unavailable`.
- Răspunsul poate include antetul `Retry-After`.
- Utilizatorul vede un mesaj care indică indisponibilitatea temporară a serviciului.
- Aplicația nu returnează un preț invalid sau prea vechi.

Această regulă protejează Market Data Store în timpul indisponibilității Redis, al pornirii la rece și al unui proces de warmup incomplet.

---

## 5. Implementarea căii Redis folosind comenzi

### 5.1. Verificarea conexiunii Redis

După instalarea și pornirea Redis, verificăm dacă serverul este disponibil:

```bash
redis-cli PING
```

Rezultatul așteptat:

```text
PONG
```

Exemplele următoare utilizează date demonstrative pentru a prezenta operațiile de cache.

### 5.2. Comenzile Redis pentru Stock price

**Pasul 1. Verificarea existenței cheii**

```bash
redis-cli GET stock-price:v1:NASDAQ:AAPL:USD
```

Rezultatul așteptat:

```text
(nil)
```

Cheia nu există, deci Redis returnează un cache miss.

**Pasul 2. Citirea din sursa durabilă**

Dashboard citește prețul acceptat AAPL din Market Data Store.

Exemplu de rezultat din sursă:

```json
{
  "symbol": "AAPL",
  "price": 271.35,
  "currency": "USD",
  "source_time": "2026-11-11T12:00:00Z",
  "status": "accepted"
}
```

Aplicația adaugă câmpul `cached_at`, care reprezintă momentul în care rezultatul este copiat în Redis.

**Pasul 3. Salvarea rezultatului în Redis**

```bash
redis-cli SET stock-price:v1:NASDAQ:AAPL:USD '{"symbol":"AAPL","price":271.35,"currency":"USD","source_time":"2026-11-11T12:00:00Z","cached_at":"2026-11-11T12:00:02Z","status":"accepted"}' EX 10
```

Rezultatul așteptat:

```text
OK
```

Opțiunea `EX 10` stabilește o perioadă de expirare de 10 secunde.

**Valoarea JSON stocată:**

```json
{
  "symbol": "AAPL",
  "price": 271.35,
  "currency": "USD",
  "source_time": "2026-11-11T12:00:00Z",
  "cached_at": "2026-11-11T12:00:02Z",
  "status": "accepted"
}
```

**Pasul 4. Citirea din nou a cheii**

```bash
redis-cli GET stock-price:v1:NASDAQ:AAPL:USD
```

Rezultatul așteptat: Redis returnează valoarea JSON salvată anterior.

**Pasul 5. Verificarea timpului rămas până la expirare**

```bash
redis-cli TTL stock-price:v1:NASDAQ:AAPL:USD
```

Exemplu de rezultat:

```text
8
```

Aceasta este o valoare demonstrativă a timpului rămas, exprimat în secunde. Rezultatul real depinde de timpul trecut de la executarea comenzii `SET`.

### 5.3. Comenzile Redis pentru History

**Pasul 1. Verificarea existenței cheii**

```bash
redis-cli GET history:v1:NASDAQ:AAPL:5m:2026-11-11T11:00Z:2026-11-11T12:00Z:USD:raw:v1
```

Rezultatul așteptat:

```text
(nil)
```

Cheia nu există în Redis.

**Pasul 2. Citirea din sursa durabilă**

Dashboard citește lumânările istorice complete de 5 minute din Market Data Store.

Exemplu de rezultat din sursă:

```json
{
  "symbol": "AAPL",
  "interval": "5m",
  "currency": "USD",
  "adjustment": "raw",
  "bars": [
    {
      "time": "2026-11-11T11:50:00Z",
      "open": 270.80,
      "high": 271.20,
      "low": 270.60,
      "close": 271.00
    },
    {
      "time": "2026-11-11T11:55:00Z",
      "open": 271.00,
      "high": 271.50,
      "low": 270.90,
      "close": 271.35
    }
  ]
}
```

Aplicația adaugă marcajul temporal `cached_at` înainte de salvarea rezultatului.

**Pasul 3. Salvarea rezultatului în Redis**

```bash
redis-cli SET history:v1:NASDAQ:AAPL:5m:2026-11-11T11:00Z:2026-11-11T12:00Z:USD:raw:v1 '{"symbol":"AAPL","interval":"5m","currency":"USD","adjustment":"raw","bars":[{"time":"2026-11-11T11:50:00Z","open":270.80,"high":271.20,"low":270.60,"close":271.00},{"time":"2026-11-11T11:55:00Z","open":271.00,"high":271.50,"low":270.90,"close":271.35}],"cached_at":"2026-11-11T12:00:05Z"}' EX 300
```

Rezultatul așteptat:

```text
OK
```

Opțiunea `EX 300` stabilește o perioadă de expirare de 300 de secunde.

**Valoarea JSON stocată:**

```json
{
  "symbol": "AAPL",
  "interval": "5m",
  "currency": "USD",
  "adjustment": "raw",
  "bars": [
    {
      "time": "2026-11-11T11:50:00Z",
      "open": 270.80,
      "high": 271.20,
      "low": 270.60,
      "close": 271.00
    },
    {
      "time": "2026-11-11T11:55:00Z",
      "open": 271.00,
      "high": 271.50,
      "low": 270.90,
      "close": 271.35
    }
  ],
  "cached_at": "2026-11-11T12:00:05Z"
}
```

**Pasul 4. Citirea din nou a cheii**

```bash
redis-cli GET history:v1:NASDAQ:AAPL:5m:2026-11-11T11:00Z:2026-11-11T12:00Z:USD:raw:v1
```

Rezultatul așteptat: Redis returnează valoarea JSON salvată anterior.

**Pasul 5. Verificarea timpului rămas până la expirare**

```bash
redis-cli TTL history:v1:NASDAQ:AAPL:5m:2026-11-11T11:00Z:2026-11-11T12:00Z:USD:raw:v1
```

Exemplu de rezultat:

```text
298
```

Rezultatul real depinde de timpul trecut de la executarea comenzii `SET`.

### 5.4. De ce TTL-ul Redis nu garantează actualitatea datelor din sursă?

TTL indică doar timpul rămas până când o înregistrare expiră din Redis.

Acesta nu indică momentul în care au fost generate datele originale despre piață.

De exemplu, un preț Stock poate fi copiat în Redis la ora 12:00:02, dar marcajul temporal original al furnizorului poate fi 11:40:00.

Chiar dacă înregistrarea Redis are aproape întreaga perioadă TTL rămasă, prețul original este deja vechi de 20 de minute.

Prin urmare, aplicația trebuie să verifice ambele marcaje temporale:

- `cached_at`: momentul în care valoarea a fost copiată în cache.
- `source_time`: momentul în care prețul original a fost generat de furnizor.

Marcajul temporal al sursei este necesar pentru respectarea limitei de vechime de 15 minute stabilite în laboratorul 2.

Pentru History trebuie păstrate și marcajele temporale originale ale lumânărilor istorice. Memorarea în cache nu trebuie să modifice perioada reprezentată de o lumânare.

### 5.5. Alegerea metodei de persistență Redis

Aleg varianta **fără persistență pe disc (No disk persistence)** pentru Redis.

Redis este utilizat doar ca un cache temporar, nu ca sursă durabilă a datelor aplicației.

Market Data Store rămâne responsabil pentru păstrarea prețurilor acceptate, a timpilor furnizorului și a datelor istorice.

Dacă Redis se repornește:

1. Redis pornește cu un cache gol.
2. Înregistrările anterioare din cache nu mai sunt disponibile.
3. Instanțele Dashboard detectează cache miss.
4. Aplicația citește Market Data Store dacă există capacitate de rezervă.
5. Rezultatele obținute cu succes sunt salvate din nou în Redis.
6. Instanțele Dashboard reconstruiesc treptat cache-urile locale L1.

Datele acceptate despre piață nu se pierd, deoarece acestea rămân păstrate în Market Data Store.

Activarea RDB sau AOF ar putea ajuta la restaurarea unor înregistrări din cache, dar nu este necesară pentru corectitudinea sistemului. Orice înregistrare restaurată trebuie verificată în continuare conform regulilor de actualitate a datelor din sursă.

---

## 6. Modificări față de deciziile din laboratoarele precedente

Laboratorul 4 păstrează deciziile importante stabilite în laboratoarele 2 și 3.

| Decizie anterioară | Tratament în laboratorul 4 |
|---|---|
| Latența P95 pentru citirile corecte trebuie să fie sub 2 secunde | Păstrată |
| Datele Stock price mai vechi de 15 minute sunt indisponibile | Păstrată |
| Întârzierea furnizorului este de aproximativ 15 minute | Păstrată |
| Prețurile lipsă nu trebuie reprezentate prin zero | Păstrată |
| Datele acceptate despre piață sunt salvate în Market Data Store | Păstrată |
| Conturile și Watchlist-urile utilizatorilor sunt păstrate în User Database | Păstrată |
| Citirile obișnuite nu solicită automat date noi de la furnizor | Păstrată |
| Market Data Collector validează datele înainte de salvare | Păstrată |
| Dashboard utilizează mai multe instanțe echivalente | Adăugată |
| L7 Load Balancer cu Round Robin | Adăugată |
| Write Leader și două Read Replicas | Adăugate |
| Cache local L1 și Redis L2 | Adăugate |
| Contracte cache pentru Stock price și History | Adăugate |
| Reguli pentru warmup și citiri de rezervă | Adăugate |

Principala modificare arhitecturală constă în introducerea scalării orizontale, a replicării pentru citirea bazei de date și a celor două niveluri de cache.

Limitele principale ale sistemului rămân aceleași: Market Data Provider furnizează informații externe, Market Data Collector le validează, iar Market Data Store păstrează datele acceptate.

---

## 7. Concluzie

În cadrul acestui laborator am aplicat conceptele de scalare orizontală, distribuire a cererilor, replicare a bazei de date și memorare în cache pentru sistemul Personal Investment Dashboard.

Calculele au demonstrat că sistemul necesită patru instanțe Dashboard READY pentru a procesa capacitatea de 720 RPS, inclusiv în cazul în care una dintre instanțe se oprește. După pierderea unei instanțe, celelalte trei pot procesa 750 RPS.

Pentru Market Data Store am ales o arhitectură cu un Write Leader și două Read Replicas, care oferă o capacitate totală de 800 RPS pentru citirile publice obișnuite.

Am ales un L7 Load Balancer cu metoda Round Robin, deoarece instanțele Dashboard procesează cereri Stock price cu un cost asemănător și pot primi cereri în mod succesiv.

Am proiectat două cazuri de utilizare pentru cache: Stock price și History. Ambele folosesc memoria locală L1 și un cache Redis partajat. Cheile includ parametrii necesari pentru identificarea datelor publice și nu conțin informații private ale utilizatorilor.

Exemplele Redis demonstrează verificarea existenței unei chei, citirea din sursa durabilă, salvarea valorilor JSON cu timp de expirare, citirea ulterioară a valorilor și verificarea timpului rămas până la expirare.

În final, am definit reguli de warmup și fallback pentru a preveni supraîncărcarea Market Data Store atunci când Redis este indisponibil sau cache-ul este gol.

**Concluzie generală:** Scalarea orizontală mărește capacitatea aplicației, replicile bazei de date reduc presiunea asupra citirilor, iar cache-ul elimină operațiile repetate. Totuși, Market Data Store rămâne sursa principală și durabilă a informațiilor, iar fiecare preț memorat în cache trebuie să respecte în continuare cerințele de actualitate stabilite în laboratoarele precedente.
