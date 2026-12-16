# 01 — Parcours de réservation

Ce parcours présente la demande d'un client depuis la saisie des dates jusqu'au résultat de la tentative de paiement.

```mermaid
flowchart TD
    A["Le client choisit un logement et saisit les dates"] --> B{"Départ strictement après l'arrivée ?"}
    B -- "Non : dates invalides" --> C["Demander la correction des dates"]
    C --> A
    B -- "Oui : dates valides" --> D{"Logement disponible ?"}
    D -- "Non : indisponible" --> E["Refuser la demande<br/>Aucune réservation ni paiement"]
    D -- "Oui : disponible" --> F["creerSiDisponible : créer EN_ATTENTE<br/>et bloquer provisoirement les dates"]
    F --> G["Demander une tentative de paiement"]
    G --> H{"Paiement accepté ?"}
    H -- "Oui : accepté" --> I["Passer la réservation à CONFIRMEE"]
    H -- "Non : refusé" --> J["Passer la réservation à REFUSEE<br/>et libérer les dates"]
```

Les libellés des branches indiquent la condition et son issue. Une date de départ égale ou antérieure à la date d'arrivée est invalide : le client doit corriger la saisie, sans création de réservation ni demande de paiement (R01). Le contrôle final de disponibilité et la création EN_ATTENTE constituent l'opération métier `creerSiDisponible` (R02–R03). Si le logement est indisponible, la demande est refusée sans réservation ni paiement (R02). Le paiement n'est demandé qu'après la création EN_ATTENTE ; son acceptation confirme la réservation, tandis que son refus la fait passer à REFUSEE et libère les dates (R04–R05).

L'abandon d'une réservation EN_ATTENTE et son expiration après quinze minutes sont traités dans le [diagramme d'états](03-etats.md).
