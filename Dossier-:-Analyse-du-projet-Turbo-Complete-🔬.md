# I. Cadrer le problème et avoir une vue d'ensemble.

**_Quel est l'objectif du système que vous construisez?_**

L'objectif est de faciliter la rédaction d'une annonce sur les applications de commerce électronique. Cette tâche peut être ennuyeuse pour certains utilisateurs et entraîner une perte de rétention.

Le but est de générer une annonce basée sur une image d'entrée représentant un produit, en utilisant des techniques d'intelligence artificielle (IA) et de génération de langage naturel (NLG).

Mon système sera capable d'analyser une image, de comprendre le contexte, puis de générer une description écrite adaptée à une annonce.

L'objectif ultime est d'aider les gens à créer des publicités ou des profils engageants et persuasifs qui captivent l'attention du public cible.

_**Comment votre solution sera-t-elle utilisée, et quel impact aura-t-elle?**_

La solution peut être utilisée par des entreprises et des organisations qui veulent aider leurs utilisateurs à créer des annonces efficaces et rapides. Cela pourrait avoir un impact significatif sur le nombre d'annonces ou de profils mis à jour sur leur plateforme. Ainsi, cela pourrait potentiellement contribuer à augmenter les revenus et les ventes pour ces entreprises.

Voici l'algorithme que j'ai en tête :

![image](https://github.com/IssaDia/turbo-complete/assets/44264590/79752f2e-0bd8-403e-9f18-5cb2251f7fee)

_**Quelle est la solution actuelle à ce problème (le cas échéant), et à quel point fonctionne-t-elle?**_

Actuellement, les gens peuvent utiliser des outils tels que Jasper ou ChatGPT pour créer des descriptions de produits basées sur des mots-clés, mais ce ne sont pas des solutions intégrées dans des applications e-commerce.

_**Comment pouvez-vous formuler ce problème en termes d'apprentissage supervisé, non supervisé ou par renforcement?**_

Ce problème peut être formulé en termes d'apprentissage supervisé, où le modéle reçoit une image en input et reconnaît le produit présent sur l'image à l'aide d'un dataset d'images.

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

* Vérifier l'image pour déterminer sa catégorie, puis réfléchir à des mots associés à l'image.

* Penser au style d'écriture en fonction du public ciblé.

* Rédiger une annonce en utilisant tous les éléments des étapes précédentes. Rendre l'annonce assez bonne pour capturer l'attention et l'intérêt du spectateur.

* Examiner les erreurs pour détecter d'éventuelles fautes de grammaire.

_**Quel type de données avez-vous besoin, et combien en faut-il?**_

J'ai besoin d'un ensemble de données d'images vaste et diversifié pour entraîner mon modèle. L'ensemble de données devrait être représentatif du type d'images qui seront soumises.

Les images de l'ensemble de données doivent être de haute qualité et avoir suffisamment de complexité pour garantir que le système peut traiter efficacement une gamme d'images.

Dans l'idéal j'aurais aussi besoin de différents types d'annonces en termes de langage ou alors avoir accés à un panel de descriptions déja utilisé par le client afin de générer une annonce qui correspond au style pratiqué dans son e-commerce.

La quantité de données dépendra de la complexité du système et de leur qualité. Pour le moment, ce projet représente un POC (proof of concept) donc cette problématique sera à suivre trés attentivement si la décision de poursivre le projet se confirme.

Idéalement, nous utiliserons une très grande quantité de données pour que ce système ait les meilleures performances possibles.

Cependant, une grande quantité de données pourrait poser des défis en termes de traitement et d'entraînement car il y a un regard à porter au niveau de la performance et il faudra s'assurer que les données utilisées ne faussent pas les résultats. Cette réflexion concerne principalement la reconnaissance d'image.

_**Quelles sont les caractéristiques pertinentes des données qui vous aideront à résoudre le problème?**_

* Caractéristiques visuelles : telles que les couleurs, les objets et la composition de l'image.

* Informations sur le produit : Comprend des informations sur le produit telles que ses caractéristiques, ses avantages,...

* Informations sur le public cible : comme les intérêts, les données démographiques, les budgets, les préférences.

* Informations sur la stratégie publicitaire : Objectif de l'annonce, le ton...

* Langue et style d'écriture : Cela peut garantir que l'annonce générée est appropriée pour le public cible.

_**Comment vérifierez-vous que votre solution fonctionne?**_

* Vérification humaine : Nous pouvons faire en sorte qu'une personne examine si l'annonce générée est cohérente et nous fournisse des commentaires sur la qualité, la pertinence, ...

* Test A/B : Comparer une annonce rédigée manuellement et une annonce générée par l'IA. Peut aider à vérifier que notre système est performant.

* Métriques de performance : Vérifier l'engagement, les taux de conversion pour les entreprises qui utilisent notre système.

* Surveillance continue : Vérifier les performances au fil du temps pour s'assurer qu'elles restent efficaces et pertinentes.

_**Quelles sont les implications de votre solution pour les développements futurs?**_

Ma solution nécessite une interface pour gérer la soumission d'une image/de mots-clés et afficher la description du produit ou doit pouvoir être intégrée à l'interface qui permet à un utilisateur de créer une nouvelle annonce.

# II. Obtenir les données

## Listez les données dont j'ai besoin

Pour développer un outil efficace de génération d'annonces, il est essentiel de définir et de collecter soigneusement les données nécessaires. Le succès du modèle d'apprentissage automatique et la qualité des annonces générées dépendent fortement de la qualité et de la diversité des données utilisées pour la reconnaissance d'une image et la génération d'une annonce en langage naturel.

1. Données d'images

Le choix d'un ensemble de données d'images de haute qualité est crucial pour la formation du modèle. Je dois tenir compte des facteurs suivants lors du choix de mon ensemble de données d'images :

Diversité : S'assurer que l'ensemble de données couvre une large gamme de sujets, de scènes et de contextes pertinents pour notre solution.

Taille : Un ensemble de données plus important conduit souvent à de meilleures performances du modèle. Je dois viser un nombre substantiel d'images pour couvrir divers scénarios sans tomber dans le piége d'utiliser un nombre superflu d'images qui pourrait causer un surentraînement du modéle.

Résolution : Des images de résolution plus élevée fournissent généralement plus de détails, mais il est important de trouver un équilibre pour éviter des exigences computationnelles excessives.

De nombreux tests et ajustements sont à prévoir si ce sujet dépasse le stade du POC.

2. Récupération de descriptions

Collecter des exemples : Récupérer des descriptions de produits cohérentes à partir d'un ensemble de données pour les utiliser comme exemples pour la construction d'une annonce finale. Ces phrases peuvent servir de modèles ou de points de référence pendant le processus de génération. A ce stade, j'estime qu'une centaine de descriptions peut être suffisante. Je dois également m'assurer qu'elles sont assez diversifiées.

# III. Trouver et documenter où je peux obtenir les données

1. Images

J'ai choisi d'utiliser un modéle de type ResNet50/MobileNetV2 pour l'analyse d'image. Ce sont des modèles avancés d'intelligence artificielle (IA) conçu pour le traitement et la compréhension efficaces des images. Développé par Microsoft/Google, ils abordent la tâche d'exécution d'algorithmes complexes de reconnaissance d'image sur des appareils ayant des capacités computationnelles limitées, tels que les téléphones mobiles et autres dispositifs périphériques.

2. Description

Pour cette preuve de concept, j'ai choisi d'utiliser [l'API eBay](https://developer.ebay.com/) pour obtenir l'ensemble de données d'annonces dont j'ai besoin pour construire mon outil. Avec leur API, vous pouvez récupérer facilement de nombreuses données à partir d'annonces existantes sur leur application. Il vous suffit de créer un compte sur le programme des développeurs eBay et de vous connecter à leur API via une clé personnelle.

Pour récupérer techniquement les données, j'utiliserai la bibliothèque [ebay_rest](https://github.com/matecsaj/ebay_rest), qui inclut des utilitaires pour m'aider à extraire les informations nécessaires de l'API eBay.

Evidemment, cette façon de procéder sera à adapter selon le client. Nous espérons avoir accès aux annonces de l'entreprise ciblée afin de pouvoir générer des annonces qui correspondent aux besoins métiers.

# IV. Vérifier combien d'espace les données prendront (données approximatives estimées en amont)

## Images

Taille moyenne de l'image : 500 Ko
Nombre d'images : 10 000

## Description

Taille moyenne de la description : 200 caractères (environ 400 octets)
Nombre de descriptions : 100

## Calculs

Taille totale de l'image : 500 Ko * 10 000 = 5 000 000 Ko (ou 4,77 Go)
Taille totale de la description : 400 octets * 100 = 40000 octets (soit 0.0381  Mo)

# V. Vérifier les obligations légales, obtenir l'autorisation nécessaire si nécessaire.

1. Images

Les dataset d'images étant fournies par des modéles existants et spécifiques, nous sommes pour le moment obligés de faire confiance sur le fait que ces modèles utilisent des images pour lesquels ils ont l'autorisation de manipuler. 

2. Annonces

Pour cette preuve de concept, j'ai utilisé l'API d'Ebay pour récupérer des annonces mais le développement de l'application sera lié aux besoins des clients et de leur particularité.

Voici néanmoins [L'ACCORD DE LICENCE DE L'API d'Ebay](https://developer.ebay.com/join/api-license-agreement).

# VI. Vérifier combien de place la data va occuper

La place de la data dépendra forcément des modéles utilisés et du nombre d'annonces à analyser par le LLM.
En ce qui concerne les images, à titre d'exemple, le modéle Resnet50 occupe moins de 100MB. Pour ce qui est des annonces, un set de 150 annonces stockés sur MongoDB représente 212KB.

# VII. Obtenir les autorisations d'accès (informatique)

Les modéles utilisés dans la preuve de concept sont open source et ne nécessite pas d'autorisation particuliére. L'utilisation de l'API d'Ebay est aussi libre d'accés et ne nécessite qu'une création d'un compte sur la plateforme dédiée.

# VIII. Créer un espace de travail

J'ai organisé stratégiquement mon projet en trois dépôts distincts, chacun servant un but spécifique pour améliorer la modularité, la maintenabilité et la collaboration :

- Dépôt Frontend :

Ce dépôt se concentre sur l'interface utilisateur et l'application globale. Il comprend les composants frontend, les interactions utilisateur et l'interface à travers laquelle les utilisateurs interagissent avec le système. L'intêret principal de cette interface, dans le cadre de ce POC,  a pour but de pouvoir tester la solution. Une stratégie est à prévoir pour le futur de la solution et proposer la meilleure interface possible pour qu'un utilisateur puisse générer une annonce.

[https://github.com/IssaDia/turbo-complete-app](https://github.com/IssaDia/turbo-complete-app)

- Dépôt de l'algorithme :

Ce dépôt est dédié à l'hébérgement de l'algorithme d'analyse d'image et la génération d'une annonce. Ici, la logique de base et le traitement des données sont concernés. Le temps alloué à ce POC étant assez restreint, fait que des améliorations seraient nécessaires afin de séparer le code d'une meilleure façon. Une stratégie bien étudiée devra être mis en oeuvre si la solution est amenée à poursuivre son chemin. L'architecture et la séparation du code sont des éléments cruciaux qui permettront de pouvoir agir sur ce pan hautement crucial dans ce projet.

[https://github.com/IssaDia/turbo-complete-algo](https://github.com/IssaDia/turbo-complete-algo)

Dépôt de Récupération et de Stockage des Données :

Le troisième dépôt gère la récupération et le stockage des données. Il interagit avec des API externes ou des sources pour récupérer les données nécessaires. Dans le cadre de ce POC, il a permis de mettre en place un pipeline permettant de récupérer un dataset d'annonces. De plus, il gère le stockage des données traitées, assurant un référentiel de données centralisé et organisé.

[https://github.com/IssaDia/turbo_complete-data](https://github.com/IssaDia/turbo_complete-data)

Cette structure de trois dépôts offre plusieurs avantages, notamment une organisation de code plus claire, une collaboration plus facile entre les membres de l'équipe et la flexibilité pour mettre à jour ou modifier chaque composant indépendamment. Elle facilite également l'utilisation de systèmes de contrôle de version et d'intégration continue, simplifiant les processus de développement et de déploiement.

Vous pouvez accéder à une documentation spécifique pour chaque projet sur leur dépôt GitHub respectif. Nous sommes ouverts à des contributeurs qui pourraient donner de la plus value à ce POC ;-)

# IX. Récupérer les données

Dans le cadre de ce POC, voici les étapes que j'ai suivi afin de récupérer des annonces exploitables à transmettre au LLM. Aprés la récupération d'une clé spécifique, de l'installation de la librairie ebay_rest et sa configuration, voici la méthode que j'utilise pour obtenir des annonces depuis l'API EBAY :

```python
 def insert_description(self, keyword, num_elements):

# Étape 1 : Créer une instance du client API REST eBay
        ebay_api_client = EBAY_REST_PROVIDER()

# Étape 2 : Récupérer les descriptions en utilisant un cas d'utilisation spécifique

        fetch_descriptions = GET_DESCRIPTIONS_USE_CASE(ebay_api_client)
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

Pour le moment et en attente d'une stratégie plus élaborée, cette récupération est effectuée chaque fois qu'une image est postée et qu'un mot correspondant à l'image est déterminé.

A noter que certains principes de la clean architecture ne sont pas encore appliqués et seront nécessaires pour des scripts de ce genre. Le principe de single responsability serait à appliquer pour une meilleure lisibilité et maintenabilité.

# Convertir les données dans un format que je peux manipuler facilement (sans les changer)

Au début, j'ai choisi de construire un fichier CSV avec toutes mes descriptions et de le passer à l'algorithme directement après le nettoyage, mais après réflexion, j'ai préféré les stocker dans une base de données et récupérer les données en utilisant une API.

Le format d'une description dans la base de données a cette structure :

```python
class Description():
    def __init__(self, description_id, description_category, description_text):
        self.description_id = description_id
        self.description_category = description_category
        self.description_text = description_text
```

Ainsi, j'obtiens toutes ces données spécifiques de l'API eBay. Ces données sont ensuite transmises sous format JSON au script en charge de la génération d'une annonce par le modèle LLM.

# X. S'assurer que les données sensibles sont supprimées ou protégées (anonymisées).

Le cas des annonces

Pour m'assurer que des données personnelles ne sont pas utilisée dans le cadre de notre projet , j'ai créé une méthode qui supprime l'e-mail et le téléphone du texte des annonces reçues depuis l'API d'Ebay dans le cadre de ce POC :

```python
def strip_email_phone(text: str):
    return re.sub(r'\S+@\S+|\b(?:\+\d{1,2}\s?)?\(?\d{1,4}\)?[-.\s]?\d{1,5}[-.\s]?\d{1,6}\b', '', text)
```

Cela garantit que les adresses e-mail et les numéros de téléphone sont supprimés du texte. Un nettoyage plus poussé sera sans doute nécessaire pour les versions suivantes de la solution afin d'être dans les clous en terme de respect des données personnelles mais aussi pour nourrir notre LLM de la manière la plus efficace avec des annonces de qualité.

Une grande question sera à se poser si la solution est mise sur le marché. Que faire des données qui ont servies à générer une annonce et qui sont stockées sur nos bases de données. Cette question mérite réflexion et sera sans doute au centre des négociations avec les futurs clients.

# XI. Vérifier la taille et le type de la data (time series, sample, géographiques etc.)

La question des annonces : 

La preuve de concept ne repose pas encore sur un dataset d'annonces formaté. Cette question devra être soulevée afin de déterminer ce qui constitue une annonce qui mérite d'être transmise au LLM afin de garantir un output de qualité. Pour le moment nous exploitons des annonces sous forme de texte et sans taille particuliére.

La question des images : 

A l'heure actuelle, utilisant un modéle nous permettant la reconnaissance d'un élément à partir d'une image qui a été élaboré par des géants tels que Google et Facebook, nous n'avons pas la main sur le type d'images fournies dans le dataset.

# XII. Préparer la data

## Préservation des données d'origine

Dans le pipeline mis en place dans cette preuve de concept, les descriptions sont stockées dans une base de données sur MONGO CLOUD aprés avoir été récuperées depuis l'API d'Ebay. Ceci permet de pouvoir récupérer une copie et de les manipuler si nécessaire. La stratégie sera peut être à revoir selon l'évolution de la solution.

## Répétabilité et reproductibilité

Le stockage de ces données ainsi que leur récupération par le biais d'une API que nous avons mis en place permet d'être accessible facilement pour un contributeur afin d'effectuer des modifications sur celles-ci.

## Sécurité des données

Stocker les données sur MongoDB offre une certaine sécurité car c'est un service en ligne qui a fait ses preuves et qui permet à ses utilisateurs de bénéficier d'un contrôle d'accés sécurisé avec des systémes d'authentification solides. Ce genre de service permet aussi de bénéficier des derniéres mises à jour en terme de sécurité.

## Travailler avec des fonctions

Réutilisabilité

Comme spécifier précédemment, le code de cette preuve de concept doit être amelioré. Certaines fonctions utilisées actuellement ne respectent pas les bases de la clean architecture et certains principes SOLID. Un dossier comprenant les fonctions qui ont vocation a être utilisé plusieurs fois a quand même été mis en place.

Modularité

Les fonctions utilisées dans le projet doivent être découpées davantage afin de rendre le code plus lisible et aussi de permettre une meilleure testabilité de celles ci.

Évolutivité

Même si un travail supplémentaire est nécessaire, les fonctions principales utilisées dans le code sont découpées de façon à faciliter leur modification. Le principe Open/closed de SOLID doit être appliqué sur ce projet.

Testabilité

Le temps alloué à cette preuve de concept ne permettait pas de prendre en compte la notion de tests qui pourtant est primordiale. Des tests unitaires doivent être mis en place dans les prochaines versions afin de garantir une cohérence au niveau des données partagées et de la bonne mise en oeuvre des différentes API.

Collaboration

Trois dépôts Github avec une documentation permet la venue de collaborateurs sur le projet d'une maniére simple. Un Kanban Github a aussi été mis en place et doit être alimenté par les nouvelles fonctionnalités ou améliorations à mettre en place.

Documentation

Peu de commentaires sont écrits dans le code. La philosophie adoptée étant de produire du code assez explicite pour s'en passer. (cf Clean code de R.Martin) 

## Data cleaning

Traitement des valeurs manquantes

Cette question n'est pas d'actualité sur la preuve de concept mais pourrait devenir une problématique à prendre en compte si le projet poursuit sa route. Néanmoins nous confirmons que  l'utilisation d'un modéle de reconnaissance d'image garantit un dataset légitime et l'API d'Ebay est basé sur des annonces déja existantes.

Nettoyage des erreurs de saisie

Les annonces récupérées nécessitent une attention particulière et un process pertinent devra être mis en place pour trier les annonces cohérentes. Une étape supplementaire devra surement être mis en place et une vérification faisant appel à l'IA est à étudier.

Gestion des doublons

Une étape supplémentaire devra être aussi mis en place dans le futur afin de s'assurer que les annonces sont uniques. Je pourrais mettre en place un script qui vérifie le contenu des descriptions et s'assure que chacune est unique avant de les stocker.

# XIII. Travail d'analyse entre deux modéles permettant l'analyse d'images : MobileNetV2 vs ResNet50

Lorsqu'il s'agit de modèles de réseaux neuronaux pour l'analyse d'images, MobileNetV2 et ResNet50 sont deux choix populaires, chacun apportant des avantages et des caractéristiques distincts. Cette comparaison examine les deux modèles sous différents angles pour aider à choisir celui qui convient le mieux à notre besoin spécifique.

### 1. **Architecture :**

- **MobileNetV2 :** MobileNetV2 a été spécialement conçu pour les applications mobiles et les dispositifs à ressources limitées. Son architecture utilise des blocs résiduels inversés et des couches de séparation de canal, permettant une performance efficace avec une faible consommation de ressources.

- **ResNet50 :** ResNet50, faisant partie de la famille des architectures ResNet, se distingue par l'utilisation de blocs résiduels. Ces blocs facilitent l'apprentissage en profondeur en évitant les problèmes de disparition des gradients. ResNet50 est plus profond que MobileNetV2, ce qui peut être bénéfique pour des tâches complexes.

### 2. **Précision :**

- **MobileNetV2 :** En raison de sa conception légère, MobileNetV2 peut être moins précis que des modèles plus lourds sur des tâches complexes. Cependant, il excelle dans la reconnaissance d'objets et les tâches de vision par ordinateur sur des dispositifs mobiles.

- **ResNet50 :** En général, ResNet50 tend à fournir une précision supérieure sur des ensembles de données complexes. Son architecture en profondeur permet d'apprendre des caractéristiques plus abstraites, ce qui peut être crucial pour certaines applications.

### 3. **Utilisation des Ressources :**

- **MobileNetV2 :** Avec son architecture légère, MobileNetV2 est idéal pour les applications mobiles et les environnements où les ressources, en particulier la puissance de calcul, sont limitées.

- **ResNet50 :** En raison de sa profondeur, ResNet50 nécessite généralement plus de ressources en termes de mémoire et de puissance de calcul. Il est bien adapté aux environnements où les ressources sont moins contraignantes.

### 4. **Taille du Modèle :**

- **MobileNetV2 :** La conception légère de MobileNetV2 se traduit par une taille de modèle plus petite, ce qui est crucial pour les applications mobiles où l'espace de stockage est limité.

- **ResNet50 :** En raison de sa profondeur et de sa complexité, ResNet50 a tendance à avoir une taille de modèle plus grande. Cela peut être un facteur limitant dans des contextes où l'espace de stockage est un problème.

### 5. **Applications Préférentielles :**

- **MobileNetV2 :** Privilégié pour les applications mobiles, la vision par ordinateur sur des dispositifs embarqués et tout scénario où les ressources sont limitées.

- **ResNet50 :** Excellente option pour des tâches complexes de vision par ordinateur, la reconnaissance d'images à haute résolution, et lorsque des performances optimales sont nécessaires sans trop de restrictions sur les ressources.


### Verdict
En conclusion, j'ai fait le choix de ResNet50 par rapport aux exigences spécifiques du projet, notamment en termes de précision, de ressources disponibles et de taille du modèle.En effet,  ResNet50 excelle dans des tâches complexes nécessitant une profondeur significative.

Voici la fonction que j'ai utilisé dans mon projet et qui utilise ResNet50 en tant que modéle pour la reconnaissance d'objet à partir d'une image.

```
from tensorflow.keras.applications import ResNet50
from tensorflow.keras.preprocessing import image
from tensorflow.keras.applications.resnet50 import preprocess_input, decode_predictions
from interfaces.image_analysis_interface import ImageUseCase
import numpy as np

# Utilisation de ResNet50 au lieu de MobileNetV2
model = ResNet50(weights='imagenet', input_shape=(224, 224, 3))

class TensorFlowImageUseCase(ImageUseCase):
    def analyze_image(self, image_path: str) -> str:
        # Traitements de l'image pour correspondre à la forme d'entrée attendue par ResNet50
        img = image.load_img(image_path, target_size=(224, 224))
        img_array = image.img_to_array(img)
        img_array = np.expand_dims(img_array, axis=0)
        img_array = preprocess_input(img_array)

        # Prédiction des probabilités pour chaque classe d'ImageNet
        predictions = model.predict(img_array)
        
        # Décodage des prédictions pour obtenir les trois meilleures classes prédites
        decoded_predictions = decode_predictions(predictions, top=3)[0]

        # Retourne une liste contenant le nom de la classe et la probabilité associée
        return [(label, prob) for (_, label, prob) in decoded_predictions]
```

# XIV. Choix du modéle LLM : Mistral vs LLama2

Sur un ensemble de données limité, Mistral affiche un score de 87,50 %, tandis que Llama 2 est à 50 % en terme d'efficacité. Mistral semble moins enclin à l'hallucination et à la censure excessive dans certains cas. Mistral semble le modéle à privilégier actuellement dans le projet qui nécessite de générer une annonce la plus pertinente par rapport aux annonces qui seront fourni au modéle.

source complémentaire : https://www.promptfoo.dev/docs/guides/mistral-vs-llama/


Voici mon utilisation de Mistral dans le projet : 

```
  def generate_description(self, descriptions_text, keyword):
        # Construction de la phrase d'entrée pour l'API OLLAMA en utilisant le texte fourni et le mot-clé
        prompt_input = f"As a seller on Amazon's e-commerce platform, you want to generate an irresistible product description for your {keyword[0]}. Craft a compelling and attractive description with a tone similar to the following product descriptions:\n\n{descriptions_text}"

        # Construction des données à envoyer à l'API OLLAMA
        ollama_data = {
             'model': "mistral",
            'prompt': prompt_input
        }
        # Envoi d'une requête POST à l'API OLLAMA avec les données spécifiées

        response = requests.post(OLLAMA_API_ENDPOINT, json=ollama_data,  headers={'Content-Type': 'application/json'})

        # Traitement des données renvoyées par l'API OLLAMA
        json_objects = [json.loads(obj) for obj in response.text.split('\n') if obj.strip() != ""]
        responses = [obj.get('response', '') for obj in json_objects]

        # Affichage des données renvoyées par l'API OLLAMA
        description_string = ' '.join(responses)

        return description_string
````

Cette fonction me permet d'établir un prompt personnalisé à partir du mot clé généré par la reconnaissance d'une image et du dataset des annonces récupérees depuis l'API d'Ebay et de retourner une annonce.

J'espére que vous avez pris du plaisir à vous plonger avec moi dans ce projet que j'ai trouvé trés intéressant et formateur.