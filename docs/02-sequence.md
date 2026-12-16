# 02 — Séquence de réservation

Le diagramme montre les échanges pour les cas de dates invalides, de logement indisponible, de paiement accepté et de paiement refusé. Les branches sont fermées : aucun paiement n'est demandé avant la création EN_ATTENTE, et le résultat du paiement est enregistré avant la réponse au navigateur.

```mermaid
sequenceDiagram
    actor Client
    participant Navigateur
    participant API
    participant Stockage
    participant Paiement

    Client->>Navigateur: Choisir logement et dates
    Navigateur->>API: Demander une réservation
    API->>API: Contrôler que départ > arrivée
    alt Dates invalides
        API-->>Navigateur: Demander la correction des dates
        Navigateur-->>Client: Afficher la demande de correction
    else Dates valides
        API->>Stockage: creerSiDisponible(logement, dates)
        alt Logement indisponible
            Stockage-->>API: Indisponible
            API-->>Navigateur: Refuser la demande, sans réservation
            Navigateur-->>Client: Afficher le refus
        else Logement disponible
            Stockage->>Stockage: Créer EN_ATTENTE et bloquer provisoirement les dates
            Stockage-->>API: Réservation EN_ATTENTE créée
            API->>Paiement: Demander une tentative de paiement
            alt Paiement accepté
                Paiement-->>API: Accepté
                API->>Stockage: Enregistrer le résultat et passer à CONFIRMEE
                Stockage-->>API: Mise à jour enregistrée
                API-->>Navigateur: Réservation CONFIRMEE
                Navigateur-->>Client: Afficher la confirmation
            else Paiement refusé
                Paiement-->>API: Refusé
                API->>Stockage: Enregistrer le résultat, passer à REFUSEE et libérer les dates
                Stockage-->>API: Mise à jour enregistrée
                API-->>Navigateur: Réservation REFUSEE
                Navigateur-->>Client: Afficher le refus du paiement
            end
        end
    end
```

## Responsabilités

- **Client** : choisit le logement et les dates, puis consulte le résultat.
- **Navigateur** : transmet la demande à l'API et affiche ses réponses. Il ne communique ni avec le stockage ni avec le prestataire de paiement.
- **API** : contrôle les dates, orchestre la création et la tentative de paiement, et attend la persistance du résultat avant de répondre.
- **Stockage** : réalise atomiquement le contrôle final de disponibilité et la création via `creerSiDisponible`, conserve la réservation et le résultat du paiement, et libère les dates après un refus.
- **Paiement** : prestataire qui accepte ou refuse la tentative ; il n'est sollicité qu'après la création EN_ATTENTE.

Les échanges décrivent un scénario de préparation aux tests, pas l'exécution d'un paiement.
