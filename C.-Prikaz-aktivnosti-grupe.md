## Dnevnik sastajanja

**Kontinuirano osvježavanje**

### 1. sastanak
**Datum:** 10. listopada 2025.  
**Prisustvovali:** Luka Bubnjević, Damjan Crnković, Renato Dolić, Ivan Draženović, Ivan Dražetić, Krešimir Kantolić, Niko Kalle Zirdum

**Teme sastanka:**

**Organizacija:**
- Dogovoreni redoviti sastanci svakog petka nakon laboratorijske vježbe (14:00-16:00)
- Dodatni sastanci po potrebi za front/back timove
- Svaki član ukratko izvještava što je napravio

**Uloge:**
- Team lead: Luka Bubnjević
- Backend tim: Luka Bubnjević, Renato Dolić, Niko Kalle Zirdum
- Frontend tim: Damjan Crnković, Ivan Draženović, Krešimir Kantolić
- Dokumentacija: Ivan Dražetić (glavni), ostali za svoje dijelove
- DevOps: Luka Bubnjević (GitHub, deployment, verzioniranje)

**Tehnologije:**
- Backend: Python (Django 5.2.7), Django REST Framework
- Frontend: Next.js 15.1.5, React 19, TypeScript 5
- Baza podataka: SQLite (development), PostgreSQL (production ready)
- Vanjski servisi: OpenAI API, Google Calendar API, Google OAuth 2.0, Gmail SMTP

**Prvi zadaci:**
- SVI naučiti Git i GitHub workflow:
  - Rad na dev grani
  - Pull requests za sve promjene
  - Code review prije mergea
- Razrada specifikacija aplikacije
- Učenje odabranih tehnologija
- Početno razumijevanje arhitekture sustava

**Specifikacije aplikacije:**

**Uloge:**
- Student (anoniman)
- Psiholog/Caretaker (verificiran)
- Administrator

**Ključne funkcionalnosti:**
- Register/Login (klasični i Google OAuth)
- AI chatbot za emocionalnu podršku
- Zakazivanje termina s psihologom
- Šifrirani privatni dnevnik
- Google Calendar integracija
- Email notifikacije
- Search i pregled psihologa

---

### 2. sastanak
**Datum:** 17. listopada 2025.  
**Trajanje:** 3 sata  
**Prisustvovali:** Svi članovi tima

**Teme sastanka:**

**Izvještaj o napretku:**
- Luka: Postavio osnovnu Django strukturu, definirao apps (accounts, users, appointments)
- Damjan: Učio Next.js i React 19 s App Router arhitekturom
- Renato: Učio Django REST Framework i OAuth2.0
- Ivan Draženović: Učio React komponente i Tailwind CSS
- Ivan Dražetić: Radio na dokumentaciji, opis projektnog zadatka
- Krešimir: Učio React hooks i forme
- Niko: Proučavao Django modele i migracije

**Arhitektura sustava:**
- Rasprava o strukturi Django apps:
  - `accounts` - autentifikacija
  - `users` - profili (Student, Caretaker)
  - `appointments` - zakazivanje termina
  - `assistant` - AI chatbot
  - `calendar_integration` - Google Calendar
  - `journal` - šifrirani dnevnici
- Diskusija o modularnosti i odvojenim odgovornostima

**Zaključak:**
- Backend tim: Nastaviti s modelima i API endpointima
- Frontend tim: Pripremiti osnovne komponente i layout
- Dokumentacija: Nastaviti s funkcionalnim zahtjevima

---

### 3. sastanak
**Datum:** 31. listopada 2025.  
**Trajanje:** 2 sata  
**Prisustvovali:** Svi članovi tima osim jednog

**Teme sastanka:**

**Izvještaj o napretku:**
- Luka: Kreirao User, Student, Caretaker modele s relacijama
- Damjan: Radio na login/signup formama
- Renato: Implementirao JWT autentifikaciju s HTTP-only cookies
- Ivan Draženović: Napravio search bar za psihologe
- Niko: Radio na modelu za bazu podataka i migracijama
- Krešimir: Povezivao forme s backend API-jem

**Dogovori:**
- Službena dokumentacija na hrvatskom, kod na engleskom
- GitHub Project board za praćenje zadataka
- Sve rasprave o kodu na GitHubu (issues, PRs)
- Arhitekturne odluke uživo na sastancima

**Zadaci do sljedećeg sastanka:**
- Backend: Dovršiti osnovne CRUD operacije za User i Profile
- Frontend: Dovršiti registraciju studenta i caretakera
- Dokumentacija: Specifikacija zahtjeva sustava (Use Cases)

---

### 4. sastanak
**Datum:** 14. studenoga 2025.  
**Trajanje:** 5 sati  
**Prisustvovali:** Svi članovi tima

**Teme sastanka:**

**Ključne odluke:**
- **Deployment platforme:**
  - Frontend: Vercel (automatski deployment iz GitHub)
  - Backend: Railway (PostgreSQL opcija, ali trenutno SQLite)
  - Vercel i Railway integrirani s GitHub main granom
  
**Napredak:**
- Luka: Postavio deployment na Railway, CORS konfiguracija
- Damjan: CSS styling, responzivni dizajn, SearchPageClient
- Renato: Login/logout funkcionalnosti, session management
- Ivan Draženović: Main page s vezama na search i profile
- Krešimir: Google OAuth 2.0 integracija (prvi pokušaj)
- Niko: Admin panel prilagodbe, backend potpora za profile

**Tehnički problemi:**
- CSRF token problemi između frontenda i backenda
- CORS postavke za različite domene (localhost i production)
- Google OAuth redirect URI konfiguracija

**Rješenja:**
- Dodani CSRF_TRUSTED_ORIGINS u settings.py
- Konfiguriran CORS za Railway i Vercel domene
- Usklađeni redirect URIs u Google Cloud Console

**Zadaci za 1. reviziju (15.11.2025.):**
- Dokumentacija: Poglavlja 1-5 s dijagramima
- Frontend: Register, login, home page, search
- Backend: Autentifikacija, API za user profiles i caretakers
- Deployment: Postaviti na production
- Prezentacija: Priprema za demonstraciju

---

### 5. sastanak
**Datum:** 5. prosinca 2025.  
**Trajanje:** 2 sata  
**Prisustvovali:** Svi članovi tima

**Teme sastanka:**

**Pregled nakon 1. revizije:**
- Feedback od demonstratora: Dodati više funkcionalnosti
- Potrebno: AI chatbot, zakazivanje termina, Google Calendar integracija

**Podjela zadataka:**
- Luka: Proširiti backend modele za appointments, dodati seeding skripte
- Damjan: Search funkcionalnost s paginacijom, profil view
- Renato: Integracija OpenAI API-ja za AI chatbot
- Ivan Draženović: Caretaker profil stranica
- Krešimir: Appointment request forma
- Niko: Backend za šifrirani dnevnik (Fernet encryption)

**Tehnologije koje treba dodati:**
- OpenAI API za AI asistenta
- Google Calendar API za sinkronizaciju termina
- Celery + Redis za background tasks
- Fernet encryption za dnevnike

---

### 6. sastanak
**Datum:** 19. prosinca 2025.  
**Trajanje:** 4 sata  
**Prisustvovali:** Svi članovi tima

**Teme sastanka:**

**Veliki napredak:**
- Renato: AI chatbot radi s OpenAI API-jem, streaming responses
- Niko: Dnevnik s enkripcijom implementiran
- Luka: Appointment modeli, seeding skripta za dummy caretakers
- Damjan: Pagination u searchu, profile view
- Krešimir: AI bot u chat sučelju
- Ivan Draženović: Journal page

**Nova funkcionalnost:**
- AI agent kategorizira probleme studenta
- Generiranje sažetaka razgovora
- Enkripcija/dekripcija dnevničkih unosa
- Pretraživanje psihologa po kategorijama

**Izazovi:**
- OpenAI API ključ u environment varijablama (ne pushati u kod)
- Token refresh mehanizam za JWT
- CORS problemi između domena

---

### 7. sastanak
**Datum:** 9. siječnja 2026.  
**Trajanje:** 3 sata  
**Prisustvovali:** Svi članovi tima

**Teme sastanka:**

**Pripreme za 2. reviziju:**
- Fokus na Google Calendar integraciju
- Email notifikacije za termine
- Upload dokumenata za caretaker verifikaciju

**Napredak:**
- Niko: Google Calendar OAuth flow, kreiranje eventa
- Luka: Upload slika i PDF-ova (Cloudinary integracija), mail templates
- Renato: Google OAuth na backendu, poboljšan AI bot
- Damjan: UI za psihologa, token refreshanje
- Krešimir: Profil s upload funkcionalnostima, gumbi za brisanje/promjenu šifre
- Ivan Draženović: Header komponenta

**Rješeni problemi:**
- Cloudinary za pohranu dokumenata (CV, diploma, slike)
- Gmail SMTP za email notifikacije
- Google OAuth credentials za Calendar API

---

### 8. sastanak
**Datum:** 16. siječnja 2026.  
**Trajanje:** 2 sata  
**Prisustvovali:** Svi članovi tima

**Teme sastanka:**

**Finalne funkcionalnosti:**
- Krešimir: Kalendar za slanje/prihvaćanje zahtjeva (student i psiholog view)
- Niko: Backend za rezervaciju termina, dostupnost, Google Calendar sync
- Luka: Frontend deployment fixes, pnpm lockfile regeneracija
- Damjan: Google login/register integriran
- Ivan Draženović: Journal page poboljšanja

**Security fix:**
- React Server Components CVE rješen (Vercel bot PR)
- Dependencies update

**Deployment problemi:**
- Frontend na Vercel radi
- Backend na Railway radi
- Povezanost između njih još uvijek ima problema s CORS-om

---

### 9. sastanak
**Datum:** 20. siječnja 2026.  
**Trajanje:** 6 sati (finalni sprint)  
**Prisustvovali:** Svi članovi tima

**Teme sastanka:**

**Finalizacija prije 2. revizije:**
- **Testovi:**
  - Luka: Backend testovi (6 unit tests)
  - Damjan: Frontend testovi s Jest (4 tests)
- **Bug fixes:**
  - Renato: Backend cookies fixed, logout/login ispravljeni
  - Niko: Timezone fiksevi, Google Calendar sync u admin panelu
- **UI polish:**
  - Damjan: Studentov profil, view psihologa
  - Ivan Draženović: Prikaz nadolazećih meetinga, kalendar navbar
  - Krešimir: Dostupnost caretakera, about_me field
- **Dokumentacija:**
  - Ivan Dražetić: Sve sekcije dokumentacije dovršene

**Deployment updates:**
- Deployment URLovi ažurirani u README
- Luka: Deployment skripte, seeding skripte poboljšane
- Admin credentials za produkciju

**Preostali problemi:**
- Student edit profila djelomično radi
- Production backend-frontend connection još uvijek nestabilan

---

### 10. sastanak (Finalni)
**Datum:** 23. siječnja 2026.  
**Trajanje:** 3 sata  
**Prisustvovali:** Svi članovi tima

**Teme sastanka:**

**Završne izmjene:**
- Krešimir: Dostupnost caretakera finalizirana, about_me field dodan
- Luka: Settings fix, seeding skripte poboljšane
- Ivan Draženović: Kalendar na studentov page, CSS izmjene
- Niko: Naslov Google Calendar eventa promijenjen
- Damjan: Dnevnik brisanje zapisa

**Deployment finalizacija:**
- Backend: `programsko-inzenjerstvo-production-9d1d4up.railway.app`
- Frontend: `programsko-inzenjerstvo.vercel.app`

**Dokumentacija:**
- Ivan Dražetić: Sve sekcije finalizirane i objavljene na wiki

**Zaključak:**
- Projekt spreman za 2. reviziju
- Sve ključne funkcionalnosti implementirane
- Dokumentacija kompletna

---

## Tablica aktivnosti

**Upute za korištenje tablice aktivnosti**

Svaka aktivnost je navedena u lijevom stupcu. Članovi tima su navedeni u zaglavlju kolona. U odgovarajuću ćeliju upisujete broj sati koji ste uložili u rad na određenoj aktivnosti.

**Kontinuirano osvježavanje**

| Aktivnost | Luka Bubnjević | Damjan Crnković | Renato Dolić | Ivan Draženović | Ivan Dražetić | Krešimir Kantolić | Niko Zirdum |
|-----------|----------------|-----------------|--------------|-----------------|---------------|-------------------|-------------|
| **Upravljanje projektom** | 25 | 2 | 2 | 2 | 3 | 2 | 2 |
| **Opis projektnog zadatka** | 2 | 1 | 1 | 1 | 12 | 1 | 1 |
| **Funkcionalni zahtjevi** | 3 | 2 | 2 | 2 | 15 | 2 | 2 |
| **Opis pojedinih obrazaca** | 2 | 1 | 1 | 1 | 18 | 1 | 1 |
| **Dijagram obrazaca** | 1 | 0 | 0 | 0 | 8 | 0 | 0 |
| **Sekvencijski dijagrami** | 2 | 1 | 1 | 1 | 6 | 1 | 1 |
| **Arhitektura i dizajn sustava** | 5 | 3 | 3 | 3 | 25 | 3 | 4 |
| **Baza podataka** | 15 | 2 | 8 | 2 | 5 | 2 | 12 |
| **Dijagram razreda** | 3 | 1 | 1 | 1 | 4 | 1 | 2 |
| **Dijagram stanja** | 2 | 0 | 0 | 0 | 6 | 0 | 1 |
| **Dijagram aktivnosti** | 2 | 0 | 0 | 0 | 5 | 0 | 1 |
| **Dijagram komponenti** | 3 | 1 | 1 | 1 | 8 | 1 | 2 |
| **Korištene tehnologije i alati** | 4 | 3 | 3 | 3 | 12 | 3 | 3 |
| **Ispitivanje programskog rješenja** | 8 | 5 | 6 | 4 | 15 | 4 | 4 |
| **Dijagram razmještaja** | 2 | 1 | 1 | 1 | 6 | 1 | 1 |
| **Upute za puštanje u pogon** | 5 | 2 | 2 | 2 | 8 | 2 | 2 |
| **Zaključak i budući rad** | 2 | 1 | 1 | 1 | 6 | 1 | 1 |
| **Dokumentacija - ostalo** | 3 | 1 | 1 | 1 | 20 | 1 | 1 |
| **Izrada backend strukture** | 20 | 0 | 15 | 0 | 0 | 0 | 12 |
| **Django modeli i migracije** | 25 | 0 | 18 | 0 | 0 | 0 | 20 |
| **REST API endpoints** | 35 | 0 | 25 | 0 | 0 | 0 | 15 |
| **Autentifikacija (JWT, OAuth)** | 18 | 2 | 22 | 0 | 0 | 8 | 5 |
| **AI chatbot integracija (OpenAI)** | 12 | 5 | 28 | 3 | 0 | 5 | 2 |
| **Google Calendar integracija** | 8 | 0 | 3 | 0 | 0 | 6 | 25 |
| **Email notifikacije (Gmail SMTP)** | 10 | 0 | 5 | 0 | 0 | 2 | 8 |
| **Šifrirani dnevnik (Fernet)** | 5 | 0 | 2 | 0 | 0 | 0 | 18 |
| **Appointment sistem (backend)** | 20 | 0 | 8 | 0 | 0 | 4 | 22 |
| **Cloud storage (Cloudinary)** | 12 | 0 | 2 | 0 | 0 | 3 | 0 |
| **Backend testovi** | 15 | 0 | 12 | 0 | 0 | 0 | 8 |
| **Seeding skripte** | 8 | 0 | 2 | 0 | 0 | 0 | 4 |
| **Backend bug fixes** | 20 | 0 | 18 | 0 | 0 | 2 | 12 |
| **Deployment (Railway)** | 15 | 2 | 5 | 0 | 1 | 0 | 3 |
| **Next.js i React setup** | 5 | 15 | 0 | 12 | 0 | 10 | 0 |
| **UI komponente** | 3 | 35 | 0 | 28 | 0 | 25 | 0 |
| **Forme (registracija, login)** | 2 | 25 | 0 | 15 | 0 | 20 | 0 |
| **Search i pagination** | 0 | 30 | 0 | 22 | 0 | 8 | 0 |
| **Profile stranice** | 0 | 28 | 0 | 18 | 0 | 22 | 0 |
| **Caretaker profil stranica** | 0 | 12 | 0 | 25 | 0 | 15 | 0 |
| **Kalendar view (frontend)** | 0 | 8 | 0 | 20 | 0 | 30 | 0 |
| **AI chat sučelje** | 0 | 20 | 0 | 12 | 0 | 18 | 0 |
| **Dnevnik page** | 0 | 15 | 0 | 22 | 0 | 8 | 0 |
| **CSS i styling** | 0 | 25 | 0 | 20 | 0 | 15 | 0 |
| **Responzivni dizajn** | 0 | 18 | 0 | 15 | 0 | 12 | 0 |
| **Token refreshanje** | 0 | 15 | 8 | 0 | 0 | 2 | 0 |
| **Frontend testovi** | 8 | 10 | 0 | 8 | 0 | 6 | 0 |
| **Frontend bug fixes** | 5 | 22 | 0 | 20 | 0 | 18 | 0 |
| **Deployment (Vercel)** | 10 | 8 | 0 | 2 | 1 | 2 | 0 |
| **Git i GitHub workflow** | 15 | 5 | 5 | 5 | 8 | 5 | 5 |
| **Code review** | 12 | 3 | 3 | 3 | 2 | 3 | 3 |
| **Bug fixing i debugging** | 25 | 20 | 22 | 18 | 3 | 15 | 20 |
| **Sastanci i komunikacija** | 20 | 18 | 18 | 18 | 18 | 18 | 18 |
| **UKUPNO** | **435** | **343** | **270** | **305** | **229** | **265** | **238** |

---

## Dijagrami pregleda promjena

U nastavku su prikazani dijagrami preuzeti iz GitHub Contributors stranice projekta.

### Commits Over Time

![Commits Over Time](https://github.com/luka658/Programsko-inzenjerstvo/graphs/contributors)

### Luka Bubnjević (luka658) - Team Lead & Backend

![Luka's Contributions](https://github-readme-stats.vercel.app/api?username=luka658&show_icons=true&theme=default)

**Glavni doprinosi:**
- Postavljanje cijele backend strukture (Django apps)
- REST API endpoints za sve funkcionalnosti
- Deployment na Railway
- Integracija vanjskih servisa (Cloudinary, Email)
- Seeding skripte i testiranje
- Git workflow i project management

---

### Damjan Crnković (damjancrnkovic) - Frontend Developer

**Glavni doprinosi:**
- Search i pagination funkcionalnost
- Profile view za studente i psihologe
- Google OAuth integracija (frontend)
- UI/UX poboljšanja i responzivni dizajn
- Token refresh mehanizmi
- CSS styling i komponente

---

### Renato Dolić (renatodolic) - Backend Developer

**Glavni doprinosi:**
- JWT autentifikacija s HTTP-only cookies
- OpenAI API integracija za AI chatbot
- Session management i logout/login
- Backend za Google OAuth
- Bug fixes i optimizacije

---

### Ivan Draženović (ProgramerIvan) - Frontend Developer

**Glavni doprinosi:**
- Search bar i search page
- Caretaker profil stranice
- Kalendar view i prikaz meetinga
- Journal page
- CSS promjene i UI komponente

---

### Ivan Dražetić (id55854) - Dokumentacija

**Glavni doprinosi:**
- Kompletna dokumentacija (8 poglavlja + dodaci)
- Opis projektnog zadatka
- Specifikacija zahtjeva sustava
- Arhitektura i dizajn sustava
- README ažuriranja

---

### Krešimir Kantolić (kkantolic) - Frontend Developer

**Glavni doprinosi:**
- Google OAuth 2.0 integracija
- Kalendar za slanje/prihvaćanje zahtjeva
- Profile/caretaker upload funkcionalnosti
- Dostupnost caretakera
- AI chat sučelje

---

### Niko Kalle Zirdum (nikozirdum) - Backend Developer

**Glavni doprinosi:**
- Google Calendar API integracija
- Šifrirani dnevnik s Fernet encryption
- Appointment sistem (rezervacije, dostupnost)
- Timezone fixes i calendar sync
- Admin panel prilagodbe
- Email notifikacije

---

## Ključni izazovi i rješenja

### Zaključno

Tijekom izrade projekta, tim se suočio s nizom izazova koji su utjecali na dinamiku razvoja i organizaciju rada. Unatoč poteškoćama, kroz zajednički trud i prilagodbu strategija, projekt je uspješno doveden do završne faze.

### Opis izazova

Glavni izazovi koji su prepoznati tijekom rada na projektu uključuju:

1. **Kašnjenje u razvoju** – Nedostatak iskustva u radu s novim tehnologijama poput Reacta, Next.jsa i Djangoa rezultirao je sporijim napretkom. Paralelno izvođenje drugih akademskih obaveza također je otežalo usredotočenost isključivo na ovaj projekt. Broj funkcionalnosti koji smo si odredili na početku bio je prevelik za količinu vremena i veličinu tima.

2. **Tehnički problemi** – Tim se susreo s poteškoćama prilikom:
   - Povezivanja frontenda i backenda (CORS, CSRF tokeni)
   - Konfiguracije cloud deploymenta na Railway i Vercel
   - Integracije vanjskih servisa (OpenAI API, Google Calendar API, Gmail SMTP, Google OAuth 2.0)
   - JWT token refresh mehanizama
   - Sinkronizacije Google Calendar eventa s različitim timezone-ovima

3. **Timska organizacija** – Koordinacija rada i jasno definiranje zadataka predstavljali su izazov, pri čemu je bilo potrebno uskladiti rad svih članova kako bi se izbjegli konflikti u radu na različitim dijelovima sustava. Frontend i backend timovi su morali često koordinirati API contract-e.

4. **Dokumentacija** – Osiguravanje kvalitetne i jasne dokumentacije bilo je ključno za razumijevanje projekta, kako unutar tima, tako i za buduće sudionike projekta. Usklađivanje dokumentacije s implementacijom bila je konstantna briga.

5. **Sigurnost i privatnost** – S obzirom na osjetljivost psiholoških podataka, bilo je potrebno implementirati:
   - Enkripciju dnevničkih zapisa (Fernet symmetric encryption)
   - Sigurnu autentifikaciju (JWT u HTTP-only cookies)
   - Anonimnost studenata prema psihologu
   - Pravilno rukovanje API ključevima i credentials

6. **Deployment problemi** – Povezivanje production backenda na Railway s frontendom na Vercel predstavljalo je izazov zbog:
   - CORS konfiguracije između različitih domena
   - Environment varijabli i secrets managementa
   - Database migracije (SQLite u development, priprema za PostgreSQL)

### Rješenja i naučene lekcije

Kako bi se prevladali ovi izazovi, primijenjena su sljedeća rješenja:

1. **Jasno definiranje plana rada** – Kao voditelj tima, Luka Bubnjević je preuzeo odgovornost za postavljanje jasne vizije i smjera razvoja kako bi svaki član imao jasan uvid u konačni cilj projekta. Korištenje GitHub Project boarda pomoglo je u praćenju zadataka.

2. **Redovita komunikacija i nadzor** – Uspostavljeni su redoviti sastanci svakog petka (14:00-16:00) i praćenje napretka kroz GitHub pull requests i code review proces, što je omogućilo pravovremeno prepoznavanje problema i njihovo rješavanje.

3. **Tehnička rješenja**:
   - **Deployment**: Problemi s deploymentom riješeni su korištenjem Vercela za frontend (automatski deployment iz main grane) i Railway za backend (sa SQLite bazom, ali spremni za PostgreSQL)
   - **CORS**: Dodani `CORS_ALLOWED_ORIGINS` i `CSRF_TRUSTED_ORIGINS` u Django settings
   - **OpenAI API**: Korištenje environment varijabli za API ključeve, implementacija streaming responses
   - **Google Calendar**: OAuth 2.0 flow s refresh token mehanizmom, sinkronizacija timezone-ova
   - **Enkripcija**: Fernet symmetric encryption za dnevničke zapise
   - **Email**: Gmail SMTP s App Password za notifikacije

4. **Bolja raspodjela zadataka** – Zadaci su podijeljeni prema znanjima:
   - Backend tim (Luka, Renato, Niko): Django modeli, API endpoints, integracije
   - Frontend tim (Damjan, Ivan Draženović, Krešimir): React komponente, UI/UX
   - Dokumentacija (Ivan Dražetić): Sveobuhvatna tehnička dokumentacija

5. **Timski duh i motivacija** – Kao voditelj projekta, Luka je shvatio da je jedan od ključnih zadataka motivirati tim i stvoriti radnu atmosferu u kojoj će se svi osjećati uključeno i imati jasnu sliku o svojoj ulozi u projektu. Redoviti sastanci i transparentna komunikacija bili su ključni.

6. **Kvalitetniji kod** – Iako nije bilo dovoljno vremena za potpunu optimizaciju, nastojalo se održati:
   - Modularnost kroz Django apps strukturu
   - Čitljivost koda i konzistentno imenovanje
   - Code review prije mergea na main granu
   - Unit i integration testovi (10 testova)

7. **Određivanje zadatka** - Bolje odrediti očekivana svojstva projekta prema predviđenom vremenu i prethodnim znanjima tima. Kroz iteracije smo shvatili da je bolje fokusirati se na manje funkcionalnosti ali ih implementirati kvalitetno, nego pokušati napraviti sve odjednom.

### Zaključak

Projekt je omogućio stjecanje novih znanja i iskustava, kako tehničkih tako i organizacijskih. Tim je kroz rad usvojio važnost dobre komunikacije, jasnog definiranja ciljeva i pravovremenog rješavanja problema.

Ako bi se projekt razvijao za stvarnu industrijsku upotrebu, bilo bi potrebno:

- **Optimizirati performanse** aplikacije (caching, database indexing)
- **Poboljšati sigurnost** (rate limiting, advanced CSRF protection, security headers)
- **Migracija na PostgreSQL** u produkciji za bolju skalabilnost
- **Implementirati Celery** s Redis-om za asinkirone taskove (AI sažeci, email slanje)
- **Dodati monitoring i logging** (Sentry, CloudWatch)
- **Razraditi naprednije funkcionalnosti**:
  - Video konferencije direktno u aplikaciji (umjesto Google Meet)
  - Naprednija AI analiza (sentiment analysis, crisis detection)
  - Mobile aplikacija (React Native)
  - Admin dashboard s analitikom

Funkcionalnosti koje nisu implementirane ili su djelomično implementirane:

- **Celery background tasks** - pripremljeno ali ne aktivno u produkciji
- **PostgreSQL** - backend priprema ali se trenutno koristi SQLite
- **Rating/feedback sistem** - planiran ali nije implementiran
- **Student burza** - planiran sistem rezervacija nije implementiran
- **Napredna AI detekcija kriza** - osnovna verzija implementirana

Kao voditelj projekta, Luka smatra da smo ostvarili zadane ciljeve u skladu s fakultetskim zahtjevima te da je tim pokazao iznimnu sposobnost u prilagodbi i učenju. Iako bi daljnji razvoj projekta zahtijevao dodatne resurse i angažman, trenutačni rezultat predstavlja solidnu osnovu za buduće nadogradnje. 

Timski rad, međusobna podrška i redovita komunikacija pokazali su se ključnima za uspješan završetak projekta. Svaki član tima je dao značajan doprinos, bilo kroz kod, dokumentaciju ili organizaciju, i možemo biti ponosni na ono što smo zajedno postigli.