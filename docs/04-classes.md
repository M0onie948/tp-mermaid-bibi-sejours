# 04 — Classes métier

Ce diagramme décrit uniquement les objets métier du modèle, sans API, navigateur ni base de données.

```mermaid
classDiagram
    class Client {
        +String identifiant
        +String nom
        +String courriel
    }
    class Logement {
        +String identifiant
        +String adresse
        +Boolean disponible
    }
    class Reservation {
        +String identifiant
        +Date dateArrivee
        +Date dateDepart
        +StatutReservation statut
        +Integer montantCentimes
        +confirmer()
        +refuser()
        +annuler()
        +expirer()
        +terminer()
    }
    class Paiement {
        +String identifiant
        +Integer montantCentimes
        +ResultatPaiement resultat
    }
    Client "1" -- "0..*" Reservation : effectue
    Logement "1" -- "0..*" Reservation : concerne
    Reservation "1" -- "0..1" Paiement : possède une tentative
```

## Associations et multiplicités

- Chaque `Reservation` est liée à exactement un `Client` et un `Logement`. Chaque client et chaque logement peuvent être liés à zéro, une ou plusieurs réservations.
- Une `Reservation` possède zéro ou une tentative de `Paiement`. Chaque paiement est lié à exactement une réservation.
- Ces multiplicités représentent R09 et limitent à une tentative de paiement par réservation (R04).

## Préconditions des méthodes de `Reservation`

Les méthodes de transition ne changent que l'état indiqué ; les dates sont libérées lorsqu'une transition métier l'exige.

| Méthode | Précondition |
|---|---|
| `confirmer()` | La réservation est EN_ATTENTE et son unique tentative de paiement est acceptée. |
| `refuser()` | La réservation est EN_ATTENTE et son unique tentative de paiement est refusée ; la méthode libère les dates. |
| `annuler()` | La réservation est EN_ATTENTE et le client l'abandonne ; la méthode libère les dates. |
| `expirer()` | La réservation est EN_ATTENTE sans issue depuis quinze minutes ; la méthode libère les dates. |
| `terminer()` | La réservation est CONFIRMEE et la date de fin du séjour est atteinte. |

## Statut et résultat

Le **statut de réservation** décrit le cycle de vie de la réservation (`EN_ATTENTE`, `CONFIRMEE`, `REFUSEE`, `ANNULEE`, `EXPIREE`, `TERMINEE`). Le **résultat du paiement** décrit uniquement l'issue de la tentative (`ACCEPTE` ou `REFUSE`). Ce sont deux informations distinctes : un résultat de paiement accepté entraîne la confirmation, mais le résultat ne remplace pas le statut de la réservation.

## Pourquoi l'association n'est-elle pas automatiquement une composition ?

Une association exprime un lien métier et ses multiplicités ; elle ne signifie pas à elle seule que la partie n'existe que pendant la durée de vie du tout. Le modèle ne précise pas les règles de suppression ni la propriété du cycle de vie du client, du logement ou de la tentative. Une composition imposerait cette sémantique de dépendance, qui n'est pas établie par R09.
