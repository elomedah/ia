# 3.3 - Vector Search sur votre base documentaire

## Pourquoi étudier la recherche vectorielle ?

En 3.1, le RAG retrouve des documents par mots-clés dans la base documentaire du dépôt `elomedah/ia`. Cette approche est simple et reste utile pour les noms propres, les identifiants et les termes exacts. Elle peut toutefois manquer deux formulations qui expriment la même intention avec des mots différents.

La **vector search** compare des représentations numériques du sens, appelées **embeddings**. Elle peut rapprocher des paraphrases sans mots communs. Elle ajoute cependant un modèle d'embeddings, du temps de calcul, du stockage et une nouvelle étape à évaluer. Vous allez tester son intérêt sur les documents du dépôt `elomedah/ia` et comparer les résultats à ceux de la recherche lexicale. La recherche vectorielle n'est pas automatiquement meilleure pour chaque corpus.

## Objectifs

À la fin de cette partie, vous devriez pouvoir :

- expliquer le rôle d'un embedding et d'une mesure de similarité ;
- distinguer keyword search et vector search, et préciser leurs limites ;
- construire une recherche vectorielle en mémoire puis avec un index persistant ;
- intégrer cette recherche au RAG existant ;
- comparer les méthodes sur des requêtes représentatives avant de choisir.

## Dataset du parcours

Vous devez avoir terminé le [parcours RAG 3.1](../3.1-rag/README.md) et disposer de `ingest.py`, qui charge les fiches documentaires, et de `rag_helper.py`. Les exercices de cette partie portent sur les fiches du dépôt `elomedah/ia`, filtrées avec `repository == "ia"`.

```python
from ingest import load_faq_data

documents = [
    doc for doc in load_faq_data()
    if doc["repository"] == "ia"
]
if not documents:
    raise ValueError("Aucune fiche trouvée pour le dépôt ia.")

print(f"{len(documents)} fiches documentaires chargées.")
print("Champs disponibles :", sorted(documents[0]))
```

Les fiches comprennent notamment les champs `question`, `answer`, `section` et `link`. Conservez leurs identifiants et leurs liens dans les résultats : l'objectif est de comparer le retrieval tout en gardant la provenance des documents.

## Questions d'expérience

Utilisez d'abord une question déjà explorée dans le cours comme **baseline** :

```python
query_exact = "Où apprendre à suivre mes expériences avec MLflow ?"
```

Puis comparez avec des formulations dont les mots diffèrent, sans modifier les documents :

```python
queries = [
    query_exact,
    "Comment retrouver les ressources sur le suivi des expériences ?",
    "Where can I learn experiment tracking?",
    "Où trouver les ressources consacrées à Docker ?",
]
```

Ces formulations servent à tester les méthodes ; elles ne garantissent pas qu'une fiche correspondante existe ni qu'elle sera retrouvée. Vérifiez le contenu et le lien des résultats dans votre base. Une paraphrase utile pour l'expérience est celle dont vous pouvez identifier à l'avance le document pertinent et juger si le classement le retrouve.

## Prérequis et organisation

Vous devez avoir terminé le [parcours RAG 3.1](../3.1-rag/README.md), disposer de `ingest.py` et de `rag_helper.py`, et pouvoir exécuter la recherche lexicale sur les fiches du dépôt `elomedah/ia`.

Nous allons construire nous-mêmes chaque étape sur ce cas d’usage : préparer les textes, calculer leurs embeddings, rechercher les documents pertinents et intégrer les résultats au RAG. Les supports ci-dessous vous guident pour créer vos scripts et notebooks dans un dossier de projet dédié, à partir de notre base documentaire et de nos questions de test.

Utilisez un environnement Python dédié à cette partie pour installer les dépendances nécessaires aux différentes étapes. Conservez les mêmes documents, identifiants et requêtes pour comparer les résultats avec le RAG lexical de la partie 3.1.

## Parcours des leçons

1. [Introduction à la recherche vectorielle](3.3.1-intro.md) : comparer la recherche lexicale et la recherche sémantique sur nos questions de test.
2. **Embeddings**, en deux parties :

   - [3.3.2.1 - Calculer et comparer des embeddings](3.3.2.1-embeddings.md) : utiliser `encode()` puis `.dot()` sur des phrases simples.
   - [3.3.2.2 - Rappels mathématiques](3.3.2.2-rappels-mathematiques.md) : expliquer la dimension, la norme, la normalisation, le produit scalaire, le cosinus et la comparaison de toutes les phrases.

3. [Vectoriser notre base documentaire](3.3.3-embeddings-dataset.md) : préparer les champs `question` et `answer`, calculer les embeddings et conserver les métadonnées des fiches.
4. [Recherche vectorielle avec NumPy](3.3.4-vector-search.md) : calculer les similarités et retourner les fiches les plus proches d’une question.
5. [Recherche en mémoire avec minsearch](3.3.5-minsearch-vector.md) : indexer nos vecteurs et comparer les résultats avec notre recherche NumPy.
6. [Intégration au RAG](3.3.6-rag-vector.md) : utiliser les fiches retrouvées pour construire le contexte de réponse, en conservant leurs liens sources.
7. [Index persistant avec sqlitesearch](3.3.7-sqlitesearch-vector.md) : enregistrer les vecteurs et leurs métadonnées, puis relancer une recherche sans recalculer les embeddings.
8. [Index avec PostgreSQL et pgvector](3.3.8-pgvector.md) : stocker et interroger les vecteurs de notre corpus dans une base de données.
9. [Embeddings avec ONNX Runtime](3.3.9-onnx-embedder.md) : étape facultative pour expérimenter une autre option d’exécution sur nos documents.
10. [Bilan de la recherche vectorielle](3.3.10-next-steps.md) : reprendre les notions apprises, résumer le RAG construit et situer les outils utilisés, puis découvrir les suites possibles.

Suivez les supports dans l'ordre : les étapes 1 à 6 utilisent le même notebook, puis les étapes de persistance séparent ingestion et interrogation. Chaque étape propose du code à exécuter et des résultats à comparer à la baseline lexicale.

## Fil conducteur

Pour chaque question, lancez la recherche lexicale puis la recherche vectorielle sur les mêmes documents. Comparez les identifiants et les liens retrouvés, leur pertinence, la position du document attendu dans le top-k, ainsi que le temps et les ressources nécessaires. Une liste non vide ou un score élevé ne suffit pas à démontrer qu'une recherche est bonne.

Gardez le RAG lexical comme baseline. Ajoutez les embeddings si vos exemples montrent des échecs de retrieval attribuables aux différences de formulation, puis étudiez une approche hybride si les signaux lexical et sémantique sont tous deux utiles. Consignez les requêtes et les fiches attendues afin que la comparaison soit reproductible ; une évaluation ultérieure permettra de mesurer les changements sur un ensemble de questions plus large.

[Précédent : Situer les frameworks](../3.2-agents/3.2.6-frameworks.md) | [Retour au module](../README.md)
