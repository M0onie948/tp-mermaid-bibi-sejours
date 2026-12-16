# Documenter une réservation avec Mermaid

**Auteur :** Mayleen Saint-Cyr

## Objectif

Ce dépôt documente, avec des diagrammes Mermaid et des scénarios de préparation aux tests, le parcours d'une réservation dans le site fictif **Bibi Séjours**. Il sert à rendre les règles métier et les responsabilités des acteurs compréhensibles avant toute réalisation.

Bibi Séjours est un service fictif de réservation de logements. Le client choisit un logement et ses dates, puis une réservation disponible peut être créée et soumise à une tentative de paiement.

## Documents

- [Parcours](docs/01-parcours.md)
- [Séquence](docs/02-sequence.md)
- [États](docs/03-etats.md)
- [Classes](docs/04-classes.md)
- [Vérifications et revue](docs/05-verification.md)

## Rendu

Les fichiers sont rédigés en Markdown. Les blocs Mermaid se rendent dans un aperçu Markdown compatible, notamment sur GitHub. Le rendu peut varier selon le lecteur Markdown utilisé ; la source textuelle des diagrammes reste la référence.

## Limites du modèle

Les montants sont exprimés en centimes d'euro ; le calcul tarifaire est hors périmètre. Les diagrammes décrivent des règles et des scénarios de préparation aux tests, pas des tests exécutés. Aucun paiement réel, remboursement, panne ou réponse tardive n'est modélisé.

Aucun site web n'a été développé ni exécuté dans le cadre de ce dépôt.

**Aide à la rédaction :** une IA a été utilisée pour la rédaction et la relecture de cette documentation, si cela est autorisé par l'enseignant.
