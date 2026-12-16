# 05 — Vérifications et revue

Les scénarios ci-dessous préparent la vérification des règles métier. Ils ne décrivent pas des tests exécutés et ne supposent aucun site web opérationnel.

## Découverte Mermaid

**Quelle est la différence entre un identifiant Mermaid et le texte affiché ?**  
L'identifiant, par exemple `EN_ATTENTE` ou `date_depart`, sert de référence stable dans le code du diagramme. Le texte affiché est le libellé lisible présenté au lecteur ; il peut être différent de l'identifiant, par exemple `date_depart["Date de départ"]`.

**Quel est l'intérêt de conserver la source textuelle ?**  
La source est modifiable, révisable dans l'historique Git et diffable. Elle permet de corriger les règles et de régénérer le diagramme sans dépendre d'une image opaque ou d'une capture d'écran.

**Quelle est la différence entre une erreur de syntaxe et une erreur métier ?**  
Une erreur de syntaxe empêche l'outil Mermaid d'analyser ou de rendre le diagramme, par exemple une transition mal formée. Une erreur métier est un diagramme syntaxiquement valide qui représente une règle incorrecte, par exemple demander un paiement avant la création d'une réservation.

## Exemples de diagnostic de syntaxe

L'énoncé source n'étant pas présent dans le dépôt, les trois extraits fautifs ci-dessous sont des exemples pédagogiques représentatifs, et non des citations de l'énoncé.

### Exemple 1 — Flowchart sans relation

**Code fautif :**

```text
flowchart TD
    A["Saisie des dates"]
    B{"Dates valides ?"}
    A B
```

**Erreur :** `A B` ne définit aucun lien Mermaid entre les nœuds.  
**Correction :**

```mermaid
flowchart TD
    A["Saisie des dates"] --> B{"Dates valides ?"}
```

**Justification :** `-->` indique explicitement une arête dirigée de la saisie vers la décision.

### Exemple 2 — Transition d'état mal formée

**Code fautif :**

```text
stateDiagram-v2
    EN_ATTENTE CONFIRMEE: paiement accepté
```

**Erreur :** la transition ne contient pas le séparateur requis entre l'état source et l'état cible.  
**Correction :**

```mermaid
stateDiagram-v2
    EN_ATTENTE --> CONFIRMEE: paiement accepté
```

**Justification :** `-->` exprime la transition de EN_ATTENTE vers CONFIRMEE ; son libellé donne l'événement déclencheur.

### Exemple 3 — Déclaration de participant mal formée

**Code fautif :**

```text
sequenceDiagram
    participant Client:
    Client->>API: Envoyer une demande
```

**Erreur :** le nom `Client:` incorpore un deux-points parasite et ne déclare pas les deux participants utilisés dans le message.  
**Correction :**

```mermaid
sequenceDiagram
    participant Client
    participant API
    Client->>API: Envoyer une demande
```

**Justification :** les participants utilisés doivent être déclarés avec un identifiant cohérent ; le deux-points sépare ensuite les extrémités du message et son libellé.

## Scénarios de préparation aux vérifications

| ID | Règle | Données ou événement | Précondition | Résultat observable attendu | Diagramme concerné |
|---|---|---|---|---|---|
| V01 | R01 | Arrivée le 10 juin, départ le 10 juin | Aucun enregistrement de réservation pour la demande | Demande de correction ; aucune réservation et aucun paiement | Parcours, Séquence |
| V02 | R02 | Dates valides, logement indisponible | La validation des dates est passée | Demande refusée ; ni réservation ni paiement | Parcours, Séquence |
| V03 | R03–R04 | Dates valides, logement disponible, paiement accepté | `creerSiDisponible` a créé EN_ATTENTE et bloqué les dates ; aucune tentative n'existe | Une tentative est enregistrée, son résultat est persisté, réservation CONFIRMEE et dates toujours bloquées | Parcours, Séquence, États, Classes |
| V04 | R04–R05 | Paiement refusé | Réservation EN_ATTENTE avec dates bloquées et sans tentative préalable | Résultat refusé persisté, statut REFUSEE, dates libérées ; aucune transition vers CONFIRMEE | Parcours, Séquence, États |
| V05 | R06 | Abandon du client | Réservation EN_ATTENTE | Statut ANNULEE et dates libérées | États, Classes |
| V06 | R07 | Quinze minutes sans issue | Réservation EN_ATTENTE, sans paiement accepté ou refusé | Statut EXPIREE et dates libérées | États, Classes |
| V07 | R08 | Fin de la période du séjour | Réservation CONFIRMEE | Statut TERMINEE ; aucun blocage actif ne subsiste pour les dates passées | États, Classes |
| V08 | R04–R05 | Demande de confirmer une réservation REFUSEE | Réservation déjà REFUSEE après un paiement refusé | Transition interdite ; état REFUSEE et dates libérées inchangés | États, Classes |
| V09 | R03, R09 | Deux demandes concurrentes pour le même logement et les mêmes dates | Le logement est initialement disponible pour les deux demandes | `creerSiDisponible` n'en crée qu'une comme EN_ATTENTE ; l'autre est refusée sans réservation ni paiement | Parcours, Séquence, Classes |

Les montants manipulés dans ces scénarios sont des valeurs en centimes d'euro déjà fournies au modèle. Leur calcul n'est pas vérifié.

## Matrice de traçabilité

| Règle | Représentation | Scénario de vérification |
|---|---|---|
| R01 — Dates valides avant toute création | Parcours, Séquence, États (absence d'état avant création) | V01 |
| R02 — Indisponibilité sans réservation ni paiement | Parcours, Séquence | V02 |
| R03 — Création EN_ATTENTE et blocage atomiques via `creerSiDisponible` | Parcours, Séquence, États | V03, V09 |
| R04 — Au plus une tentative ; acceptation confirme | Parcours, Séquence, Classes | V03, V04, V08 |
| R05 — Refus, libération, nouvel essai sur nouvelle réservation | Parcours, Séquence, États | V04, V08 |
| R06 — Abandon d'EN_ATTENTE et libération | États, Classes | V05 |
| R07 — Expiration après quinze minutes et libération | États, Classes | V06 |
| R08 — CONFIRMEE devient TERMINEE à la fin du séjour | États, Classes | V07 |
| R09 — Associations et multiplicités des objets métier | Classes | V03, V09 |
| R10 — API orchestre ; stockage persiste ; navigateur sans accès direct au stockage ou au paiement | Séquence, responsabilités | V02, V03, V04 |

## Revue / auto-revue

- **Ambiguïté identifiée :** « libérer les dates » à la fin d'un séjour terminé pourrait être lu comme la remise à disposition de dates futures, alors que le séjour est déjà passé.
- **Correction proposée :** distinguer la libération d'un blocage actif de la disponibilité commerciale du logement.
- **Décision retenue :** le tableau d'états indique que TERMINEE signifie que le blocage actif est levé et que les dates passées ne sont plus retenues ; il ne spécifie pas la disponibilité commerciale du logement.
- **Nouvelle vérification effectuée :** le scénario V07 vérifie le passage CONFIRMEE → TERMINEE et l'absence de blocage actif, sans conclure que des dates passées redeviennent disponibles.

## Aides utilisées

Une IA a été utilisée pour aider à rédiger et relire les explications, les diagrammes et les scénarios. Cette mention est à conserver si l'usage d'une IA est autorisé par l'enseignant. Les exemples de syntaxe sont des exemples pédagogiques créés pour cette documentation, car les extraits exacts du sujet n'ont pas été fournis.
