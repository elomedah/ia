# 3.1 - Construire un premier RAG

Vous allez construire un assistant qui répond à des questions sur les cours du dépôt GitHub public `elomedah/ia`, à partir de fiches documentaires déjà préparées. Vous utiliserez d'abord une keyword search, puis vous transmettrez les passages retrouvés à un LLM.

Les supports sont en français. Les termes techniques restent en anglais et sont expliqués lors de leur introduction.

## Parcours

1. [3.1.1 - Construire un premier RAG pipeline](3.1.1-premier-rag.md) : introduction, environnement, RAG, dataset et génération.
2. [3.1.2 - Construire la search](3.1.2-search.md).
3. [3.1.3 - Construire le prompt](3.1.3-building-prompt.md).
4. [3.1.4 - Créer un RAG helper](3.1.4-rag-helper.md).
5. [3.1.5 - Séparer data ingestion et interrogation](3.1.5-data-ingestion.md).
6. [3.1.6 - Bilan et prochaines étapes](3.1.6-rag-next-steps.md).

Vous devez savoir manipuler des listes, des dictionnaires, des fonctions et des classes Python. Exécutez les cellules du premier support dans l'ordre, dans le même notebook `rag.ipynb`. Les étapes 3.1.4 et 3.1.5 organisent ensuite ce code en fichiers Python et séparent l'ingestion de l'interrogation.
