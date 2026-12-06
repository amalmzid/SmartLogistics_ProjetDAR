# Architecture & Conception — Smart Logistics

## 1. Idée générale du projet

**Smart Logistics** est une plateforme distribuée de gestion logistique intelligente développée en **Java 17** avec **Maven Multi-Module**. Elle répond à une problématique concrète d'entreprise : **orchestrer plusieurs entrepôts géographiquement répartis (Tunis, Sousse, Sfax, Gabès)** tout en automatisant les décisions critiques et en assurant un suivi en temps réel.

### Objectifs fonctionnels principaux
- **Sélection intelligente d'entrepôt** : éviter les ruptures et réduire les coûts/délais en choisissant automatiquement le dépôt optimal selon 5 critères pondérés.
- **Gestion centralisée des stocks multi-dépôts** : réservation atomique lors des commandes, transferts inter-dépôts et alertes instantanées sous seuil critique.
- **Affectation optimale des livreurs** : sélection du meilleur livreur `DISPONIBLE` selon sa proximité au dépôt, sa charge active et son véhicule.
- **Télémétrie GPS en temps réel** : remontée continue des coordonnées des livreurs par Socket TCP et diffusion instantanée dans le navigateur du client via SSE.
- **Sécurité & multi-rôles (RBAC)** : 4 espaces dédiés (`CLIENT`, `GESTIONNAIRE_STOCK`, `LIVREUR`, `ADMINISTRATEUR`).

---

## 2. Justification des choix technologiques

| Technologie | Port / Protocole | Rôle dans Smart Logistics | Pourquoi ce choix ? |
| :--- | :--- | :--- | :--- |
| **JNDI** (`ServiceLocator`) | `:1099` (RMI) & `:61616` (JMS) | Annuaire centralisé pour localiser dynamiquement les stubs RMI et les destinations JMS. | Supprime tout couplage avec des adresses codées en dur (`jndi.properties` surchargeable via `-D`). |
| **Java RMI** | `:1099` (TCP/JRMP) | Appels distants synchrones fortement typés vers les **6 services métier**. | Idéal pour les opérations transactionnelles où le client attend une réponse immédiate (authentification, création de commande, calcul de score). |
| **Apache ActiveMQ (JMS)** | `:61616` (OpenWire) | Bus événementiel asynchrone : **Topics** (`orders`, `delivery`) et **Queue** (`alerts.stock`). | Découple les producteurs d'événements des consommateurs (notifications persistées, alertes stock, SSE) sans bloquer le thread appelant. |
| **Sockets TCP Multithread** | `:9095` (TCP JSON/ligne) | Réception concurrente de la télémétrie GPS et des statuts des livreurs (`DeliveryTcpServer`). | Faible latence, protocole léger adapté aux terminaux embarqués, gestion simultanée de plusieurs livreurs via `ExecutorService` + `ConcurrentHashMap`. |
| **H2 TCP Server + HikariCP** | `:9092` (TCP JDBC) | Base relationnelle centralisée en mode compatible PostgreSQL. | Permet à plusieurs JVM distinctes d'accéder simultanément à la même base avec un pool de connexions performant (`HikariCP`). |
| **Javalin + SSE** | `:8080` (HTTP/REST + SSE) | Passerelle Web, sessions HTTP, RBAC et streaming temps réel vers le navigateur. | Léger, rapide à démarrer, et **Server-Sent Events (SSE)** offre du push unidirectionnel natif en HTTP pour les mises à jour GPS et alertes. |
| **BCrypt + `LoginAttemptLimiter`** | Serveur (`AuthServiceImpl`) | Hachage salé des mots de passe, validation serveur (`InputValidator`) et anti brute-force. | Protège les comptes (blocage après 5 échecs) et empêche toute falsification des prix ou rôles côté client. |

---

## 3. Architecture globale (6 modules Maven & 3 nœuds JVM)

### Découpage en 6 modules Maven
1. **`smart-logistics-common`** : Contrats partagés — 6 interfaces RMI (`Remote`), DTOs sérialisables, énumérations, exceptions métier, `ServiceLocator` / `JndiConfig` et utilitaires de sécurité (`PasswordUtil`, `InputValidator`).
2. **`smart-logistics-database`** : Infrastructure de persistance — `H2TcpServerBootstrap`, `DataSourceFactory` (HikariCP), `SchemaInitializer` (`schema.sql`), `DemoDataSeeder` et les 11 DAOs JDBC.
3. **`smart-logistics-jms`** : Bus asynchrone — `EmbeddedJmsBroker` (ActiveMQ), `JmsEventPublisher`, `JmsEventSubscriber` et `LogisticsEvent`.
4. **`smart-logistics-socket`** : Couche télémétrie — `DeliveryTcpServer`, `DriverClientHandler`, protocole `TcpMessage` / `TcpMessageType` et `DriverRouteSimulator`.
5. **`smart-logistics-server`** : Cœur métier — Implémentations des 6 services RMI, algorithmes (`WarehouseOptimizer`, `DriverOptimizer`, `GeoDistanceUtil`), `JmsNotificationBridge`, `LoginAttemptLimiter` et les 3 lanceurs JVM.
6. **`smart-logistics-web`** : Passerelle Web — `AppWebGateway`, `RbacMiddleware`, `RmiGatewayHelper`, `SessionManager`, contrôleurs REST, `SseStreamController` et interface HTML/CSS/JS.

### Schéma d'architecture globale

```mermaid
flowchart TD
    Browser["Navigateur Web (4 Rôles RBAC)"] <-->|"HTTP REST + SSE (:8080)"| Web["JVM 3 : AppWebGateway (Javalin)"]
    DriverCLI["Terminal / Simulateur Livreur"] <-->|"Socket TCP JSON (:9095)"| TcpSrv["DeliveryTcpServer (Pool de Threads)"]

    subgraph JVM2["JVM 2 : BusinessServicesLauncher"]
        TcpSrv -->|"Lookup JNDI -> RMI"| SvcRMI["6 Services Java RMI"]
        SvcRMI --> Opt["WarehouseOptimizer & DriverOptimizer"]
        JmsBridge["JmsNotificationBridge"]
    end

    Web -->|"Lookup JNDI (:1099)"| JNDI["Annuaire RMI / JNDI (:1099)"]
    Web -->|"Appels synchrones RMI"| SvcRMI

    subgraph JVM1["JVM 1 : CentralInfrastructureLauncher"]
        JNDI
        Broker["Broker ActiveMQ JMS (:61616)"]
        H2["H2 TCP Server (:9092)"]
    end

    SvcRMI -->|"JDBC / HikariCP"| H2
    SvcRMI -->|"Publish Events"| Broker
    Broker -->|"Topics & Queue"| JmsBridge
    JmsBridge -->|"Persist notifications"| H2
    Broker -->|"Topics orders & delivery"| SSE["SseStreamController"]
    SSE -->|"Push temps réel"| Browser
```

### Déploiement distribué multi-JVM
La plateforme peut être lancée en **3 processus JVM indépendants** (démontrant la distribution réelle) :
1. **`CentralInfrastructureLauncher`** : démarre H2 TCP (`:9092`), initialise le schéma et les données de démo, lance l'annuaire RMI (`:1099`) et le broker ActiveMQ (`:61616`).
2. **`BusinessServicesLauncher`** : démarre `DeliveryTcpServer` (`:9095`), exporte et enregistre les 6 services RMI dans JNDI via `ServiceLocator`, et active `JmsNotificationBridge`.
3. **`AppWebGateway`** : démarre Javalin (`:8080`), résout les services distants via JNDI/RMI et relie ActiveMQ au flux SSE.

---

## 4. Architecture spécifique de chaque service

### 4.1 `AuthService` (`AuthServiceImpl`)
- **Rôle** : Authentification, inscription client, réinitialisation de mot de passe, gestion des utilisateurs et des rôles.
- **Mécanismes internes** :
  - Vérification des entrées via `InputValidator`.
  - Protection anti brute-force par `LoginAttemptLimiter` (clé `email|ip`, blocage temporaire après 5 tentatives échouées).
  - Vérification du mot de passe haché via `PasswordUtil.verify` (BCrypt).
  - Persistance dans `users` et `password_reset_tokens` via `UserDao`.

### 4.2 `WarehouseService` (`WarehouseServiceImpl`) & `WarehouseOptimizer`
- **Rôle** : Gestion des dépôts (`ACTIF`, `INACTIF`, `MAINTENANCE`) et exécution de l'algorithme de sélection d'entrepôt.
- **Algorithme `WarehouseOptimizer.selectBestWarehouse(...)`** :
  1. **Éligibilité stricte** : exclut les dépôts non `ACTIF`, saturés (`loadPct >= 100%`) ou ayant un stock disponible insuffisant pour au moins un article.
  2. **Scoring pondéré sur 100** :
     - Distance Haversine dépôt → client : **40%**
     - Charge actuelle du dépôt : **25%**
     - Temps estimé (préparation + transit) : **15%**
     - Coût estimé de livraison : **10%**
     - Nombre de livreurs `DISPONIBLE` dans un rayon de 35 km : **10%**
  3. Retourne un `SmartDecisionDTO` complet avec la liste classée des candidats et les justifications lisibles (`warehouseReasons`).

### 4.3 `StockService` (`StockServiceImpl`)
- **Rôle** : Gestion du catalogue produits (`products`) et des stocks par entrepôt (`stocks`).
- **Mécanismes internes** :
  - **Réservation atomique** (`reserveStockForOrder`) lors de la création de commande et **libération** (`releaseStockForOrder`) en cas d'annulation ou d'erreur.
  - **Transfert inter-dépôts** (`transferStock`) avec contrôle de disponibilité.
  - **Alertes automatiques JMS** : si la quantité disponible passe sous `low_stock_threshold`, publication d'un événement `EventType.LOW_STOCK` dans la Queue `smartlogistics.alerts.stock`.

### 4.4 `OrderService` (`OrderServiceImpl`)
- **Rôle** : Orchestration complète du cycle de vie d'une commande (`CREATED` → `PREPAREE` → `DRIVER_ASSIGNED` → `EN_ROUTE` → `LIVREE`).
- **Architecture spécifique** : agit comme **orchestrateur RMI** :
  - Appelle `WarehouseService.findBestWarehouse(...)` via `ServiceLocator`.
  - Appelle `StockService.reserveStockForOrder(...)` via `ServiceLocator`.
  - Recalcule **côté serveur** les prix unitaires, le total et le coût de livraison.
  - Simule le paiement (`COD` ou `CARTE_SIMULEE`, avec refus simulé si la carte finit par `0000`).
  - Persiste la commande, ses lignes, le paiement (`OrderDao`) et la décision (`SmartDecisionDao`), puis publie `ORDER_CREATED` et `WAREHOUSE_SELECTED` sur ActiveMQ.

### 4.5 `DeliveryService` (`DeliveryServiceImpl`) & `DriverOptimizer`
- **Rôle** : Gestion des livreurs, affectation intelligente et suivi GPS.
- **Algorithme `DriverOptimizer.selectBestDriver(...)`** :
  - Filtre uniquement les livreurs au statut `DISPONIBLE`.
  - Score pondéré : **Proximité au dépôt (50%)**, **Charge de livraisons actives (30%)**, **Temps d'approche estimé selon le véhicule (20%)**.
  - Crée la livraison (`DeliveryDao`), met à jour le livreur et la commande, sauvegarde le score dans `smart_decisions` et publie `DRIVER_ASSIGNED` sur JMS.
- **Suivi GPS** (`updateDriverPosition`, `updateDeliveryStatus`) : met à jour les coordonnées et la distance restante en base, puis publie `POSITION_UPDATED`, `DELIVERY_STARTED` ou `DELIVERY_COMPLETED` sur le Topic `smartlogistics.events.delivery`.

### 4.6 `NotificationService` (`NotificationServiceImpl`) & `JmsNotificationBridge`
- **Rôle** : Consultation des notifications par utilisateur/rôle et supervision du cluster (`getSystemHealth()`).
- **Architecture spécifique** :
  - `JmsNotificationBridge` écoute les 2 Topics et la Queue ActiveMQ.
  - Il persiste toutes les notifications métier en base (`notifications`), tout en **filtrant `POSITION_UPDATED`** pour ne pas saturer la base avec les coordonnées GPS continues (qui passent uniquement en SSE).
  - Pour `LOW_STOCK`, il duplique automatiquement l'alerte vers `ADMINISTRATEUR`.
  - `getSystemHealth()` sonde en temps réel la disponibilité de H2 TCP, JNDI/RMI, ActiveMQ, `DeliveryTcpServer` et le nombre de livreurs connectés en TCP.

### 4.7 Serveur Socket TCP (`DeliveryTcpServer` & `DriverClientHandler`)
- **Rôle** : Point d'entrée temps réel des terminaux livreurs sur le port `9095`.
- **Architecture spécifique** :
  - Boucle `ServerSocket.accept()` déléguant chaque connexion à un `ExecutorService` (`Executors.newCachedThreadPool()`).
  - Suivi des livreurs actifs dans une `ConcurrentHashMap<Long, DriverClientHandler>`.
  - Protocole JSON ligne par ligne (`TcpMessageType` : `AUTH`, `HEARTBEAT`, `DELIVERY_STARTED`, `POSITION_UPDATE`, `STATUS_UPDATE`, `DELIVERY_COMPLETED`), relayé vers `DeliveryService` via JNDI/RMI.

---

## 5. Schémas explicatifs des flux

### 5.1 Flux de création de commande & Smart Optimizer (Synchrone RMI + Asynchrone JMS)

```mermaid
sequenceDiagram
    actor Client
    participant Web as AppWebGateway (:8080)
    participant JNDI as ServiceLocator (JNDI :1099)
    participant OrderSvc as OrderServiceImpl (RMI)
    participant WhSvc as WarehouseServiceImpl (RMI)
    participant StockSvc as StockServiceImpl (RMI)
    participant H2 as H2 TCP (:9092)
    participant JMS as ActiveMQ (:61616)

    Client->>Web: POST /api/client/orders
    Web->>JNDI: lookup("OrderService")
    Web->>OrderSvc: createOrder(request)
    OrderSvc->>JNDI: lookup("WarehouseService", "StockService")
    OrderSvc->>WhSvc: findBestWarehouse(items, lat, lng)
    WhSvc-->>OrderSvc: SmartDecisionDTO (Dépôt optimal + scores)
    OrderSvc->>StockSvc: reserveStockForOrder(warehouseId, items)
    StockSvc->>H2: UPDATE stocks (réservation atomique)
    OrderSvc->>H2: INSERT orders, order_items, payments, smart_decisions
    OrderSvc->>JMS: Publish ORDER_CREATED & WAREHOUSE_SELECTED
    OrderSvc-->>Web: OrderDTO
    Web-->>Client: 201 Created + Détails Smart Decision
```

### 5.2 Flux temps réel GPS (Socket TCP → RMI → ActiveMQ JMS → SSE)

```mermaid
sequenceDiagram
    actor Livreur
    participant TCP as DeliveryTcpServer (:9095)
    participant DelSvc as DeliveryServiceImpl (RMI)
    participant H2 as H2 TCP (:9092)
    participant JMS as ActiveMQ Topic (:61616)
    participant Bridge as JmsNotificationBridge
    participant SSE as SseStreamController (:8080)
    actor Client

    Livreur->>TCP: JSON POSITION_UPDATE (driverId, deliveryId, lat, lng)
    TCP->>DelSvc: updateDriverPosition(...) via JNDI/RMI
    DelSvc->>H2: UPDATE drivers & deliveries (lat, lng, remaining_km)
    DelSvc->>JMS: Publish EventType.POSITION_UPDATED
    JMS-->>Bridge: Reçoit POSITION_UPDATED (ignoré en BD pour éviter la saturation)
    JMS-->>SSE: Reçoit POSITION_UPDATED
    SSE-->>Client: Push SSE event "POSITION_UPDATED"
    Note over Client: Le marqueur avance en direct sur la carte
```
