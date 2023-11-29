Pour ce projet, j'ai établi une liste de contrôle basée sur le livre "Hands On Machine Learning with Scikit-Learn & Tensorflow" d'Aurélien Géron pour estimer la valeur du projet utilisant l'IA.

# Les 8 grandes étapes de cette liste de contrôle

## Cadrer le problème et avoir une vue d'ensemble.

**_Quel est l'objectif du système que vous construisez?_**

L'objectif est de faciliter la rédaction d'une annonce sur les applications de commerce électronique. Cette tâche peut être ennuyeuse pour certains utilisateurs et entraîner une perte de rétention.

Le but est de générer une publicité basée sur une image d'entrée, en utilisant des techniques d'intelligence artificielle (IA) et de génération de langage naturel (NLG).

Mon système sera capable d'analyser une image, de comprendre le contexte, puis de générer une description écrite adaptée à une annonce.

L'objectif ultime est d'aider les gens à créer des publicités ou des profils engageants et persuasifs qui captivent l'attention du public cible.

_**Comment votre solution sera-t-elle utilisée, et quel impact aura-t-elle?**_

La solution peut être utilisée par des entreprises et des organisations qui veulent aider leurs utilisateurs à créer des publicités efficaces et rapides. Cela pourrait avoir un impact significatif sur le nombre d'annonces ou de profils mis à jour sur leur plateforme. Ainsi, cela pourrait potentiellement contribuer à augmenter les revenus et les ventes pour ces entreprises.

Voici l'algorithme que j'ai en tête :

![image](https://github.com/IssaDia/turbo-complete/assets/44264590/79752f2e-0bd8-403e-9f18-5cb2251f7fee)

_**Quelle est la solution actuelle à ce problème (le cas échéant), et à quel point fonctionne-t-elle?**_

Actuellement, les gens peuvent utiliser des outils tels que Jasper ou ChatGPT pour créer des descriptions de produits basées sur des mots-clés, mais ce ne sont pas des solutions intégrées dans des applications liées aux publicités ou à la mise à jour des profils.

_**Comment pouvez-vous formuler ce problème en termes d'apprentissage supervisé, non supervisé ou par renforcement?**_

Ce problème peut être formulé en termes d'apprentissage supervisé, où le système est formé avec un ensemble de données étiquetées d'images et de leurs noms/mots-clés correspondants.

Une fois que l'ensemble de données est préparé, le système peut être formé en utilisant des algorithmes d'apprentissage supervisé tels que les réseaux neuronaux convolutionnels (CNN) pour l'analyse d'image et les réseaux neuronaux récurrents (RNN) pour la génération de langage naturel.

_**Quelle métrique de performance devriez-vous utiliser pour évaluer le succès de votre système?**_

Le succès de mon système peut être évalué à l'aide de plusieurs métriques de performance :

* Engagement publicitaire : Mesurer le nombre de publications ou de nouveaux profils déterminera s'il y a plus d'engagement en utilisant notre système.

* Cohérence et naturalité : Évaluer le contenu généré en le comparant à un ensemble de contenu généré par des humains.

* Pertinence de l'image : Mesurer la pertinence de la sortie en fonction de l'image fournie en entrée.

* Créativité : Mesurer la diversité et la créativité du contenu généré et éviter le contenu générique.

_**La métrique de performance est-elle alignée sur l'objectif commercial?**_

Ces métriques de performance sont alignées sur l'objectif commercial, car le but ultime est de générer du contenu qui améliore l'engagement et l'intérêt des utilisateurs.

_**Quelles hypothèses faites-vous sur le problème? Ces hypothèses sont-elles valides?**_

* Il doit exister une relation réelle entre l'image et le contenu généré.

* L'image doit contenir suffisamment d'informations pour générer un contenu significatif.

* L'image doit être pertinente dans le contexte spécifique.

* Le langage et le style d'écriture doivent être appropriés pour le public cible.

Toutes ces hypothèses semblent être valides car elles dépendent des performances du système.

_**Comment résoudriez-vous ce problème manuellement si vous deviez le faire?**_



Si je devais résoudre le problème manuellement, je devrais :

* Vérifier l'image pour déterminer sa catégorie, puis réfléchir aux mots associés à l'image.

* Penser au style d'écriture en fonction du public ciblé.

* Rédiger une annonce en utilisant tous les éléments des étapes précédentes. Rendre l'annonce assez bonne pour capturer l'attention et l'intérêt du spectateur.

* Examiner les erreurs pour détecter d'éventuelles fautes de grammaire.

_**Quel type de données avez-vous besoin, et combien en faut-il?**_

J'ai besoin d'un ensemble de données d'images vaste et diversifié pour entraîner mon modèle. L'ensemble de données devrait être représentatif du type d'images qui seront soumises.

Les images de l'ensemble de données doivent être de haute qualité et avoir suffisamment de complexité pour garantir que le système peut traiter efficacement une gamme d'images.

J'ai besoin de différents types d'annonces en termes de langage aussi.

La quantité de données dépendra de la complexité du système et de leur qualité.

Idéalement, nous utiliserons une très grande quantité de données pour que ce système ait les meilleures performances possibles.

Cependant, une grande quantité de données pourrait poser des défis en termes de traitement et d'entraînement.

_**Quelles sont les caractéristiques pertinentes des données qui vous aideront à résoudre le problème?**_

* Caractéristiques visuelles : telles que les couleurs, les objets et la composition de l'image.

* Informations sur le produit : Comprend des informations sur le produit telles que ses caractéristiques, ses avantages,...

* Informations sur le public cible : comme les intérêts, les données démographiques, les budgets, les préférences. Peut être utilisé pour des publicités plus adaptées.

* Informations sur la stratégie publicitaire : Objectif de la publicité, ton...

* Langue et style d'écriture : Cela peut garantir que l'annonce générée est appropriée pour le public cible.

_**Comment vérifierez-vous que votre solution fonctionne?**_

* Vérification humaine : Nous pouvons faire en sorte qu'une personne examine si l'annonce générée est cohérente et nous fournisse des commentaires sur la qualité, la pertinence, ...

* Test A/B : Comparer une annonce rédigée manuellement et une annonce générée par l'IA. Peut aider à vérifier que notre système est performant.

* Métriques de performance : Vérifier l'engagement, les taux de conversion pour les entreprises qui utilisent notre système.

* Surveillance continue : Vérifier les performances au fil du temps pour s'assurer qu'elles restent efficaces et pertinentes.

_**Quelles sont les implications de votre solution pour les développements futurs?**_

Ma solution nécessite une interface pour gérer la soumission d'une image/de mots-clés et afficher la description du produit.

## Obtenir les données

### Listez les données dont j'ai besoin

Pour développer un outil efficace de génération de descriptions, il est essentiel de définir et de collecter soigneusement les données nécessaires. Le succès du modèle d'apprentissage automatique et la qualité des descriptions générées dépendent fortement de la qualité et de la diversité des données utilisées pour la formation et les tests.

1. Données d'images

Le choix d'un ensemble de données d'images de haute qualité est crucial pour la formation du modèle. Je dois tenir compte des facteurs suivants lors du choix de mon ensemble de données d'images :

Diversité : Assurer que l'ensemble de données couvre une large gamme de sujets, de scènes et de contextes pertinents pour l'application prévue de l'outil de génération de descriptions.

Taille : Un ensemble de données plus important conduit souvent à de meilleures performances du modèle. Je dois viser un nombre substantiel d'images pour couvrir divers scénarios.

Résolution : Des images de résolution plus élevée fournissent généralement plus de détails, mais il est important de trouver un équilibre pour éviter des exigences computationnelles excessives.

2. Récupération de descriptions

Collecter des exemples : Récupérer des phrases descriptives à partir d'un ensemble de données pour les utiliser comme exemples pour la construction d'une description finale. Ces phrases peuvent servir de modèles ou de points de référence pendant le processus de génération. Une centaine de descriptions peut être suffisante. Je dois également m'assurer qu'elles sont assez diversifiées.

## Trouver et documenter où je peux obtenir les données

1. Images

J'ai choisi d'utiliser ResNet50 pour l'analyse d'image. ResNet50 est un modèle avancé d'intelligence artificielle (IA) conçu pour le traitement et la compréhension efficaces des images. Développé par Microsoft, il aborde la tâche d'exécution d'algorithmes complexes de reconnaissance d'image sur des appareils ayant des capacités computationnelles limitées, tels que les téléphones mobiles et autres dispositifs périphériques.

2. Description

J'ai choisi d'utiliser [l'API eBay](https://developer.ebay.com/) pour obtenir l'ensemble de données de descriptions dont j'ai besoin pour construire mon outil. Avec leur API, vous pouvez récupérer facilement de nombreuses données à partir d'annonces existantes sur leur application. Il vous suffit de créer un compte sur le programme des développeurs eBay et de vous connecter à leur API via une clé personnelle.

Pour récupérer techniquement les données, j'utiliserai la bibliothèque [ebay_rest](https://github.com/matecsaj/ebay_rest), qui inclut des utilitaires utiles pour m'aider à extraire les informations nécessaires de l'API eBay.

## Vérifier combien d'espace les données prendront

### Images

Taille moyenne de l'image : 500 Ko
Nombre d'images : 10 000

### Description

Taille moyenne de la description : 200 caractères (environ 400 octets)
Nombre de descriptions : 10 000

### Calculs :

Taille totale de l'image : 500 Ko * 10 000 = 5 000 000 Ko (ou 4,77 Go)
Taille totale de la description : 400 octets * 1 000 = 400 000 octets (ou 3,81 Mo)

## Vérifier les obligations légales, obtenir l'autorisation nécessaire si nécessaire.

## Vérifier les obligations légales, obtenir l'autorisation nécessaire si nécessaire.

Voici [L'ACCORD DE LICENCE DE L'API](https://developer.ebay.com/join/api-license-agreement).

## Créer un espace de travail

J'ai organisé stratégiquement mon projet en trois dépôts distincts, chacun servant un but spécifique pour améliorer la modularité, la maintenabilité et la collaboration :

- Dépôt Frontend :

Ce dépôt se concentre sur l'interface utilisateur et l'application globale. Il comprend les composants frontend, les interactions utilisateur et l'interface à travers laquelle les utilisateurs interagissent avec le système.
[https://github.com/IssaDia/turbo-complete-app](https://github.com/IssaDia/turbo-complete-app)

- Dépôt Algorithmique :

Le dépôt algorithmique est dédié au logement de l'algorithme d'analyse d'image. Ici, la logique de base et les capacités de traitement résident, assurant une séparation claire des préoccupations. Ce dépôt est responsable de l'analyse des images et de la génération de résultats significatifs.
[https://github.com/IssaDia/turbo-complete-algo](https://github.com/IssaDia/turbo-complete-algo)

Dépôt de Récupération et de Stockage des Données :

Le troisième dépôt gère la récupération et le stockage des données. Il interagit avec des API externes ou des sources pour récupérer les données nécessaires, telles que des images ou d'autres informations pertinentes. De plus, il gère le stockage des données traitées, assurant un référentiel de données centralisé et organisé.
[https://github.com/IssaDia/turbo_complete-data](https://github.com/IssaDia/turbo_complete-data)

Cette structure de trois dépôts offre plusieurs avantages, notamment une organisation de code plus claire, une collaboration plus facile entre les membres de l'équipe et la flexibilité pour mettre à jour ou modifier chaque composant indépendamment. Elle facilite également l'utilisation de systèmes de contrôle de version et d'intégration continue, simplifiant les processus de développement et de déploiement.

Vous pouvez accéder à une documentation spécifique pour chaque projet sur leur dépôt GitHub respectif.

## Récupérer les données

Voici la méthode que j'utilise pour obtenir des descriptions depuis l'API EBAY :

```python
 def insert_description(self, keyword, num_elements):

# Étape 1 : Créer une instance du client API REST eBay
        ebay_api_client = EBAY_REST_PROVIDER()

# Étape 2 : Récupérer les descriptions en utilisant un cas d'utilisation spécifique

        fetch_descriptions = GET_DESCRIPTIONS_USE_CASE(ebay_api_client)
        client = self._mongodb_client._client 
        try:

# Étape 3 : Vérifier si des descriptions existent déjà pour le mot-clé donné et le nombre d'éléments

            existing_descriptions = self.get_descriptions(keyword, num_elements)

# Étape 3a : Si des descriptions existent, les retourner sans en insérer de nouvelles
            if existing_descriptions:
                return existing_descriptions

 # Étape 4 : Si des descriptions n'existent pas, récupérer de nouvelles descriptions depuis l'API eBay
            descriptions = fetch_descriptions.execute(keyword, num_elements)

# Étape 5 : Se connecter à la base de données MongoDB
            client = self._mongodb_client._client
            db = client.turbo

# Étape 6 : Accéder à la collection 'description' dans la base de données 'turbo'
            collection = db.description

# Étape 7 : Préparer une liste de documents de description pour l'insertion
            description_documents = [
                {
                    "id": description.description_id,
                    "category": description.description_category,
                    "text": description.description_text,
                    "keyword": description.description_keyword
                }
                for description in descriptions
            ]

# Étape 8 : Insérer les documents de description dans la collection MongoDB
            collection.insert_many(description_documents, ordered=True, bypass_document_validation=False, session=None)
        except Exception as e:
# Étape 9 : Gérer toutes les exceptions qui pourraient survenir pendant le processus d'insertion
            print(f"Une erreur s'est produite lors de l'insertion des descriptions : {e}")
```

## Convertir les données dans un format que je peux manipuler facilement (sans les changer)

Au début, j'ai choisi de construire un fichier CSV avec toutes mes descriptions et de le passer à l'algorithme directement après le nettoyage, mais après réflexion, j'ai préféré les stocker dans une base de données et récupérer les données en utilisant une API.

Le format d'une description dans la base de données ressemble à ceci :

```python
class Description():
    def __init__(self, description_id, description_category, description_text):
        self.description_id = description_id
        self.description_category = description_category
        self.description_text = description_text
```

Ainsi, j'obtiens toutes ces données spécifiques de l'API eBay.

## Assurer que les données sensibles sont supprimées ou protégées (anonymisées).

Pour m'assurer que les données sensibles sont supprimées des descriptions que je reçois de l'API eBay, j'ai créé une méthode qui supprime l'e-mail et le téléphone du texte :

```python
def strip_email_phone(text: str):
    return re.sub(r'\S+@\S+|\b(?:\+\d{1,2}\s?)?\(?\d{1,4}\)?[-.\s]?\d{1,5}[-.\s]?\d{1,6}\b', '', text)
```

Cela garantit que les adresses e-mail et les numéros de téléphone sont supprimés du texte.