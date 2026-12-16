# 03 — Cycle de vie d'une réservation

Le diagramme représente une seule réservation. Les dates sont bloquées provisoirement lors de sa création, et leur libération est indiquée sur les transitions qui mettent fin au blocage.

```mermaid
stateDiagram-v2
    [*] --> EN_ATTENTE: creerSiDisponible / créer la réservation et bloquer provisoirement les dates
    EN_ATTENTE --> CONFIRMEE: paiement accepté / conserver le blocage des dates
    EN_ATTENTE --> REFUSEE: paiement refusé / libérer les dates
    EN_ATTENTE --> ANNULEE: abandon du client / libérer les dates
    EN_ATTENTE --> EXPIREE: aucune issue pendant quinze minutes / libérer les dates
    CONFIRMEE --> TERMINEE: fin du séjour / lever le blocage actif
    REFUSEE --> [*]
    ANNULEE --> [*]
    EXPIREE --> [*]
    TERMINEE --> [*]
```

REFUSEE, ANNULEE, EXPIREE et TERMINEE sont des états terminaux dans ce modèle : aucune transition ne permet de reprendre cette réservation. CONFIRMEE n'est pas terminale, car elle devient TERMINEE à la fin du séjour.

| État | Situation des dates |
|---|---|
| EN_ATTENTE | Bloquées provisoirement |
| CONFIRMEE | Bloquées pour le séjour |
| REFUSEE | Libérées |
| ANNULEE | Libérées |
| EXPIREE | Libérées |
| TERMINEE | Blocage actif levé ; les dates du séjour passé ne sont plus retenues |

## Questions

**Pourquoi « vérifier les dates » n'est-il pas un état de réservation ?**  
La vérification est une activité de contrôle avant la création, pas une situation durable d'une réservation. Si les dates sont invalides, aucune réservation n'existe ; si elles sont valides et disponibles, la réservation est créée directement en EN_ATTENTE.

**Une demande invalide peut-elle devenir REFUSEE ?**  
Non. REFUSEE décrit une réservation existante dont la tentative de paiement a été refusée. Une demande avec des dates invalides ne crée ni réservation ni paiement (R01).

**Que doit faire le client après un paiement refusé ?**  
La réservation passe à REFUSEE et les dates sont libérées. Le client doit recommencer avec une nouvelle réservation ; une nouvelle tentative de paiement n'est pas ajoutée à la réservation refusée (R04–R05).
