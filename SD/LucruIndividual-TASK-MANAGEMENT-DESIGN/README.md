# TASK-MANAGEMENT-DESIGN.md
# Feature Design – Task Management and Offline Synchronization

## 1. Feature Overview

### 1.1. Purpose

Acest document descrie proiectarea la nivel mediu a funcționalității de gestionare a sarcinilor (Task Management) din aplicația Planificatorul „Ziua Mea”.

Funcționalitatea permite utilizatorului să creeze, consulte, modifice și șteargă sarcini. Aplicația trebuie să permită și lucrul temporar offline, păstrând operațiile locale până când conexiunea la server este restabilită.

### 1.2. Why This Feature Needs a Medium-Level Design

Funcționalitatea nu reprezintă doar un set de operații CRUD simple. Ea implică mai multe componente și reguli importante:

- Mobile Client păstrează local sarcinile și operațiile nesincronizate.
- Planner API autentifică utilizatorul și validează cererile.
- Planner Database păstrează datele confirmate.
- Sistemul de sincronizare retrimite operațiile după restabilirea conexiunii.
- Identificatorii de operație previn procesarea repetată a aceleiași cereri.
- Verificarea proprietarului protejează datele private.
- Versionarea permite detectarea modificărilor concurente.

Prin urmare, este necesară descrierea interacțiunilor, a datelor persistente, a regulilor de corectitudine și a comportamentului în caz de eroare.

### 1.3. Scope

**Included:**
- Crearea unei sarcini.
- Citirea sarcinilor utilizatorului.
- Modificarea unei sarcini.
- Ștergerea unei sarcini.
- Salvarea locală a operațiilor offline.
- Sincronizarea operațiilor după reconectare.
- Verificarea proprietarului.
- Prevenirea duplicatelor.
- Detectarea conflictelor de versiune.

**Not included:**
- Trimiterea notificărilor push.
- Calcularea statisticilor și streak-urilor.
- Partajarea sarcinilor între utilizatori.
- Gestionarea proiectelor de echipă.

---

## 2. Requirements

### 2.1. MUST

1. Utilizatorul autentificat poate crea o sarcină.
2. Titlul sarcinii este obligatoriu.
3. Sarcina poate avea descriere, prioritate, categorie și termen-limită.
4. Utilizatorul poate consulta numai propriile sarcini.
5. Utilizatorul poate modifica sau șterge numai sarcinile proprii.
6. Fiecare operație de sincronizare are un identificator unic.
7. Serverul nu procesează de două ori aceeași operație cu același identificator.
8. Serverul salvează sarcina și rezultatul operației în mod atomic.
9. Clientul marchează o operație drept sincronizată numai după confirmarea serverului.
10. Serverul verifică versiunea sarcinii la modificările concurente.
11. Operațiile care eșuează temporar rămân disponibile pentru retry.

### 2.2. MUST NOT

1. Sistemul nu trebuie să permită accesul la sarcinile altui utilizator.
2. Sistemul nu trebuie să creeze duplicate la retry-ul aceleiași operații.
3. Sistemul nu trebuie să suprascrie în tăcere o versiune mai nouă a unei sarcini.
4. Clientul nu trebuie să considere o operație sincronizată fără răspuns de confirmare.
5. O cerere invalidă nu trebuie salvată în baza de date.

---

## 3. Applications and Data

### 3.1. Components

| Componentă | Responsabilitate în feature |
|---|---|
| Mobile Client | Interfața, validarea de bază și gestionarea cozii offline |
| Local Storage | Păstrează copia locală a sarcinilor și operațiile în așteptare |
| Load Balancer | Distribuie cererile API |
| Planner API | Autentifică, autorizează, validează și procesează operațiile |
| Planner Database | Păstrează sarcinile confirmate și identificatorii operațiilor |

### 3.2. Stored Data

#### Task

| Câmp | Descriere |
|---|---|
| task_id | Identificator unic al sarcinii |
| user_id | Proprietarul sarcinii |
| title | Titlul obligatoriu |
| description | Descriere opțională |
| priority | Low, Medium sau High |
| category_id | Categoria sarcinii |
| due_at | Termen-limită, dacă există |
| is_completed | Starea de finalizare |
| version | Versiunea înregistrării |
| created_at | Data creării |
| updated_at | Data ultimei modificări |
| deleted_at | Data ștergerii logice, dacă este cazul |

#### SyncOperation

| Câmp | Descriere |
|---|---|
| operation_id | Identificator unic al operației |
| user_id | Utilizatorul care a inițiat operația |
| operation_type | Create, Update sau Delete |
| task_id | Sarcina vizată |
| status | Processing, Completed sau Rejected |
| response_reference | Referință la rezultatul procesării |
| created_at | Momentul inițierii |

În baza de date, `operation_id` trebuie să fie unic. Astfel, aceeași operație nu poate fi procesată de mai multe ori ca operație nouă.

### 3.3. Correctness and Access Rules

**Ownership rule**

Pentru orice citire sau modificare, API verifică dacă `task.user_id` corespunde utilizatorului autentificat. Identificatorul proprietarului este preluat din identitatea autentificată, nu acceptat ca dovadă din corpul cererii.

**Idempotency rule**

Clientul generează un `operation_id` unic pentru fiecare operație logică. Dacă aceeași cerere este retrimisă cu același `operation_id`, serverul returnează rezultatul deja înregistrat, fără a repeta modificarea.

**Atomicity rule**

Salvarea sarcinii și înregistrarea operației de sincronizare trebuie realizate în aceeași tranzacție. Astfel, sistemul evită situația în care sarcina este salvată, dar operația nu este înregistrată, sau invers.

**Version rule**

Fiecare sarcină are un câmp `version`. O modificare trimite versiunea pe care clientul a citit-o. Dacă versiunea din baza de date este diferită, API returnează un conflict (HTTP 409), iar clientul trebuie să reîncarce datele și să rezolve conflictul.

**Validation rule**

Titlul nu poate fi gol sau format numai din spații. Prioritatea trebuie să fie una dintre valorile permise. Datele invalide sunt respinse înainte de salvare.

---

## 4. API Design

Exemple de endpoint-uri pentru această funcționalitate:

| Method | Endpoint | Scop |
|---|---|---|
| GET | `/tasks?date=YYYY-MM-DD` | Citește sarcinile utilizatorului pentru o zi |
| GET | `/tasks/{taskId}` | Citește o sarcină |
| POST | `/tasks` | Creează o sarcină |
| PUT | `/tasks/{taskId}` | Modifică o sarcină |
| DELETE | `/tasks/{taskId}` | Șterge o sarcină |

Pentru operațiile care modifică date, clientul transmite `operation_id`. Pentru actualizări, transmite și versiunea așteptată.

Exemplu conceptual de cerere pentru creare:

```json
{
  "operation_id": "unique-operation-id",
  "title": "Pregătirea laboratorului",
  "description": "Repetarea cerințelor și verificarea documentului",
  "priority": "High",
  "due_at": "2026-12-03T18:00:00Z"
}
```

Exemple de răspunsuri:

- `201 Created` – sarcina a fost creată.
- `200 OK` – operația a fost deja procesată și rezultatul este returnat din nou.
- `400 Bad Request` – date invalide.
- `401 Unauthorized` – utilizatorul nu este autentificat.
- `404 Not Found` – sarcina nu există sau nu este accesibilă utilizatorului.
- `409 Conflict` – versiunea sarcinii s-a modificat între timp.
- `503 Service Unavailable` – serviciul nu poate procesa temporar cererea.

---

## 5. Normal Path

### 5.1. Create Task Online

```mermaid
sequenceDiagram
    actor User
    participant Client as Mobile Client
    participant Local as Local Storage
    participant LB as Load Balancer
    participant API as Planner API
    participant DB as Planner Database

    User->>Client: Introduce datele sarcinii
    Client->>Client: Validează titlul și câmpurile
    Client->>Local: Salvează operația pending
    Client->>LB: POST /tasks + operation_id
    LB->>API: Forward request
    API->>API: Verifică tokenul și datele
    API->>DB: Începe tranzacția
    API->>DB: Verifică operation_id
    API->>DB: Inserează Task și SyncOperation
    DB-->>API: Commit reușit
    API-->>Client: 201 Created
    Client->>Local: Marchează operația synced
    Client-->>User: Afișează sarcina confirmată
```

### 5.2. Success Point

Operația este confirmată numai după commit-ul tranzacției din Planner Database. În acel moment, sarcina și identificatorul operației sunt persistate.

Dacă aplicația afișează sarcina înainte de confirmarea serverului, aceasta trebuie marcată vizual ca nesincronizată.

---

## 6. Failure and Recovery Paths

### 6.1. Network Failure

Situație: utilizatorul creează o sarcină, dar conexiunea la internet se întrerupe înainte ca serverul să răspundă.

Comportament:

1. Clientul păstrează sarcina și operația în Local Storage.
2. Operația rămâne în starea `Pending`.
3. Interfața indică faptul că sarcina așteaptă sincronizarea.
4. Când conexiunea revine, clientul retrimite operația cu același `operation_id`.
5. Serverul verifică dacă operația a fost deja procesată.
6. Dacă a fost procesată, returnează rezultatul existent.
7. Dacă nu a fost procesată, execută operația și o salvează.
8. Clientul marchează operația ca `Synced` după confirmare.

Acest mecanism rezolvă și cazul în care serverul a salvat sarcina, dar răspunsul s-a pierdut în rețea.

### 6.2. Database Failure

Situație: Planner Database nu este disponibilă.

Comportament:

1. API nu confirmă salvarea.
2. Clientul păstrează operația local.
3. API returnează o eroare temporară, dacă poate răspunde.
4. Clientul reîncearcă ulterior folosind același `operation_id`.
5. După restabilirea bazei de date, operația poate fi procesată.

### 6.3. Concurrent Update

Situație: utilizatorul modifică aceeași sarcină de pe două dispozitive.

Comportament:

1. Ambele dispozitive au citit versiunea 4.
2. Primul dispozitiv salvează modificarea și serverul creează versiunea 5.
3. Al doilea dispozitiv încearcă să salveze o modificare bazată pe versiunea 4.
4. API detectează diferența și returnează `409 Conflict`.
5. Clientul reîncarcă versiunea actuală și îi prezintă utilizatorului conflictul pentru rezolvare.

Sistemul nu suprascrie automat modificarea mai nouă.

---

## 7. Alternative and Decision

Au fost analizate două variante pentru sincronizarea sarcinilor.

### 7.1. Option A – Client Queue with Idempotent API

Clientul păstrează operațiile offline într-o coadă locală. Când conexiunea revine, trimite operațiile către API. Fiecare operație are un identificator unic, iar serverul previne procesarea repetată.

**Avantaje:**
- Funcționează și fără conexiune la internet.
- Operațiile pot fi reluate după întreruperi.
- Identificatorii unici previn duplicatele.
- Comportamentul este relativ simplu de urmărit și testat.

**Dezavantaje:**
- Clientul trebuie să gestioneze coada și stările operațiilor.
- Conflictele dintre dispozitive necesită reguli suplimentare.
- Sincronizarea poate întârzia până la restabilirea conexiunii.

### 7.2. Option B – Online-Only Task Management

Clientul trimite fiecare operație direct către API și solicită conexiune activă pentru orice creare, modificare sau ștergere. Datele pot fi păstrate local doar pentru citire, fără coadă de operații offline.

**Avantaje:**
- Arhitectură mai simplă.
- Nu este necesară gestionarea unei cozi offline.
- Datele sunt actualizate direct pe server.
- Mai puține scenarii de conflict la sincronizare.

**Dezavantaje:**
- Utilizatorul nu poate crea sau modifica sarcini fără internet.
- O întrerupere a conexiunii blochează operațiile.
- Experiența este mai puțin flexibilă pentru utilizatorii mobili.

### 7.3. Decision

**Varianta aleasă: Option A – Client Queue with Idempotent API.**

Aplicația este un planificator mobil, iar utilizatorul trebuie să poată înregistra o sarcină chiar și atunci când nu are conexiune la internet. Coada locală și identificatorii unici permit sincronizarea ulterioară și reduc riscul de duplicate.

### 7.4. Consequences

**Consecință pozitivă:**

Utilizatorul poate continua să-și organizeze activitățile offline. Operațiile sunt păstrate local și trimise către server după restabilirea conexiunii.

**Consecință negativă:**

Logica de sincronizare este mai complexă. Aplicația trebuie să gestioneze stările Pending, Synced și Failed, precum și conflictele dintre modificările făcute de pe dispozitive diferite.

---

## 8. Risks and Open Questions

| Risc / Întrebare | Impact | Owner | Next Action | Deadline |
|---|---|---|---|---|
| Operațiile offline se pot acumula | Sincronizare întârziată | Mobile Developer | Definirea limitei și monitorizarea cozii | Înainte de lansare |
| Clientul poate retrimite o operație | Duplicate | Backend Engineer | Constrângere unică pentru operation_id | Înainte de implementare |
| Două dispozitive modifică aceeași sarcină | Conflict de versiune | Backend Engineer | Testarea răspunsului 409 și a rezolvării | Înainte de sincronizarea multi-device |
| Utilizatorul se deconectează în timpul sincronizării | Operație cu rezultat necunoscut pentru client | Mobile Developer | Păstrarea aceluiași operation_id la retry | Înainte de lansare |
| Stocarea locală poate fi ștearsă | Pierderea operațiilor încă nesincronizate | Mobile Developer | Avertizare și tratarea operațiilor pending | Înainte de lansare |

### 8.1. Open Questions

1. Ce strategie de rezolvare a conflictelor va fi prezentată utilizatorului?
2. Cât timp păstrăm operațiile finalizate în tabelul SyncOperation?
3. Cum se comportă aplicația dacă utilizatorul se autentifică pe alt cont pe același dispozitiv?
4. Ce limită de operații offline este acceptabilă?

Strategia de conflicte și comportamentul la schimbarea contului trebuie stabilite înainte de lansarea sincronizării multi-device.

---

## Conclusion

Acest document descrie proiectarea detaliată a funcționalității Task Management din aplicația Planificatorul „Ziua Mea”.

Au fost definite componentele implicate, datele stocate, endpoint-urile API, regulile de acces și corectitudine, fluxul normal, scenariile de eroare și mecanismele de recuperare.

Au fost comparate două soluții: sincronizarea printr-o coadă locală cu API idempotent și funcționarea exclusiv online. A fost aleasă prima variantă deoarece oferă utilizatorului posibilitatea de a-și organiza sarcinile fără conexiune permanentă la internet, păstrând controlul asupra sincronizării și evitării duplicatelor.
