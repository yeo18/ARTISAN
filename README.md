# ArtisanCI — API Backend

API REST du projet **ArtisanCI**, une plateforme qui met en relation des **artisans** et des
**clients** : création de compte, authentification, recherche d'artisans par métier, demandes
d'intervention, suivi du statut et photos des travaux.

Back-end du front React **ArtisanCI** : [khaledopen/artisans-ci-frontend](https://github.com/khaledopen/artisans-ci-frontend).

---

## Stack

| Couche | Technologie |
|---|---|
| Langage | Java 17 |
| Framework | Spring Boot 3.4.3 (Web, Data JPA, Validation, Security) |
| Base de données | PostgreSQL |
| Authentification | JWT (JJWT 0.11.5) + BCrypt |
| Photos | stockées en base (colonnes `bytea`) |
| Documentation | SpringDoc OpenAPI (Swagger UI) |
| Build | Maven (`mvnw`) |
| Boilerplate | Lombok |

---

## Fonctionnalités

- **Authentification** : inscription artisan, inscription client, connexion, profil courant.
- **Artisans** : liste paginée, fiche par e-mail, mise à jour du profil (rôle `ARTISAN`).
- **Clients** : gestion des comptes clients.
- **Demandes** : création, consultation, date de rendez-vous, description, statut, heure.
- **Photos** : upload et récupération des photos de travaux (stockées en base).
- **Sécurité** : routes publiques limitées (`/auth/**`, `/demandes/**`, Swagger), tout le reste
  exige un jeton JWT.

---

## Démarrage

### Prérequis

- JDK 17
- PostgreSQL (base `artisan`)

### Configuration

Le fichier `src/main/resources/application.properties` n'est **pas versionné**. Créez-le :

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/artisan
spring.datasource.username=postgres
spring.datasource.password=VOTRE_MOT_DE_PASSE

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=false

# Durée de validité du jeton JWT (ms) — 24 h par défaut
jwt.expiration=86400000
```

### Lancer l'API

```bash
# Windows
mvnw.cmd spring-boot:run

# Linux / macOS
./mvnw spring-boot:run
```

L'API écoute sur `http://localhost:8080`.

### Documentation interactive

- Swagger UI : `http://localhost:8080/swagger-ui.html`
- OpenAPI JSON : `http://localhost:8080/v3/api-docs`

---

## Endpoints principaux

| Méthode | Route | Description | Accès |
|---|---|---|---|
| `POST` | `/auth/register/artisan` | Inscription d'un artisan | Public |
| `POST` | `/auth/register/client` | Inscription d'un client | Public |
| `POST` | `/auth/login` | Connexion, renvoie un JWT | Public |
| `GET` | `/auth/me` | Utilisateur courant | JWT |
| `GET` | `/artisans?page=0&size=10` | Liste paginée des artisans | JWT |
| `GET` | `/artisans/{email}` | Fiche d'un artisan | JWT |
| `PUT` | `/artisans/profile` | Mise à jour du profil | JWT (rôle artisan) |
| `POST` | `/demandes` | Créer une demande | Public |
| `GET` | `/demandes/{id}` | Détail d'une demande | Public |
| `GET` | `/demandes/{id}/statut` | Statut de la demande | Public |
| `POST` | `/demandes/{id}/photo` | Upload d'une photo | Public |
| `GET` | `/demandes/{id}/photo` | Télécharger la photo | Public |

---

## Structure

```
src/main/java/com/artisan/artisan/
├── Controller/     endpoints REST
├── Service/        logique métier
├── Repository/     accès JPA
├── Entity/         modèle de données (Artisan, Client, Demande, Metier, …)
├── Dto/            objets de transfert et validation
├── Security/       filtre JWT, UserDetailsService
└── config/         SecurityConfig, OpenApiConfig
```

---

## Démonstration

- Front : [artisans-ci-frontend](https://github.com/khaledopen/artisans-ci-frontend)
- API déployée : https://artisan-8f7x.onrender.com *(l'instance gratuite Render se met en veille,
  comptez ~50 s au premier appel)*

---

## Licence

Projet d'équipe : back-end Spring Boot (ce dépôt) et front-end React
([artisans-ci-frontend](https://github.com/khaledopen/artisans-ci-frontend)).
