# SYSTEM-DESIGN.md
# Planificatorul „Ziua Mea” – Personal Daily Planner

## 1. Problem and Scope

### 1.1. Problem

Planificatorul „Ziua Mea” este o aplicație mobilă care ajută utilizatorii să-și organizeze activitățile zilnice într-un singur loc. Utilizatorii pot crea sarcini, pot stabili priorități și termene-limită, pot organiza activitățile pe categorii și pot urmări progresul realizat.

Aplicația trebuie să păstreze datele fiecărui utilizator separat, să sincronizeze modificările cu serverul și să ofere acces rapid la sarcinile zilei. De asemenea, aplicația poate trimite notificări pentru sarcinile care se apropie de termen și poate înregistra sesiunile de concentrare.

### 1.2. Product Promise

Aplicația oferă utilizatorului o modalitate simplă și organizată de a-și planifica ziua, de a urmări activitățile și de a înțelege progresul personal.

### 1.3. Actors

| Actor | Responsabilitate |
|---|---|
| User | Creează și gestionează sarcini, consultă calendarul și statisticile. |
| Mobile Client | Interfața mobilă prin care utilizatorul interacționează cu sistemul. |
| Planner API | Procesează cererile, aplică regulile aplicației și gestionează accesul la date. |
| Notification Provider | Serviciu extern care livrează notificările push. |
| Scheduler | Identifică sarcinile pentru care trebuie programate sau trimise notificări. |

### 1.4. Goals

Sistemul trebuie să permită:

- Înregistrarea și autentificarea utilizatorilor.
- Crearea, modificarea, vizualizarea și ștergerea sarcinilor.
- Stabilirea priorității, categoriei și termenului-limită pentru fiecare sarcină.
- Marcarea sarcinilor ca finalizate sau nefinalizate.
- Vizualizarea sarcinilor pentru o anumită zi.
- Consultarea calendarului și a progresului zilnic.
- Înregistrarea sesiunilor de concentrare cu ajutorul unui cronometru.
- Calcularea punctelor și a seriilor de zile active (streak).
- Programarea notificărilor pentru sarcinile cu termen apropiat.
- Păstrarea datelor private pentru fiecare utilizator.
- Sincronizarea modificărilor între aplicație și server.

### 1.5. Non-goals

Următoarele funcționalități nu fac parte din scopul versiunii actuale:

- Rețea socială și distribuirea publică a sarcinilor.
- Chat între utilizatori.
- Gestionarea proiectelor complexe pentru echipe.
- Integrarea cu sisteme externe de management al întreprinderilor.
- Recomandări automate bazate pe inteligență artificială.
- Facturare sau abonamente plătite.
- Sincronizare cu toate aplicațiile de calendar existente.

### 1.6. Main Constraints

- Aplicația este destinată în principal dispozitivelor mobile.
- Comunicarea dintre client și server se face prin HTTPS.
- Datele personale și sarcinile trebuie asociate unui utilizator autentificat.
- Serverul este sursa autoritară pentru sarcinile salvate și progresul confirmat.
- Notificările depind de disponibilitatea serviciului extern de push.
- Aplicația trebuie să poată afișa datele salvate local atunci când conexiunea este temporar indisponibilă.
- Modificările efectuate offline trebuie sincronizate ulterior, fără a crea duplicate.
- Fusul orar al utilizatorului trebuie luat în considerare la stabilirea zilei și a termenelor-limită.

---

## 2. Functional Requirements

### 2.1. MUST

Sistemul MUST:

1. Permite înregistrarea și autentificarea utilizatorilor.
2. Permite utilizatorului autentificat să vizualizeze propriile sarcini.
3. Permite crearea unei sarcini cu titlu obligatoriu.
4. Permite modificarea și ștergerea unei sarcini.
5. Permite stabilirea priorității: Low, Medium sau High.
6. Permite asocierea unei categorii și a unei date cu sarcina.
7. Permite marcarea unei sarcini ca finalizată sau nefinalizată.
8. Verifica proprietarul sarcinii înainte de citire sau modificare.
9. Păstra modificările confirmate în baza de date.
10. Sincroniza modificările offline după restabilirea conexiunii.
11. Evita crearea duplicatelor la repetarea unei cereri de sincronizare.
12. Afișa progresul zilnic pe baza sarcinilor finalizate.
13. Înregistra sesiunile de concentrare și durata acestora.
14. Programa notificări pentru sarcinile care au o oră de reamintire.
15. Returna erori HTTP corespunzătoare pentru cereri invalide sau neautorizate.

### 2.2. SHOULD

Sistemul SHOULD:

1. Utiliza cache local pentru afișarea rapidă a sarcinilor recente.
2. Permite utilizarea aplicației în regim offline pentru operațiile de bază.
3. Sincroniza automat datele când conexiunea revine.
4. Utiliza paginare pentru istoricul extins al sarcinilor.
5. Înregistra erorile de sincronizare și notificare.
6. Reîncerca trimiterea notificărilor care au eșuat temporar.
7. Monitoriza timpul de răspuns și disponibilitatea API-ului.
8. Permite utilizatorului să dezactiveze notificările.
9. Păstra un istoric al sesiunilor de concentrare.

### 2.3. MUST NOT

Sistemul MUST NOT:

1. Permite unui utilizator să citească sau să modifice sarcinile altui utilizator.
2. Considera o sarcină salvată pe server înainte de confirmarea tranzacției.
3. Crea sarcini duplicate atunci când aceeași operație este retrimisă cu același identificator de idempotency.
4. Acorda puncte de mai multe ori pentru aceeași finalizare.
5. Trimite notificări pentru sarcini șterse sau pentru notificări dezactivate.
6. Expune parole, tokenuri sau date private în loguri.
7. Considera o operație sincronizată dacă serverul nu a confirmat-o.

---

## 3. Quality Attributes and Workload

Valorile din această secțiune sunt ținte inițiale de proiectare și presupuneri pentru un prototip care poate crește în timp. Ele trebuie validate prin testare.

### 3.1. Performance

| Metrică | Target | Condiție |
|---|---|---|
| Task list read latency | P95 sub 2 secunde | Cereri normale de citire |
| Task create/update latency | P95 sub 2 secunde | Cereri online normale |
| API instance capacity | 200 RPS | O instanță pregătită, estimare |
| Initial user workload | 1000 utilizatori activi | Estimare pentru dimensionare |
| Local task cache TTL | 30 secunde | Date afișate în client |
| Shared API cache TTL | 15 secunde | Date generale care pot fi cache-uite |
| Sync retry | Backoff progresiv | Erori temporare de rețea |

### 3.2. Availability and Scaling

| Componentă | Configurație propusă |
|---|---|
| Planner API | Minimum 2 instanțe READY |
| Maximum API instances | 6 |
| Autoscaling target | CPU aproximativ 60% |
| Load balancing | Layer 7 |
| Database | 1 Primary + 1 Read Replica |
| Client cache | Local database / storage |
| Shared cache | Redis |
| Notification processing | Scheduler + worker |

Două instanțe API permit continuarea servirii cererilor dacă una dintre instanțe devine indisponibilă. Capacitatea reală trebuie verificată prin teste de încărcare.

### 3.3. Data Consistency and Offline Behavior

- Baza de date de pe server este sursa autoritară pentru datele confirmate.
- Clientul păstrează o copie locală pentru afișare și pentru operațiile offline.
- Fiecare operație offline primește un identificator unic de operație.
- La reconectare, clientul trimite operațiile în așteptare către API.
- Serverul verifică proprietarul, validează datele și evită procesarea repetată a aceleiași operații.
- Dacă două dispozitive modifică aceeași sarcină, serverul compară versiunea înregistrării și poate returna un conflict pentru rezolvare.
- O modificare locală nu este afișată ca sincronizată până când serverul nu confirmă salvarea.

### 3.4. Assumptions

- Sistemul începe cu aproximativ 1000 de utilizatori activi.
- Utilizatorii consultă mai des sarcinile decât modifică setările contului.
- O parte dintre utilizatori pot lucra temporar fără internet.
- Serviciul de notificări push poate avea întârzieri sau întreruperi.
- Utilizatorii pot folosi aplicația de pe mai multe dispozitive.
- Țintele de performanță sunt ipoteze de proiectare, nu rezultate măsurate.

---

## 4. Architecture

### 4.1. System View

Diagrama prezintă sistemul, utilizatorul și dependența externă pentru notificări.

```mermaid
flowchart LR
    User["User"]
    System["Ziua Mea Planner System"]
    Push["External Push Notification Provider"]

    User -->|"HTTPS requests"| System
    System -->|"Push notification request"| Push
    Push -->|"Delivery status"| System
    Push -->|"Notification"| User
```

#### Responsabilități

**User**
- Creează și organizează sarcini.
- Consultă calendarul și progresul.
- Primește notificări.

**Ziua Mea Planner System**
- Gestionează autentificarea.
- Procesează operațiile asupra sarcinilor.
- Sincronizează datele clientului.
- Calculează progresul și punctele.
- Programează notificările.

**External Push Notification Provider**
- Primește cererile de notificare.
- Livrează notificările către dispozitive.
- Returnează starea livrării, în măsura în care serviciul o oferă.

### 4.2. Container View

```mermaid
flowchart TB
    User["User"]
    subgraph System["Ziua Mea Planner System"]
        Client["Mobile Client"]
        LocalDB[("Local Storage")]
        LB["Layer 7 Load Balancer"]
        API["Planner API Instances"]
        Redis[("Redis Cache")]
        DB[("Planner Database")]
        Scheduler["Notification Scheduler"]
        Worker["Notification Worker"]
    end

    Push["Push Notification Provider"]

    User --> Client
    Client <-->|"Read / write local data"| LocalDB
    Client -->|"HTTPS API requests / sync"| LB
    LB --> API
    API -->|"Cache reads"| Redis
    API -->|"Persistent reads / writes"| DB
    Scheduler -->|"Find due reminders"| DB
    Scheduler --> Worker
    Worker -->|"Send notification"| Push
    Push -->|"Delivery"| User
```

### 4.3. Container Responsibilities

| Container | Responsabilitate |
|---|---|
| Mobile Client | Interfața mobilă și interacțiunea utilizatorului |
| Local Storage | Păstrează local sarcini și operații în așteptarea sincronizării |
| Layer 7 Load Balancer | Distribuie cererile către instanțele API |
| Planner API | Gestionează endpoint-urile, autentificarea și regulile aplicației |
| Redis Cache | Păstrează temporar date frecvent solicitate |
| Planner Database | Stochează utilizatori, sarcini, categorii, sesiuni și operații de sincronizare |
| Notification Scheduler | Identifică notificările care trebuie procesate |
| Notification Worker | Trimite notificările către serviciul extern |
| Push Notification Provider | Livrează notificările către dispozitive |

### 4.4. Important State and Source of Truth

| Informație | Sursa autoritară |
|---|---|
| Datele contului | User table / identity provider |
| Sarcini confirmate | Task table |
| Categorii | Category table |
| Sesiuni de concentrare | FocusSession table |
| Puncte și progres | UserProgress table sau valori calculate din evenimente confirmate |
| Operații de sincronizare | SyncOperation table |
| Starea notificărilor | Reminder table |
| Copii temporare | Local Storage și Redis |

Planner Database este sursa autoritară pentru sarcinile și progresul confirmate. Local Storage ajută aplicația să funcționeze offline, dar nu înlocuiește confirmarea serverului. Redis conține copii temporare și poate fi reconstruit din baza de date.

### 4.5. Main Data Entities

- **User**: utilizatorul aplicației.
- **Task**: titlu, descriere, prioritate, categorie, termen-limită și stare.
- **Category**: categoria unei sarcini.
- **FocusSession**: începutul, sfârșitul și durata unei sesiuni de concentrare.
- **Reminder**: momentul programat și starea notificării.
- **SyncOperation**: identificatorul operației, utilizatorul, tipul operației și rezultatul procesării.
- **UserProgress**: punctele și statisticile confirmate ale utilizatorului.

---

## 5. Main Flow and Failures

### 5.1. Main User Journey – Crearea unei sarcini

```mermaid
sequenceDiagram
    actor User
    participant Client as Mobile Client
    participant Local as Local Storage
    participant LB as Load Balancer
    participant API as Planner API
    participant DB as Planner Database

    User->>Client: Completează o sarcină
    Client->>Client: Validează titlul
    Client->>Local: Salvează local operația în așteptare
    Client->>LB: POST /tasks + operation_id
    LB->>API: Forward request
    API->>API: Verifică autentificarea și proprietarul
    API->>DB: Salvează sarcina și operation_id
    DB-->>API: Confirmare tranzacție
    API-->>Client: 201 Created + task
    Client->>Local: Marchează operația sincronizată
    Client-->>User: Afișează sarcina salvată
```

### 5.2. Success Point

Crearea unei sarcini este considerată reușită pe server numai după ce Planner Database confirmă tranzacția care salvează sarcina și identificatorul operației.

Clientul poate afișa temporar sarcina local, cu starea „În așteptarea sincronizării”. După confirmarea serverului, starea devine „Sincronizată”.

### 5.3. Dependency Failures

| Dependență indisponibilă | Comportamentul sistemului |
|---|---|
| Internet / API | Sarcina rămâne în Local Storage ca operație nesincronizată și se reîncearcă ulterior |
| Redis | API citește datele necesare din baza de date |
| O instanță API | Load Balancer trimite cererea către altă instanță READY |
| Planner Database | Serverul nu confirmă salvarea; clientul păstrează operația în așteptare |
| Push Provider | Notificarea rămâne în starea retry/pending și este reîncercată conform politicii |
| Scheduler | Notificările neprocesate rămân în baza de date și pot fi preluate la următoarea execuție |

Sistemul nu trebuie să afișeze o operație ca sincronizată înainte de confirmarea bazei de date.

---

## 6. Solutions and Decision

Au fost analizate două variante arhitecturale pentru aplicație.

### 6.1. Option A – Modular Monolith with Shared Cache

Aplicația este implementată ca un singur serviciu modular. Modulele pentru Tasks, Calendar, Progress, Focus Sessions și Notifications sunt organizate separat în cod, dar sunt găzduite în aceeași aplicație Planner API.

Sistemul utilizează o bază de date comună, Redis și un worker pentru notificări.

**Avantaje:**
- Arhitectură mai simplă.
- Implementare și testare mai ușoare.
- Mai puține comunicări între servicii.
- Costuri operaționale mai mici.
- Tranzacțiile între module sunt mai ușor de gestionat.

**Dezavantaje:**
- Modulele principale sunt scalate împreună.
- O problemă majoră în aplicație poate afecta mai multe funcționalități.
- Separarea infrastructurii pe funcționalități este limitată.

### 6.2. Option B – Microservices Architecture

Funcționalitățile sunt separate în servicii independente:

- Task Service.
- Calendar Service.
- Progress Service.
- Focus Session Service.
- Notification Service.

Fiecare serviciu poate avea propriul ciclu de dezvoltare și scalare.

**Avantaje:**
- Scalare independentă.
- Separarea responsabilităților.
- Izolarea mai bună a unor defecțiuni.
- Posibilitatea dezvoltării independente a serviciilor.

**Dezavantaje:**
- Comunicare mai complexă între servicii.
- Monitorizare și debugging mai dificile.
- Gestionarea consistenței datelor este mai complicată.
- Costuri mai mari de infrastructură și mentenanță.

### 6.3. Decision

**Varianta aleasă: Option A – Modular Monolith with Shared Cache.**

Această variantă este potrivită pentru dimensiunea inițială a aplicației. Funcționalitățile pot fi separate logic în module, fără costul operațional al mai multor microservicii.

Cerințele de performanță pot fi susținute prin mai multe instanțe Planner API, Redis și o bază de date configurată pentru citiri distribuite.

### 6.4. Consequences

**Consecință pozitivă:**

Aplicația este mai simplu de implementat, testat și administrat. Datele pot fi gestionate prin tranzacții comune, iar modulele au responsabilități clare.

**Consecință negativă:**

Modulele nu pot fi scalate complet independent. Dacă volumul notificărilor sau al sesiunilor de concentrare crește foarte mult, poate deveni necesară separarea acestor funcționalități într-un serviciu independent.

---

## 7. Risks and Open Questions

| Risc / Întrebare | Impact | Owner | Next Action | Deadline |
|---|---|---|---|---|
| Sincronizarea offline poate fi întreruptă | Modificări rămase nesincronizate | Mobile Developer | Testarea cozii de operații și a reluării sincronizării | Înainte de lansare |
| Aceeași operație poate fi trimisă de mai multe ori | Sarcini sau puncte duplicate | Backend Engineer | Implementarea idempotency key și a constrângerilor unice | Înainte de implementarea sincronizării |
| Două dispozitive modifică aceeași sarcină | Pierderea unei modificări | Backend Engineer | Definirea regulii de versionare și rezolvare a conflictelor | Înainte de sincronizarea multi-device |
| Push Provider poate fi indisponibil | Notificări întârziate | Backend Engineer | Implementarea retry și monitorizarea livrării | Înainte de lansare |
| Fusul orar poate diferi între dispozitive | Notificări la ore incorecte | System Designer | Stocarea momentelor în UTC și conversia la afișare | Înainte de implementarea reminderelor |
| Numărul utilizatorilor poate crește | Depășirea capacității estimate | System Designer | Recalcularea workload-ului și testarea încărcării | La creșterea traficului |


## Conclusion

În acest document a fost definită arhitectura generală a aplicației Planificatorul „Ziua Mea”.

Au fost prezentate scopul sistemului, actorii, cerințele funcționale, cerințele de calitate, componentele principale, sursele autoritare de date, fluxul utilizatorului și comportamentul sistemului în cazul unor defecțiuni.

Au fost comparate două variante arhitecturale: Modular Monolith și Microservices. A fost aleasă varianta Modular Monolith with Shared Cache deoarece oferă un echilibru potrivit între simplitate, performanță și complexitate operațională pentru versiunea inițială a aplicației.
