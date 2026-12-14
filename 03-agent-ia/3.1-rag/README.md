# 3.1 - Construire un premier RAG

Vous allez construire un assistant qui répond à des questions sur les cours du dépôt GitHub public `elomedah/ia`, à partir de fiches documentaires déjà préparées. Vous utiliserez d'abord une keyword search, puis vous transmettrez les passages retrouvés à un LLM.

Les supports sont en français. Les termes techniques restent en anglais et sont expliqués lors de leur introduction.

## Parcours

1. [3.1.1 - Construire un premier RAG pipeline](3.1.1-premier-rag.md) : introduction, environnement, RAG, dataset, search, prompt et génération.
2. [3.1.2 - Créer un RAG helper](3.1.2-rag-helper.md).
3. [3.1.3 - Séparer data ingestion et interrogation](3.1.3-data-ingestion.md).
4. [3.1.4 - Bilan et prochaines étapes](3.1.4-rag-next-steps.md).

Vous devez savoir manipuler des listes, des dictionnaires, des fonctions et des classes Python. Exécutez les cellules du premier support dans l'ordre, dans le même notebook `rag.ipynb`. Les étapes 3.1.2 et 3.1.3 organisent ensuite ce code en fichiers Python et séparent l'ingestion de l'interrogation.
