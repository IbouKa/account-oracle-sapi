# Construire une API REST CRUD avec MuleSoft et Oracle Database — Plongée dans une System API

> *Comment implémenter une SAPI Account complète en suivant les patterns d'API-led connectivity, avec une gestion des erreurs robuste, l'externalisation des propriétés, et des transformations DataWeave.*

---

## Introduction

Dans l'intégration d'entreprise moderne, **l'API-led connectivity** est le pattern architectural qui sépare les responsabilités en trois couches : Experience, Process et System. Cet article se concentre sur la couche **System API (SAPI)** — la couche la plus proche de la source de données, responsable de l'exposition des opérations CRUD brutes sur une base de données Oracle, de manière propre et RESTful.

Nous allons parcourir le projet `account-oracle-sapi` : une application Mule 4 qui expose quatre endpoints pour gérer des enregistrements `ACCOUNT` dans une base Oracle XE.

---

## Ce que nous allons construire

Une API REST versionnée, tournant sur le port `8091` avec le chemin de base `/api/v1` :

| Méthode  | Endpoint              | Description                                 |
|----------|-----------------------|---------------------------------------------|
| `POST`   | `/accounts`           | Insérer un nouveau compte                   |
| `PUT`    | `/accounts/{id}`      | Mettre à jour un compte existant par son ID |
| `GET`    | `/accounts/{id}`      | Lire un compte par son ID                   |
| `DELETE` | `/accounts/{id}`      | Supprimer un compte par son ID              |

---

## Prérequis

- **Anypoint Studio** 7.x ou **Anypoint Code Builder**
- **Mule Runtime** 4.11+
- **Oracle Database XE** (voir section installation ci-dessous)
- **Oracle SQL Developer** (pour administrer la base de données)
- **Java 11+** avec `JAVA_HOME` configuré
- **Maven 3.6+**

---

## Installation d'Oracle Database XE

Oracle Database Express Edition (XE) est la version gratuite d'Oracle Database, idéale pour le développement et l'apprentissage.

### 1. Télécharger Oracle Database XE

Rendez-vous sur la page officielle de téléchargement :

> 🔗 **[https://www.oracle.com/database/technologies/xe-downloads.html](https://www.oracle.com/database/technologies/xe-downloads.html)**

Choisissez la version correspondant à votre système d'exploitation :
- **Windows** : `OracleXE213_Win64.zip`
- **Linux** : RPM ou DEB selon votre distribution

### 2. Installer Oracle XE sous Windows

1. Décompressez l'archive téléchargée
2. Lancez `setup.exe` en tant qu'administrateur
3. Suivez l'assistant d'installation :
   - Acceptez le contrat de licence
   - Choisissez le répertoire d'installation (ex. `C:\app\oracle\product\21c\dbhomeXE`)
   - Définissez un **mot de passe** pour les comptes `SYS`, `SYSTEM` et `PDBADMIN`
   - Notez ce mot de passe — il sera utilisé dans `config.yaml`
4. L'installation crée automatiquement le service Windows `OracleServiceXE`

### 3. Vérifier l'installation

Ouvrez une invite de commande et exécutez :

```bash
sqlplus system/votre_mot_de_passe@localhost:1521/xe
```

Vous devriez voir l'invite SQL :
```
SQL>
```

### 4. Paramètres de connexion par défaut

| Paramètre  | Valeur par défaut |
|------------|-------------------|
| Hôte       | `localhost`       |
| Port       | `1521`            |
| Instance   | `xe`              |
| Utilisateur | `system`         |
| Mot de passe | *(défini à l'installation)* |

---

## Installation d'Oracle SQL Developer

Oracle SQL Developer est l'outil graphique officiel pour administrer et interroger une base Oracle. Il est gratuit.

### 1. Télécharger SQL Developer

Rendez-vous sur la page officielle :

> 🔗 **[https://www.oracle.com/database/sqldeveloper/technologies/download/](https://www.oracle.com/database/sqldeveloper/technologies/download/)**

Choisissez la version **avec JDK inclus** pour éviter les problèmes de compatibilité Java :
- `sqldeveloper-<version>-x64.zip` (Windows avec JDK 17 inclus)

### 2. Installer SQL Developer

SQL Developer ne nécessite pas d'installation : il suffit de décompresser l'archive et de lancer `sqldeveloper.exe`.

### 3. Se connecter à Oracle XE

1. Dans SQL Developer, cliquez sur **+** dans le panneau « Connexions »
2. Renseignez les informations :
   - **Nom de connexion** : `oracle-xe-local`
   - **Utilisateur** : `system`
   - **Mot de passe** : *(celui défini à l'installation)*
   - **Type de connexion** : Basic
   - **Nom d'hôte** : `localhost`
   - **Port** : `1521`
   - **SID** : `xe`
3. Cliquez sur **Tester** puis **Connexion**

### 4. Créer la table ACCOUNT

Une fois connecté, ouvrez une nouvelle feuille SQL et exécutez :

```sql
CREATE TABLE ACCOUNT (
    ACCOUNT_ID          NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    NAME                VARCHAR2(255),
    PHONE               VARCHAR2(50),
    WEBSITE             VARCHAR2(255),
    INDUSTRY            VARCHAR2(100),
    NUMBER_OF_EMPLOYEES NUMBER,
    BILLING_STREET      VARCHAR2(255),
    BILLING_CITY        VARCHAR2(100),
    BILLING_STATE       VARCHAR2(100),
    BILLING_POSTAL_CODE VARCHAR2(20),
    BILLING_COUNTRY     VARCHAR2(100)
);
```

Vérifiez la création :
```sql
SELECT table_name FROM user_tables WHERE table_name = 'ACCOUNT';
```

---

## Structure du projet

```
account-oracle-sapi/
├── src/
│   ├── main/
│   │   ├── mule/
│   │   │   └── account-oracle-sapi.xml      # Tous les flows
│   │   └── resources/
│   │       └── config.yaml                  # Configuration externalisée
│   └── test/
│       └── munit/                           # Tests unitaires
└── pom.xml
```

---

## Configuration et externalisation

Un principe fondamental du développement MuleSoft : **ne jamais coder en dur les identifiants ou les valeurs spécifiques à un environnement**.

`src/main/resources/config.yaml` :

```yaml
db:
  host: "localhost"
  instance: "xe"
  user: "system"
  password: "passer"
  port: "1521"
```

Dans le XML du flow, la config DB référence ces placeholders :

```xml
<configuration-properties file="config.yaml" />

<db:config name="Config">
  <db:oracle-connection
    host="${db.host}"
    instance="${db.instance}"
    user="${db.user}"
    password="${db.password}" />
</db:config>
```

Cela permet de changer de configuration par environnement (dev, staging, production) sans toucher au code.

---

## Implémentation des flows

### 1. Insérer un compte — `POST /accounts`

Le flow le plus simple : recevoir un corps JSON, le mapper en paramètres SQL, et insérer.

```xml
<flow name="insert-account">
  <http:listener allowedMethods="POST" path="/accounts" config-ref="Listener-config">
    <http:response statusCode="#[vars.httpStatus default 201]" />
  </http:listener>

  <db:insert config-ref="Config">
    <db:sql>INSERT INTO ACCOUNT (NAME, PHONE, ...) VALUES (:name, :phone, ...)</db:sql>
    <db:input-parameters><![CDATA[#[{
      name: payload.Account.Name,
      phone: payload.Account.Phone,
      ...
    }]]]></db:input-parameters>
  </db:insert>

  <ee:transform>
    <ee:set-payload>{ "status": 201, "message": "Compte créé avec succès" }</ee:set-payload>
  </ee:transform>
</flow>
```

**Point clé :** La déclaration `<http:response statusCode="#[vars.httpStatus default 201]" />` sur le listener permet aux gestionnaires d'erreurs de contrôler le code HTTP de la réponse en définissant `vars.httpStatus`.

---

### 2. Mettre à jour un compte — `PUT /accounts/{id}`

Utilise `attributes.uriParams.id` pour lier le paramètre de chemin à la clause SQL `WHERE` :

```xml
<db:update config-ref="Config">
  <db:sql>UPDATE ACCOUNT SET NAME = :name, ... WHERE ACCOUNT_ID = :id</db:sql>
  <db:input-parameters><![CDATA[#[{
    id: attributes.uriParams.id,
    name: payload.Account.Name,
    ...
  }]]]></db:input-parameters>
</db:update>
```

---

### 3. Lire un compte — `GET /accounts/{id}` *(ajouté)*

Ce flow introduit un **routeur Choice** pour différencier un compte trouvé d'un compte manquant — un pattern que vous utiliserez constamment dans les System APIs.

```xml
<db:select config-ref="Config">
  <db:sql>SELECT ACCOUNT_ID, NAME, ... FROM ACCOUNT WHERE ACCOUNT_ID = :id</db:sql>
  <db:input-parameters>#[{ id: attributes.uriParams.id }]</db:input-parameters>
</db:select>

<choice>
  <when expression="#[!isEmpty(payload)]">
    <ee:transform>
      <ee:set-payload><![CDATA[%dw 2.0
output application/json
---
{
  accountId: payload[0].ACCOUNT_ID,
  name: payload[0].NAME,
  phone: payload[0].PHONE,
  billingAddress: {
    street: payload[0].BILLING_STREET,
    city: payload[0].BILLING_CITY,
    country: payload[0].BILLING_COUNTRY
  }
}]]></ee:set-payload>
    </ee:transform>
  </when>
  <otherwise>
    <raise-error type="APP:NOT_FOUND" description="Aucun compte trouvé avec l'ID fourni" />
  </otherwise>
</choice>
```

La transformation DataWeave mappe les noms de colonnes Oracle en majuscules vers des champs JSON en camelCase, produisant une réponse API propre, découplée du schéma de la base de données.

---

### 4. Supprimer un compte — `DELETE /accounts/{id}` *(ajouté)*

L'opération `<db:delete>` retourne le nombre de lignes affectées — nous le vérifions pour distinguer une suppression réussie d'un compte introuvable :

```xml
<db:delete config-ref="Config">
  <db:sql>DELETE FROM ACCOUNT WHERE ACCOUNT_ID = :id</db:sql>
  <db:input-parameters>#[{ id: attributes.uriParams.id }]</db:input-parameters>
</db:delete>

<choice>
  <when expression="#[payload > 0]">
    <!-- 200 OK — compte supprimé -->
  </when>
  <otherwise>
    <raise-error type="APP:NOT_FOUND" />
  </otherwise>
</choice>
```

---

## Stratégie de gestion des erreurs

Chaque flow possède un `<error-handler>` — c'est non négociable dans les applications MuleSoft de production.

```xml
<error-handler>
  <!-- Spécifique : 404 pour les enregistrements manquants -->
  <on-error-continue type="APP:NOT_FOUND">
    <ee:transform> <!-- retourne { "status": 404, "message": "..." } --> </ee:transform>
    <ee:set-variable variableName="httpStatus">404</ee:set-variable>
  </on-error-continue>

  <!-- Générique : 500 pour tout le reste -->
  <on-error-continue type="ANY">
    <logger level="ERROR"
      message="#['Erreur : ' ++ (error.description default 'erreur inconnue')]" />
    <ee:transform> <!-- retourne { "status": 500, "message": "..." } --> </ee:transform>
    <ee:set-variable variableName="httpStatus">500</ee:set-variable>
  </on-error-continue>
</error-handler>
```

### Pourquoi `on-error-continue` plutôt que `on-error-propagate` ?

- `on-error-continue` traite l'erreur et **renvoie la réponse d'erreur à l'appelant**. Parfait pour les APIs REST où l'on veut toujours retourner un JSON structuré.
- `on-error-propagate` relance l'erreur vers l'amont. À utiliser dans les sous-flows ou quand un flow parent doit la capturer.

### Types d'erreurs personnalisés avec le namespace `APP:`

`<raise-error type="APP:NOT_FOUND">` crée une erreur applicative personnalisée. Le namespace `APP:` est réservé aux erreurs définies par l'utilisateur dans Mule 4, les distinguant des erreurs de connecteurs (`DB:*`, `HTTP:*`) et des erreurs runtime (`MULE:*`).

---

## Routage HTTP avec `allowedMethods`

Un détail subtil mais critique : lorsque plusieurs flows partagent le même chemin (ex. `/accounts/{id}`), chacun doit déclarer explicitement ses `allowedMethods` :

```xml
<!-- Ces trois listeners partagent /accounts/{id} — différenciés par la méthode HTTP -->
<http:listener allowedMethods="PUT"    path="/accounts/{id}" ... />  <!-- update-account -->
<http:listener allowedMethods="GET"    path="/accounts/{id}" ... />  <!-- read-account   -->
<http:listener allowedMethods="DELETE" path="/accounts/{id}" ... />  <!-- delete-account -->
```

Sans `allowedMethods`, un listener capture **toutes** les méthodes HTTP — provoquant des conflits de routage et des comportements inattendus.

---

## Dépendances Maven

```xml
<dependencies>
  <dependency>
    <groupId>org.mule.connectors</groupId>
    <artifactId>mule-http-connector</artifactId>
    <version>1.11.3</version>
    <classifier>mule-plugin</classifier>
  </dependency>
  <dependency>
    <groupId>org.mule.connectors</groupId>
    <artifactId>mule-db-connector</artifactId>
    <version>1.15.1</version>
    <classifier>mule-plugin</classifier>
  </dependency>
  <!-- Driver JDBC Oracle — déclaré en sharedLibrary dans mule-maven-plugin -->
  <dependency>
    <groupId>com.oracle.database.jdbc</groupId>
    <artifactId>ojdbc6</artifactId>
    <version>11.2.0.4</version>
  </dependency>
</dependencies>
```

Le driver JDBC Oracle doit également être déclaré en `<sharedLibrary>` dans la configuration du `mule-maven-plugin` pour que Mule le charge correctement au runtime.

---

## Lancer l'application

### Exécution locale (Anypoint Studio / Code Builder)

1. Clic droit sur le projet → **Run as Mule Application**
2. Assurez-vous qu'Oracle XE tourne sur `localhost:1521`
3. L'API démarre sur `http://localhost:8091/api/v1`

### Tester avec curl

```bash
# Créer un compte
curl -X POST http://localhost:8091/api/v1/accounts \
  -H "Content-Type: application/json" \
  -d '{
    "Account": {
      "Name": "Acme Corp",
      "Phone": "555-1234",
      "Industry": "Technology",
      "Website": "https://acme.com",
      "NumberOfEmployees": 500,
      "BillingAddress": {
        "Street": "123 Rue Principale",
        "City": "Paris",
        "State": "Île-de-France",
        "PostalCode": "75001",
        "Country": "France"
      }
    }
  }'

# Lire un compte (ID = 1)
curl http://localhost:8091/api/v1/accounts/1

# Mettre à jour un compte
curl -X PUT http://localhost:8091/api/v1/accounts/1 \
  -H "Content-Type: application/json" \
  -d '{
    "Account": {
      "Name": "Acme Corp Mise à jour",
      "Phone": "555-5678",
      "Industry": "Finance",
      "Website": "https://acme-updated.com",
      "NumberOfEmployees": 750,
      "BillingAddress": {
        "Street": "456 Avenue de la Paix",
        "City": "Lyon",
        "State": "Auvergne-Rhône-Alpes",
        "PostalCode": "69001",
        "Country": "France"
      }
    }
  }'

# Supprimer un compte
curl -X DELETE http://localhost:8091/api/v1/accounts/1
```

### Réponses attendues

```json
// POST → 201 Created
{ "status": 201, "message": "Compte créé avec succès" }

// GET → 200 OK
{
  "accountId": 1,
  "name": "Acme Corp",
  "phone": "555-1234",
  "website": "https://acme.com",
  "industry": "Technology",
  "numberOfEmployees": 500,
  "billingAddress": {
    "street": "123 Rue Principale",
    "city": "Paris",
    "state": "Île-de-France",
    "postalCode": "75001",
    "country": "France"
  }
}

// GET compte inexistant → 404 Not Found
{ "status": 404, "message": "Account not found with the provided ID" }

// DELETE → 200 OK
{ "status": 200, "message": "Account deleted successfully" }
```

---

## Points clés à retenir

1. **Le versionnage de l'API** dans le chemin de base (`/api/v1`) est obligatoire — il offre aux consommateurs une voie de migration lors de changements incompatibles.
2. **Externalisez tout** — les identifiants, noms d'hôtes et ports appartiennent à `config.yaml`, pas au XML du flow.
3. **Chaque flow doit avoir un gestionnaire d'erreurs** — les échecs silencieux sont l'ennemi de l'observabilité.
4. **`db:select` retourne une Liste** — vérifiez toujours `isEmpty(payload)` avant d'accéder à `payload[0]`.
5. **`db:delete` retourne le nombre de lignes affectées** — utilisez-le pour détecter les 404 sans une requête SELECT supplémentaire.
6. **Null-safety DataWeave** — utilisez toujours `default` lors de la concaténation de valeurs pouvant être nulles (`error.description`, `attributes.uriParams.*`).
7. **Les erreurs `APP:` personnalisées** sont la manière propre de signaler les échecs applicatifs (non trouvé, erreurs de validation) en les gardant distincts des erreurs de connecteurs.

---

## Et ensuite ?

- Ajouter des **tests MUnit** pour chaque flow couvrant les scénarios de succès et de 404
- Intégrer avec une **Process API** qui orchestre plusieurs SAPIs
- Appliquer des **politiques API** (limitation de débit, application du Client ID) via Anypoint API Manager
- Utiliser les **Secure Properties** pour chiffrer `db.password` dans `config.yaml`

---

*Construit avec MuleSoft 4 · Oracle DB · DataWeave 2.0 · API-led Connectivity*

> Pour la documentation officielle MuleSoft, consultez [https://docs.mulesoft.com/general/](https://docs.mulesoft.com/general/)
