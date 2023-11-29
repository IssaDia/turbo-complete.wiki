## Définition du Problème et Aperçu

**Objectif du Système :**
L'objectif est de rationaliser le processus de création d'annonces de produits sur les plateformes de commerce électronique. Ce projet vise à alléger la tâche fastidieuse de la rédaction de descriptions de produits, qui peut être une tâche fastidieuse pour les utilisateurs, affectant finalement la rétention des utilisateurs.

Le but du système est de générer des annonces convaincantes basées sur des images d'entrée, en utilisant des techniques d'intelligence artificielle (IA) et de génération de langage naturel (NLG). Il analysera une image, interprétera le contexte et générera une description écrite adaptée à la publicité.

**Utilisation et Impact :**
La solution cible les entreprises et les organisations qui souhaitent aider leurs utilisateurs à créer rapidement des annonces efficaces. L'impact pourrait être significatif, augmentant potentiellement la fréquence des annonces ou des mises à jour de profil sur leurs plates-formes et, par conséquent, stimulant les revenus et les ventes.

**Solution Actuelle :**
Des outils existants tels que Jasper ou ChatGPT permettent aux utilisateurs de créer des descriptions de produits en fonction de mots-clés. Cependant, ces solutions ne sont pas intégrées de manière transparente dans des applications axées sur la publicité ou les mises à jour de profil.

**Paradigme d'Apprentissage :**
Ce problème s'inscrit dans le cadre de l'apprentissage supervisé. Le système sera formé sur un ensemble de données étiquetées d'images et de leurs mots-clés ou descriptions correspondants. Les réseaux neuronaux convolutionnels (CNN) géreront l'analyse d'image, tandis que les réseaux neuronaux récurrents (RNN) seront utilisés pour la génération de langage naturel.

**Métriques de Performance :**
Les métriques d'évaluation comprennent l'engagement publicitaire, la cohérence et la naturalité du contenu généré, la pertinence de l'image, la créativité et l'absence de contenu générique. Ces métriques sont alignées sur l'objectif commercial d'améliorer l'engagement et l'intérêt des utilisateurs.

**Hypothèses :**
Les hypothèses comprennent une relation authentique entre l'image et le contenu généré, suffisamment d'informations dans l'image pour un contenu significatif, la pertinence de l'image pour le contexte spécifique et l'adéquation du langage pour le public cible.

**Solution Manuelle :**
Résoudre manuellement le problème implique de déterminer la catégorie de l'image, d'associer des mots pertinents, de considérer le style d'écriture pour le public cible et de créer une publicité engageante et sans erreur.

**Exigences en Matière de Données :**
Un ensemble de données diversifié d'images de haute qualité, comprenant des informations sur le produit, des détails sur le public cible et des informations sur la stratégie publicitaire. De plus, différents types de langage pour des annonces variées sont nécessaires.

**Fonctionnalités Pertinentes dans les Données :**
Fonctionnalités visuelles (couleurs, objets, composition), informations sur le produit, informations sur le public cible, informations sur la stratégie publicitaire et langage/style d'écriture.

**Méthodes de Vérification :**
Vérification humaine, tests A/B par rapport aux annonces rédigées manuellement, métriques de performance (engagement, taux de conversion) et surveillance continue.

**Implications Futures :**
Le système nécessite une interface pour la soumission d'images/mots-clés et l'affichage de descriptions générées.

## Récupération des Données

### Liste des Données Nécessaires

**1. Données d'Images :**
   - Diversité : Large couverture de sujets, de scènes et de contextes pertinents pour l'application prévue de l'outil de génération de descriptions.
   - Taille : Un ensemble de données plus grand conduit généralement à de meilleures performances du modèle.
   - Résolution : Équilibre entre les détails et les exigences computationnelles.

**2. Récupération de Descriptions :**
   - Exemples : Récupérer des phrases descriptives d'un ensemble de données pour les utiliser comme exemp

les lors de la construction de descriptions finales.

## Recherche et Documentation sur l'Obtention des Données

**1. Images :**
   - Utilisation de ResNet50 : Modèle AI avancé pour le traitement et la compréhension efficaces des images.
   - Taille moyenne des images : 500 Ko
   - Nombre d'images : 10 000
   - Taille totale des images : 5 000 000 Ko (ou 4,77 Go)

**2. Descriptions :**
   - Utilisation de l'API eBay : Pour obtenir un ensemble de données de descriptions.
   - Utilisation de la bibliothèque `ebay_rest` pour extraire les informations nécessaires de l'API eBay.

## Vérification des Obligations Légales

Consulter l'**ACCORD DE LICENCE DE L'API** [ici](https://developer.ebay.com/join/api-license-agreement).

## Création d'un Espace de Travail

Organisation stratégique du projet en trois référentiels distincts :

1. **Référentiel Frontend :**
   - Interface utilisateur et application globale.
   - Composants frontend, interactions utilisateur et interface d'interaction.

   [Référentiel Frontend](https://github.com/IssaDia/turbo-complete-app)

2. **Référentiel Algorithmique :**
   - Logique centrale et capacités de traitement.
   - Analyse d'images et génération de résultats significatifs.

   [Référentiel Algorithmique](https://github.com/IssaDia/turbo-complete-algo)

3. **Référentiel Récupération et Stockage de Données :**
   - Récupération de données à partir d'API externes.
   - Gestion du stockage des données traitées.

   [Référentiel Données](https://github.com/IssaDia/turbo_complete-data)

Cette structure en trois référentiels offre une organisation claire du code, facilite la collaboration et permet une mise à jour ou une modification indépendante de chaque composant.

## Récupération des Données

Méthode utilisée pour obtenir des descriptions de l'API eBay :

```python
def insert_description(self, keyword, num_elements):
    ebay_api_client = EBAY_REST_PROVIDER()
    fetch_descriptions = GET_DESCRIPTIONS_USE_CASE(ebay_api_client)

    try:
        existing_descriptions = self.get_descriptions(keyword, num_elements)

        if existing_descriptions:
            return existing_descriptions

        descriptions = fetch_descriptions.execute(keyword, num_elements)
        client = self._mongodb_client._client
        db = client.turbo
        collection = db.description

        description_documents = [
            {
                "id": description.description_id,
                "category": description.description_category,
                "text": description.description_text,
                "keyword": description.description_keyword
            }
            for description in descriptions
        ]

        collection.insert_many(description_documents, ordered=True, bypass_document_validation=False, session=None)

    except Exception as e:
        print(f"An error occurred while inserting descriptions: {e}")
```

## Conversion des Données dans un Format Manipulable

Les descriptions sont stockées dans une base de données MongoDB avec le format :

```python
class Description():
    def __init__(self, description_id, description_category, description_text):
        self.description_id = description_id
        self.description_category = description_category
        self.description_text = description_text
```

Les données sensibles sont supprimées à l'aide de la méthode `strip_email_phone`.

```python
def strip_email_phone(text : str):
    return  re.sub(r'\S+@\S+|\b(?:\+\d{1,2}\s?)?\(?\d{1,4}\)?[-.\s]?\d{1,5}[-.\s]?\d{1,6}\b', '', text)
```

Cet aperçu offre une compréhension complète du projet, couvrant la définition du problème, la récupération et le stockage des données, les considérations légales et l'organisation de l'espace de travail.