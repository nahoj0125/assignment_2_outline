# Assignemnt 2

## Vad är Outline?

Outline är en open-source wiki-applikation för team. Applikationen möjliggör realtidsredigering av dokument med markdown-stöd, hierarkisk organisation och snabb sökning i teamets dokumentation.

## Krav & specifikation

Outline har inget formellt specifikationsdokument. Istället kommer kraven från:

* Konfigurationsfiler (.env.sample)
* Dokumentation (docs.getoutline.com)
* GitHub Issues och diskussioner

### Key Requirements

* Autentisering
  * Måste använda  OAuth 2.0 (Google, Slack, Microsoft)
  * Ingen inbyggd användarnamn/lösenord-autentisering
* Kärnfunktioner
  * Dokument CRUD med markdown-editor
  * Collections och hierarkisk organisering
  * Realtidssamarbete
  * Fulltextsökning
  * Rollbaserade behörigheter
* Systemkrav
  * Node.js v20+, PostgreSQL 14+, Redis 6+
  * HTTPS för produktionsmiljö
  * Moderna webbläsare

### Säkerhetskrav
- HTTPS/TLS-stöd för produktionsmiljö
- Sanering av användarinput för att förhindra XSS-attacker

### Stakeholders
Slutanvändare (teams), admins, open-source contributors, Outline

## Tidigare, nuvarande & framtida utveckling

### Tidslinje
**2017:** Släpptes som öppen källkod på GitHub

**2018-2019:** Realtidssamarbete och Slack-integration lades till

**2020:** Företaget grundades officiellt

**2021-2023:** Migrering till TypeScript, säkerhetsförbättringar

**2025:** Version 1.0.0 släpptes

**2026:** Aktiv utveckling pågår

### Nuvarande status
* Aktivt projekt (2026)
* Uppdateras regelbundet med frekventa commits

### Framtida Roadmap
Outline har ingen formell offentlig roadmap. Framtida utveckling drivs av:
- Funktionsförfrågningar från communityn via GitHub Issues
- Aktiva diskussioner i GitHub Discussions
- Underhållarnas prioriteringar

**Community prioriteringar (GitHub Issues):**
- Förbättrad mobilupplevelse
- Offline-funktionalitet
- Utökade anpassningsmöjligheter

[Github issues enhancement](https://github.com/outline/outline/issues?q=state%3Aopen%20label%3Aenhancement)

## Current test strategy

> We aim to have sufficient test coverage for critical parts of the application and aren't aiming for 100% unit test coverage. All API endpoints and anything authentication related should be thoroughly tested.

[Outline README](https://github.com/outline/outline#tests)

Detta återspeglar en riskbaserad teststrategi som prioritera:
1. Autentisering & auktorisering (högst risk)
2. API-endpoints (publika gränssnittskontrakt)
3. Business logic (kärnfunktionalitet)
4. Kritiska användarflöden (skapande, redigering och delning av dokument)

Tools: Jest, Supertest, PostgreSQL test DB

## Dokumenterade tester som utförts

### Automatiserade enhetstester

De automatiserade testerna har utförts med fokus på User-modellen.

**Testramverk:** Jest

**Databas:** PostgreSQL (outline-test) i Docker

**Cache:** Redis i Docker

**Node.js version:** 22.8.0

**Testfil:** server/models/User.test.ts

Samtliga 21 tester passerade

1. User Creation (createWithCtx)
  * Verifiering att events skapas korrekt med både actorId och userId
2. Validering (create)
  * Kontroll att URL:er inte tillåts i användarnamn
3. User Deletion (destroy)
  * Personally Identifiable Information rensas korrekt
  * Sista användaren kan inte radera sitt konto
  * Sista admin kan inte radera sitt konto
  * Flera admins kan radera sina konton
  * Sista icke-admin kan radera sitt konto
4. JWT Token Generation (getJwtToken)
  * JWT-secret sätts korrekt
5. Team Availability (availableTeams)
  * Returnerar teams där andra användare med samma email existerar
6. Collection Access (collectionIds)
  * Returnerar collections med read_write-behörighet
  * Returnerar collections med read-behörighet
  * Returnerar inte privata collections
  * Returnerar inte privata collections med membership
7. Permission Management (updateMembershipPermissions)
  * Admin → Viewer (behörigheter nedgraderas korrekt)
  * Admin → Guest (behörigheter nedgraderas korrekt)
  * Member → Viewer (behörigheter nedgraderas korrekt)
  * Member → Guest (behörigheter nedgraderas korrekt)
  * Viewer → Guest (behörigheter nedgraderas korrekt)
  * Guest → Viewer (behörigheter uppgraderas, inga nedgraderingar)
  * Viewer → Member (behörigheter uppgraderas, inga nedgraderingar)
  * Admin → Member (nedgradering av roll men behörigheter behålls)

**Coverage:**

| Tested file | Statements | Branches | Functions | Lines |
|---|---|---|---|---|
| User.ts | 46.42% | 28.39% | 42.3% | 46.71% |

Den viktigaste funtionaliteten så som user-creation, deletion, JWT och permissions, har testtäckning. Runt 46-47% kodtäckning är ganska lågt, men är i linje med Outlines teststrategi. Över 70% av alla branches är otestade där edge-cases och felhantering ingår. Där finns det förbättringspotential.

### Explorativ testing

**Metod:** Charter-baserad explorativ testning  
**Charter:** "Utforska hur användare bjuds in och vilka valideringar som finns för användardata"  
**Tid:** 60 minuter  
**Testmiljö:** Outline Web UI (localhost:3000), Firefox Browser

**Tillvägagångssätt:**
User invitation-funktionen testades genom att:
1. Testa olika email-format (valid och invalid)
2. Testa namn med specialtecken, Unicode och extrema värden
3. Försöka med säkerhetsrelaterad input (XSS, URL:er)
4. Verifiera felmeddelanden och användarfeedback
5. Jämföra beteende med motsvarande unit tests

Fokus låg på edge cases då Outlines testfokus inte är inriktat explicit för det.

| Test Område | Resultat | Notering |
|---|---|---|
| Valid emails | ✅ | test@example.com, test.user@example.com, test+plus@example.com accepteras korrekt |
| Invalid emails | ✅ | test@, @example.com, test, test@.com, "test @example.com" nekas med felmeddelande "Please enter an email address" |
| Tomma fält | ✅ | Både email och namn valideras som required fields |
| Specialtecken | ✅ | "Jöhan Pärsson" accepteras och visas korrekt |
| Unicode (Kanji) | ✅ | "宮宮宮" accepteras och hanteras korrekt |
| Siffror i namn | ✅ | "123456" accepteras |
| XSS-försök | ✅ | <script>alert('xss')</script> accepteras men escapeas säkert (ingen XSS-sårbarhet) |
| URL i namn | ✅ | "https://coursepress.lnu.se/..." NEKAS med felmeddelande "Must not contain a URL (name)" |
| Namnlängd | ✅ | Validering förhindrar namn över 255 tecken med meddelande "User name must be between 1 and 255 characters" |
| Duplicerade emails | ✅ | Förhindras med meddelande "Those email addresses are already invited" |

Se [screenshots av explorativ testning](./test_session/) för bildexempel.

Viktiga fynd:

1. Validering: Frontend och backend validering är konsekvent URL i namn nekas och fungerar både i enhetstester och i UI.
2. Emailvalideringen fångar upp invalida emailformat med tydliga felmeddelanden.
3. Scrtiptaggar escapeas korrekt
4. Svenska bokstäver, kanji och andra unicode-tecken hanteras korrekt.
5. Duplicerade inbjudningar förhindras så att samma email inte bjuds in flera gånger.
6. Case-insensitivity för email fungerar (Test@example.com behandlas som test@example.com) men detta beteende kommuniceras inte tydligt i användargränssnittet

Inga kritiska buggar hittades.

### Andra tester

**Testtyper som finns i Outline-projektet:**

**Integration tests:**
Outline använder Supertest för API integration testing. Dessa tester, som finns i projektet men som jag inte körde i denna assignment, verifierar att databas, API och authentication fungerar tillsammans.

**E2E tests:**
Projektet har begränsad E2E-testning. Detta är ett identifierat förbättringsområde enligt GitHub issues.

Jag fokuserade på unit tests (User.test.ts) och explorativ testning av user invitation. Integration tests, E2E tests och andra testtyper testades ej.

## Länkar
[Repository](https://github.com/outline/outline)

[Documentation](https://docs.getoutline.com)