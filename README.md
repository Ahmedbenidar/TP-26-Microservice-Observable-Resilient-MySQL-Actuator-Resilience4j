# TP 26 — Microservice observable & résilient

**MySQL + Actuator + Profiles + Wait Strategy + Resilience4j + Multi-instances**

Ce TP déploie deux microservices Spring Boot dans Docker Compose : `pricing-service` (le service de tarification) et `book-service` (la gestion de livres), ce dernier tournant en **3 instances** partageant une même base MySQL. L'objectif est de rendre le système **observable** (Actuator, healthchecks) et **résilient** (retry, circuit breaker, fallback) face à la panne du service de tarification.

---

## 1. Architecture

| Composant | Port hôte | Port interne | Rôle |
|---|---|---|---|
| `pricing-service` | 8082 | 8082 | Renvoie un prix, simule des pannes |
| `book-service-1` | 8081 | 8081 | Gestion des livres (instance 1) |
| `book-service-2` | 8083 | 8081 | Gestion des livres (instance 2) |
| `book-service-3` | 8084 | 8081 | Gestion des livres (instance 3) |
| `book-mysql` | 3306 | 3306 | Base `bookdb` + volume `mysql_data` |

Les trois instances de `book-service` sont **le même code, la même image** : seule la redirection de port Docker change. À l'intérieur du conteneur, chaque instance écoute toujours sur `8081`.

![Arborescence du projet](docs/01-arborescence.png)

*Interprétation : deux projets Maven indépendants (`bookService/` et `pricingService/`) plus un `docker-compose.yml` à la racine. Chaque projet produit son propre jar et démarre dans sa propre JVM.*

---

## 2. Ce qui a été implémenté

### 2.1 `pricing-service`

- Spring Web + Actuator, port **8082**.
- `application.yml` expose `health` et `info`, avec `probes.enabled: true` (donc `/actuator/health/liveness` et `/actuator/health/readiness`).
- `PricingController` sur `/api/prices/{bookId}` :
  - `?fail=true` → panne forcée (`IllegalStateException`) ;
  - sinon 30 % de chances de panne aléatoire, pour simuler un service instable ;
  - sinon prix stable : `50.0 + (bookId % 10) * 5.0`.

### 2.2 `book-service`

- Spring Web + Data JPA + MySQL Driver + H2 + Actuator + **Resilience4j 2.2.0**.
- Entité `Book` (`title`, `author`, `stock`) avec la règle métier `stock > 0` **centralisée dans l'entité** (`decrementStock()`).
- `BookRepository` avec un **verrou base de données** `PESSIMISTIC_WRITE` sur `findByIdForUpdate`.
- `HttpConfig` : `RestTemplate` avec timeouts (connexion 1 s, lecture 2 s).
- `PricingClient` : `@Retry(name="pricing")` + `@CircuitBreaker(name="pricing", fallbackMethod="fallbackPrice")`, fallback renvoyant `0.0`.
- `BookService.borrow()` : `@Transactional`, verrou DB, décrément du stock, puis appel au prix.
- `ApiErrors` (`@RestControllerAdvice`) : `IllegalArgumentException` → **400**, `IllegalStateException` → **409**.

### 2.3 Profils Spring

| Profil | Base de données | URL de pricing |
|---|---|---|
| `dev` | H2 en mémoire | `http://localhost:8082` |
| `docker` | MySQL | `http://pricing-service:8082` |

Dans `application-docker.yml`, `mysql` et `pricing-service` sont les **noms de service Docker Compose** — c'est le DNS interne de Compose qui résout ces noms. Écrire `localhost` à la place pointerait vers le conteneur lui-même et provoquerait un `Connection refused`.

### 2.4 Resilience4j (configuration)

```yaml
resilience4j:
  retry:
    instances:
      pricing:
        maxAttempts: 3
        waitDuration: 300ms
  circuitbreaker:
    instances:
      pricing:
        slidingWindowType: COUNT_BASED
        slidingWindowSize: 10
        minimumNumberOfCalls: 5
        failureRateThreshold: 50
        waitDurationInOpenState: 10s
        permittedNumberOfCallsInHalfOpenState: 2
```

---

## 3. Docker : images et conteneurs

Les deux `Dockerfile` sont multi-étages : compilation Maven dans un premier stage, puis copie du jar dans une image JRE allégée qui contient `curl` (nécessaire au healthcheck).

```dockerfile
FROM maven:3.9.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn -q -DskipTests package

FROM eclipse-temurin:21-jre-jammy
RUN apt-get update && apt-get install -y curl && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
ENV SPRING_PROFILES_ACTIVE=docker   # uniquement dans book-service
EXPOSE 8081
ENTRYPOINT ["java","-jar","/app/app.jar"]
```

![Images et conteneurs](docs/02-images-et-conteneurs.png)

*Interprétation : 4 images construites (3 pour les instances de book-service, 1 pour pricing-service) et 5 conteneurs en marche. Les 3 conteneurs `book-service-*` sont **healthy** ou en démarrage, et les ports hôtes 8081 / 8083 / 8084 redirigent tous vers le port interne 8081.*

![docker compose ps](docs/05-docker-compose-ps.png)

*Interprétation : `book-mysql` et `pricing-service` sont marqués `(healthy)` — leur healthcheck passe. Les instances 2 et 3 n'ont volontairement pas de healthcheck dans le compose du TP, elles apparaissent donc « Up » sans mention de santé.*

---

## 4. Observabilité : Actuator

### 4.1 Health de tous les services

![Actuator health](docs/03-actuator-health.png)

*Interprétation : les quatre services répondent `"status":"UP"`. La différence importante est la présence du composant **`db`** côté `book-service` (8081, 8083, 8084) avec `"database":"MySQL"` : le healthcheck vérifie réellement la connexion à la base. `pricing-service` (8082) n'a pas de composant `db` puisqu'il n'utilise pas de base. On voit aussi les groupes `liveness` et `readiness`, activés par `probes.enabled: true`.*

### 4.2 Multi-instances : preuve que ce sont bien 3 JVM distinctes

![Multi-instances](docs/04-multi-instances.png)

*Interprétation : `/api/debug/instance` renvoie un `hostname` différent pour chacun des trois ports (8081, 8083, 8084) — ce sont bien trois conteneurs distincts. En revanche `internalPort=8081` partout : c'est normal, la différence de port n'existe qu'au niveau de la redirection Docker (`8083→8081` et `8084→8081`).*

---

## 5. Wait strategy : ne pas démarrer trop tôt

C'est l'un des points clés du TP. Sans `depends_on: condition: service_healthy`, `book-service` tente de joindre MySQL avant que celui-ci n'accepte les connexions, et échoue en boucle avec une `CommunicationsException: Connection refused`.

Le `docker-compose.yml` déclare donc un healthcheck sur MySQL (`mysqladmin ping`) et sur pricing-service (`curl /actuator/health`), puis :

```yaml
depends_on:
  mysql:
    condition: service_healthy
  pricing-service:
    condition: service_healthy
```

![Wait strategy](docs/06-wait-strategy.png)

*Interprétation : l'ordre est parfaitement respecté. Les conteneurs `book-service-*` passent par l'état « Created » et **attendent**, pendant que `book-mysql` et `pricing-service` sont en « Waiting » puis « Healthy ». Ce n'est qu'après l'apparition de `Healthy` pour les deux dépendances que les trois instances de book-service reçoivent « Starting » puis « Started ». Sans cette wait strategy, book-service démarrerait immédiatement et planterait.*

---

## 6. Le service de tarification et la simulation de panne

![Pricing et panne simulée](docs/07-pricing-panne-simulee.png)

*Interprétation : `/api/prices/1` renvoie `55.0` (soit `50 + (1 % 10) * 5`). Avec `?fail=true`, le service renvoie une erreur **500** — c'est la panne volontaire, indispensable pour pouvoir observer Resilience4j. Le endpoint `readiness` répond `UP`, ce qui est exactement ce que le healthcheck Docker interroge.*

---

## 7. Scénarios de validation

### 7.1 Scénario 1 — Données partagées (même MySQL)

![Scénario 8.1](docs/08-scenario-8-1-donnees-partagees.png)

*Interprétation : un livre créé via l'instance 1 (port 8081) est immédiatement visible via les instances 2 (8083) et 3 (8084). Les trois JVM partagent la **même base MySQL**, il n'y a donc aucune synchronisation à faire entre elles : la donnée est unique.*

### 7.2 Scénario 2 — Stock cohérent grâce au verrou DB

Le livre `Le Petit Prince` est créé avec un stock de **3**. On effectue ensuite **4 emprunts** répartis sur les trois instances.

![Scénario 8.2](docs/09-scenario-8-2-verrou-db.png)

*Interprétation : les trois premiers emprunts réussissent et le stock décroît régulièrement `2 → 1 → 0`. Le quatrième emprunt renvoie **HTTP 409** avec `{"error":"Plus d'exemplaires"}`. Le point essentiel est la cohérence : malgré trois JVM séparées, le stock n'est jamais décrémenté deux fois pour la même unité. C'est le `@Lock(PESSIMISTIC_WRITE)` qui l'assure — un `synchronized` Java n'aurait protégé qu'**une seule** JVM et aurait laissé passer des incohérences.*

### 7.3 Scénario 3 — Résilience : pricing arrêté, le service continue

On crée un livre `Fondation` avec un stock de 2, puis on **arrête** `pricing-service`.

![Scénario 8.3](docs/10-scenario-8-3-fallback.png)

*Interprétation : l'emprunt renvoie **HTTP 200** alors que le service de tarification est complètement arrêté. La réponse contient `price: 0.0` — c'est le **fallback** qui a pris le relais. Le retry a d'abord retenté l'appel 3 fois, le circuit breaker a constaté l'échec, puis `fallbackPrice(bookId, ex)` a renvoyé `0.0`. Le stock a bien été décrémenté : la panne d'un service externe **ne casse pas** le service principal.*

### 7.4 Scénario 4 — Volume MySQL : les données survivent au redémarrage

![Scénario 8.4](docs/11-scenario-8-4-volume-persistance.png)

*Interprétation : après un `docker compose down` **sans** l'option `-v`, le volume `tp270-observable_mysql_data` est toujours présent dans `docker volume ls`, et après le `docker compose up -d` les quatre livres sont intacts. Le volume nommé découple le cycle de vie des conteneurs de celui des données : détruire les conteneurs ne détruit pas la base.*

### 7.5 Vérification directe dans MySQL

![Table book dans MySQL](docs/12-mysql-table-book.png)

*Interprétation : la table `book` est bien créée automatiquement par Hibernate (`ddl-auto: update`) et contient les quatre livres avec leur stock tombé à 0 après les emprunts. Cela confirme que les trois instances écrivent toutes dans la même table `bookdb.book`.*

---

## 8. Synthèse

| Mécanisme | Ce qu'il apporte | Où on le voit |
|---|---|---|
| **Actuator** | Expose santé / readiness / liveness pour l'infrastructure | Capture 4.1 |
| **Healthcheck Docker** | Permet à Docker de savoir si un service est réellement prêt | Captures 3 et 5 |
| **Profiles Spring** | Même code, configuration différente (H2 en dev, MySQL en Docker) | `application-dev.yml` / `application-docker.yml` |
| **Volume MySQL** | Les données survivent aux redémarrages | Capture 7.4 |
| **Wait strategy** | Aucun démarrage « trop tôt », plus de crash au boot | Capture 5 |
| **Resilience4j (retry + CB + fallback)** | Une panne externe ne casse pas le service | Capture 7.3 |
| **Verrou DB** | Cohérence du stock malgré plusieurs JVM | Capture 7.2 |

---

## 9. Reproduire le TP

```bash
docker compose up -d --build
```

Puis vérifier :

```bash
curl -s http://localhost:8082/actuator/health
curl -s http://localhost:8081/actuator/health
curl -s http://localhost:8083/api/debug/instance
curl -s http://localhost:8084/api/debug/instance
```

Arrêter sans perdre les données :

```bash
docker compose down          # le volume mysql_data est conservé
docker compose down -v       # supprime aussi les données
```

---

## 10. Points à retenir

- **Profiles** : `dev` = H2, `docker` = MySQL conteneurisé.
- **Actuator** : `health` / `readiness` / `liveness` servent à l'infrastructure, pas à l'utilisateur.
- **Wait strategy** : évite les démarrages trop précoces et les erreurs en boucle.
- **Multi-instances** : un verrou JVM (`synchronized`) est inutile ; il faut un verrou base de données ou de l'optimistic locking (`@Version`).
- **Résilience** : le fallback empêche une panne externe de casser tout le service.
