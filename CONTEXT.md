# CONTEXT.md — MediatekDocuments AP2

## Overview

BTS SIO SLAM AP2 project — Mediatek86 public library management system.
Two components that must stay in sync: a PHP REST API and a C# Windows Forms client.
Both folders coexist at the repository root.

```
/
├── CONTEXT.md                             ← this file
├── rest_mediatekdocuments/                ← PHP REST API (hosted on Alwaysdata)
│   ├── src/
│   │   ├── index.php                      ← entry point: auth check + dispatch
│   │   ├── Url.php                        ← URL parsing + basic auth (.env)
│   │   ├── Controle.php                   ← HTTP router → MyAccessBDD
│   │   ├── MyAccessBDD.php                ← business logic, extends AccessBDD
│   │   ├── AccessBDD.php                  ← generic PDO layer (SELECT/INSERT/UPDATE/DELETE)
│   │   ├── Connexion.php                  ← PDO singleton
│   │   └── .env                           ← DB credentials + auth (NOT versioned)
│   ├── mediatek86.sql                     ← reference schema (keep in sync)
│   └── .htaccess                          ← blocks directory listing
└── mediatekdocuments-master/              ← C# .NET 4.7.2 Windows Forms client
    └── MediaTekDocuments/
        ├── dal/Access.cs                  ← all API calls (DAL layer)
        ├── manager/ApiRest.cs             ← HTTP client (GET/POST/PUT/DELETE)
        ├── controller/FrmMediatekController.cs
        ├── model/                         ← business model classes
        ├── view/FrmMediatek.cs            ← main form
        ├── view/FrmDocumentEdit.cs        ← add/edit livre, dvd, revue
        ├── view/FrmCommandesDocument.cs   ← manage livre/DVD orders
        ├── view/FrmCommandesRevue.cs      ← manage revue subscriptions
        ├── view/FrmAuthentification.cs    ← login form (app entry point)
        ├── view/FrmAlerteAbonnements.cs   ← expiring subscriptions popup
        └── App.config                     ← API credentials + base URL
```

---

## API Contract

### Response format (ALL responses)

```json
{ "code": "200", "message": "OK", "result": [...] }
{ "code": "400", "message": "requete invalide", "result": "" }
{ "code": "401", "message": "authentification incorrecte", "result": "" }
```

The C# `TraitementRecup` method checks `retour["code"].Equals("200")` as a string — never as an integer.

### Request format

- **GET** params passed as JSON-encoded string in the URL segment: `/route/{"key":"value"}`
- **POST / PUT** body: `champs={"field":"value","field2":"value2"}` (form-encoded, key is literally `champs`)
- **DELETE** params passed as JSON in the URL segment, same as GET
- **Dates** must be formatted `yyyy-MM-dd` on both sides
- **Booleans** arrive from PHP as `"0"` / `"1"` strings — C# uses `CustomBooleanJsonConverter` to handle them

### Authentication

Basic Auth. Credentials stored in `App.config` (C# side):
```xml
<connectionStrings>
  <add name="MediaTekDocuments.Properties.Settings.apiAuthentication"
       connectionString="admin:adminpwd" />
</connectionStrings>
<appSettings>
  <add key="apiBaseUrl" value="https://mediatekdocuments.alwaysdata.net" />
</appSettings>
```
PHP side reads from `.env`: `AUTH_USER`, `AUTH_PW`, `AUTHENTIFICATION=basic`.

---

## Complete Route Map

### C# method → PHP table param → PHP handler

| C# method in Access.cs          | HTTP   | PHP `table` param  | PHP handler                        |
|----------------------------------|--------|--------------------|------------------------------------|
| `GetAllGenres()`                 | GET    | `genre`            | `selectTableSimple`                |
| `GetAllRayons()`                 | GET    | `rayon`            | `selectTableSimple`                |
| `GetAllPublics()`                | GET    | `public`           | `selectTableSimple`                |
| `GetAllEtats()`                  | GET    | `etat`             | `selectTableSimple`                |
| `GetAllLivres()`                 | GET    | `livre`            | `selectAllLivres`                  |
| `GetAllDvd()`                    | GET    | `dvd`              | `selectAllDvd`                     |
| `GetAllRevues()`                 | GET    | `revue`            | `selectAllRevues`                  |
| `GetAllSuivis()`                 | GET    | `suivi`            | ⚠️ MISSING — see FIX #1            |
| `GetAllCommandes()`              | GET    | `commande`         | falls to `selectTuplesOneTable`    |
| `GetCommandesDocument(id)`       | GET    | `commandedocument` | `selectCommandesLivreDvd`          |
| `GetAbonnementsRevue(id)`        | GET    | `abonnement`       | `selectAbonnements`                |
| `GetAbonnementsFinProche()`      | GET    | `abonnement`       | ⚠️ KEY MISMATCH — see FIX #3       |
| `GetExemplairesDocument(id)`     | GET    | `exemplaire`       | `selectExemplairesRevue`           |
| `Authentifier(login, pwd)`       | GET    | `utilisateur`      | ⚠️ NAME MISMATCH — see FIX #2      |
| `CreerLivre(livre)`              | POST   | `livre`            | `insertLivre`                      |
| `ModifierLivre(livre)`           | PUT    | `livre/{id}`       | `updateLivre`                      |
| `SupprimerLivre(id)`             | DELETE | `livre/{id}`       | `deleteLivre`                      |
| `CreerDvd(dvd)`                  | POST   | `dvd`              | `insertDvd`                        |
| `ModifierDvd(dvd)`               | PUT    | `dvd/{id}`         | `updateDvd`                        |
| `SupprimerDvd(id)`               | DELETE | `dvd/{id}`         | `deleteDvd`                        |
| `CreerRevue(revue)`              | POST   | `revue`            | `insertRevue`                      |
| `ModifierRevue(revue)`           | PUT    | `revue/{id}`       | `updateRevue`                      |
| `SupprimerRevue(id)`             | DELETE | `revue/{id}`       | `deleteRevue`                      |
| `CreerExemplaire(ex)`            | POST   | `exemplaire`       | `insertOneTupleOneTable`           |
| `ModifierExemplaireEtat(...)`    | PUT    | `exemplaire/{id}`  | `updateEtatExemplaire`             |
| `SupprimerExemplaire(...)`       | DELETE | `exemplaire/{id}`  | `deleteExemplaire`                 |
| `CreerCommandeDocument(cmd)`     | POST   | `commandedocument` | `insertCommande`                   |
| `ModifierSuiviCommandeDocument`  | PUT    | `commandedocument/{id}` | ⚠️ FIELD MISMATCH — see FIX #1 |
| `SupprimerCommandeDocument(id)`  | DELETE | `commandedocument/{id}` | `deleteCommande`               |
| `CreerAbonnement(abo)`           | POST   | `abonnement`       | `insertAbonnement`                 |
| `SupprimerAbonnement(id)`        | DELETE | `abonnement/{id}`  | `deleteAbonnement`                 |

---

## Known Incompatibilities (to be fixed)

### FIX #1 — `suivi` table missing (BLOCKING)

**Problem:** C# calls `GET table=suivi` and expects a list of `SuiviCommande { Id, Libelle, Ordre }`.
C# sends `PUT commandedocument/{id}` with body `champs={"idSuivi":"EC"}`.
C# `CommandeDocument` model has fields: `IdSuivi`, `EtapeSuivi`, `OrdreSuivi`.
PHP currently stores order status as a raw string `statut` in `commande` table. No `suivi` table exists.

**Fix — PHP side only. Do NOT touch C#.**

Step 1 — SQL migration (`mediatek86.sql`):
```sql
CREATE TABLE suivi (
  id      VARCHAR(5)  NOT NULL PRIMARY KEY,
  libelle VARCHAR(20) NOT NULL,
  ordre   INT         NOT NULL
);
INSERT INTO suivi VALUES
  ('EC', 'En cours',  1),
  ('LI', 'Livrée',    2),
  ('RE', 'Réglée',    3),
  ('RL', 'Relancée',  4);

ALTER TABLE commande
  DROP COLUMN statut,
  ADD COLUMN idSuivi VARCHAR(5) NOT NULL DEFAULT 'EC',
  ADD CONSTRAINT fk_commande_suivi FOREIGN KEY (idSuivi) REFERENCES suivi(id);
```

Step 2 — `MyAccessBDD.php` changes:
- `traitementSelect`: add `case "suivi":` → `return $this->selectTableSimple("suivi");`
- `insertCommande`: replace `'statut' => 'en cours'` with `'idSuivi' => 'EC'`
- `updateStatutCommande` → rename to `updateSuiviCommande`; expect `$champs['idSuivi']` not `$champs['statut']`; update the SQL accordingly
- `selectCommandesLivreDvd`: add JOIN on `suivi` to return `idSuivi`, `s.libelle AS etapeSuivi`, `s.ordre AS ordreSuivi`
- `genererExemplaires`: trigger when new `idSuivi === 'LI'` instead of `statut === 'livrée'`
- `deleteCommande`: block deletion when `idSuivi NOT IN ('EC','RL')`
- `insertAbonnement`: replace `'statut' => 'en cours'` with `'idSuivi' => 'EC'`

---

### FIX #2 — `utilisateur` vs `employe` naming mismatch (BLOCKING)

**Problem:** C# calls `GET table=utilisateur` with payload `{"login":"x","motDePasse":"y"}`.
PHP only routes `table=employe` with keys `login` and `mdp`.
C# `Utilisateur` model expects: `Id`, `Login`, `Nom`, `Prenom`, `IdService`, `Service`.
PHP `connecterEmploye` currently returns only `login, service`.

**Fix — PHP side only. Do NOT touch C#.**

Step 1 — SQL: ensure `employe` table has all needed columns:
```sql
CREATE TABLE IF NOT EXISTS employe (
  id        VARCHAR(5)   NOT NULL PRIMARY KEY,
  login     VARCHAR(50)  NOT NULL UNIQUE,
  mdp       VARCHAR(255) NOT NULL,
  nom       VARCHAR(50)  NOT NULL,
  prenom    VARCHAR(50)  NOT NULL,
  idService VARCHAR(5)   NOT NULL,
  service   VARCHAR(50)  NOT NULL
);
```

Step 2 — `MyAccessBDD.php` `traitementSelect`: add case before `case "employe":`:
```php
case "utilisateur":
    if (!empty($champs) && isset($champs['motDePasse'])) {
        $champs['mdp'] = $champs['motDePasse'];
        unset($champs['motDePasse']);
    }
    return $this->connecterEmploye($champs);
```

Step 3 — Update `connecterEmploye` query:
```php
$requete = "SELECT id, login, nom, prenom, idService, service
            FROM employe WHERE login=:login AND mdp=:mdp;";
```

---

### FIX #3 — `finProche` key mismatch (BLOCKING)

**Problem:** C# `GetAbonnementsFinProche()` sends `{"finProche": true}`.
PHP `selectAbonnements` checks `array_key_exists('expireBientot', $champs)`.
They never match — the alert popup at startup always shows empty.

**Fix — 1 line in `MyAccessBDD.php`:**
```php
// BEFORE:
if (!empty($champs) && array_key_exists('expireBientot', $champs)) {
// AFTER:
if (!empty($champs) && array_key_exists('finProche', $champs)) {
```

---

### FIX #4 — `TitreRevue` missing from abonnement results (MODERATE)

**Problem:** C# `Abonnement` model has a `TitreRevue` property used in `FrmAlerteAbonnements`.
PHP `selectAbonnements` does not JOIN on `document`, so `TitreRevue` is always null.

**Fix — update `selectAbonnements` query in `MyAccessBDD.php`:**
```php
$requete  = "SELECT a.id, a.idRevue, a.dateFinAbonnement, c.dateCommande, c.montant, ";
$requete .= "d.titre AS TitreRevue ";
$requete .= "FROM abonnement a ";
$requete .= "JOIN commande c ON a.id = c.id ";
$requete .= "JOIN document d ON a.idRevue = d.id ";
```

---

### FIX #5 — SQL schema out of sync (MODERATE)

`mediatek86.sql` does not reflect the current live database state.
After applying FIX #1 and FIX #2, regenerate `mediatek86.sql` from Alwaysdata
so it becomes a reliable reference. At minimum, it must contain:
- Table `suivi` (FIX #1)
- Table `employe` with all columns (FIX #2)
- Column `idSuivi` replacing `statut` in `commande` (FIX #1)

---

## C# Architecture Rules (never break these)

Strict layered architecture — each layer has one responsibility:

```
view/         → Windows Forms only. Zero DB or API calls.
controller/   → Bridges view ↔ dal. No SQL, no HTTP.
dal/          → Access.cs only. All API calls live here. No UI code.
manager/      → ApiRest.cs only. Raw HTTP. No business logic.
model/        → Plain C# POCOs. Only constructors and ToString().
```

Code style (SonarLint / Visual Studio compliant):
- Constants: `private const string GET = "GET"` — UPPER_SNAKE_CASE
- No hardcoded strings in logic — always use constants
- No credentials anywhere in source — use `App.config`
- All public members must have `<summary>` XML doc comments
- Event handlers start with lowercase: `btnConnexion_Click` — the ONLY PascalCase exception
- PDO prepared statements only in PHP; parameterized queries only in C#

---

## PHP Architecture Rules (never break these)

```
src/index.php       → entry point only: Url + Controle + auth check + demande()
src/Url.php         → URL/env parsing. No BDD. No business logic.
src/Controle.php    → routing only. Outputs JSON. No SQL.
src/MyAccessBDD.php → ALL business logic. Extends AccessBDD.
src/AccessBDD.php   → generic CRUD helpers only. No business logic.
src/Connexion.php   → PDO singleton. Nothing else.
```

Code style:
- All SQL: PDO prepared statements with `:param` syntax only
- Multi-table operations: always wrapped in `beginTransaction` / `commit` / `rollback`
- Every method: PHPDoc block with `@param` and `@return`
- Names: camelCase for variables and methods, UPPER_SNAKE_CASE for constants
- Output: `echo` only inside `Controle::reponse()` — nowhere else

---

## Database Schema

```
document (id, titre, image, idRayon→rayon, idPublic→public, idGenre→genre)
  ├── livres_dvd (id→document)
  │   ├── livre  (id→livres_dvd, isbn, auteur, collection)
  │   └── dvd    (id→livres_dvd, duree, realisateur, synopsis)
  └── revue (id→document, periodicite, delaiMiseADispo)

etat (id, libelle)
exemplaire (id→document, numero, dateAchat, photo, idEtat→etat)

suivi (id, libelle, ordre)                   ← added by FIX #1
commande (id, dateCommande, montant, idSuivi→suivi)
  ├── commandedocument (id→commande, nbExemplaire, idLivreDvd→livres_dvd)
  └── abonnement (id→commande, dateFinAbonnement, idRevue→revue)

employe (id, login, mdp, nom, prenom, idService, service)  ← added by FIX #2

genre  (id, libelle)
public (id, libelle)
rayon  (id, libelle)
```

---

## Mission Status (AP2 spec reference)

| Mission | Description | Status |
|---------|-------------|--------|
| M1 | Add/edit/delete livre, dvd, revue | ✅ Done |
| M2T1 | Order lifecycle for livres/DVD + auto-generate exemplaires on delivery | ✅ Done (needs FIX #1) |
| M2T2 | Revue subscriptions + expiry alert popup on startup | ✅ Done (needs FIX #3 + #4) |
| M3 | Exemplaire state management + deletion | ✅ Done |
| M4 | Login form + service-based access control (administratif / prêts / culture) | ✅ Done (needs FIX #2) |
| M5T1 | Credentials in App.config, .htaccess blocks directory listing | ✅ Done |
| M5T2 | SonarLint compliance, no hardcoded strings | ✅ Done |
| M5T3 | Console + file logging in Access.cs | ✅ Done |
| M6T1 | C# unit tests on Model classes, Postman collection for API | ✅ Done |
| M6T2 | XML doc (C#), phpDocumentor (PHP) | ✅ Done |
| M6T3 | 10-min video walkthrough | ⏳ External deliverable |
| M7T1 | Alwaysdata deployment + .exe installer (.vdproj) | ✅ Done |
| M7T2 | Automated daily DB backup script | ✅ Done |

---

## Environment

- **PHP API**: PHP 8.x, PDO/MySQL, Composer, vlucas/phpdotenv, PHPUnit
- **C# client**: .NET Framework 4.7.2, Windows Forms, Newtonsoft.Json 13.x
- **Database**: MySQL 8 on Alwaysdata (`https://mediatekdocuments.alwaysdata.net`)
- **Version control**: GitHub
