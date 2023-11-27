For this project I did a checklist based on the book Hands On Machine Learning with Scikit-Learn & tensorflow from Aurélien Géron to estimate if the project is valuable using IA.

# The 8 big steps of this checklist

## Frame the problem and look at the big picture.

**_What is the objective of the system you are building?_**

The objective is to facilitate the writing of an advert on E-commerce applications. This task can be annoying for certain users and make retention damage.

The goal is to generate an advertisement based on an input image, using artificial intelligence (AI) and natural language generation (NLG) techniques.

My system will be able to analyze an image, understand the context then generate a written description that is suitable to use for an advertisement.

The ultimate goal is to help people create engaging and persuasive advertisement or profiles that capture the attention of the target audience.

_**How will your solution be used, and what impact will it have?**_

The solution can be used by businesses and organizations that want to help their users to create efficient and quick advertisements. This could have a siginificant impact on the numbers of advertisements or profiles updated on their plateform. So it could potentially help to increased revenue and sales for these buisinesses.

Here's the algorithm I have in mind :

![image](https://github.com/IssaDia/turbo-complete/assets/44264590/79752f2e-0bd8-403e-9f18-5cb2251f7fee)

_**What is the current solution to this problem (if any), and how well does it work?**_

As for now people can use tools like Jasper or ChatGPT to make product description based on keywords but it is not build-in solutions in applications involving advertisements or updating profiles.

_**How can you frame this problem in terms of supervised, unsupervised, or reinforcement learning?**_

This problem can be framed in terms of supervised learning, where the system is trained with a labeled dataset of images and their corresponding name/keywords.

Once the dataset is prepared, the system can be trained using supervised learning algorythms like convolutionnal neural networks (CNN) for image analysis and recurrent neural networks(RNN) for natural language generation.

_**What performance metric should you use to evaluate the success of your system?**_

The success of my system can be evaluated using several performance metrics :

* Ad engagement : Measure the number of posts or new profiles will determine if there is more engagement using our system.

* Coherence and naturalness : Evaluate the generated content by comparing it to a set of generated content made by humans.

* Image revelance : Measure the revelance of the output based on the image passed on input.

* Creativity : Measure the diversity and the creativity of the generated content and avoid generic content.

_**Is the performance metric aligned with the business objective?**_

These perfomance metrics are aligned to the business objective as the ultimate goal is to generate content that improve user engagement and interest.

_**What assumptions are you making about the problem? Are these assumptions valid?**_

* It have to be a real relationship between the image and the content generated

* The image have to contain enough information to generate meaningful content.

* The image have to be revelant on the specific context.

* The language and writing style have to be appropriate for the target audience.

All these assumptions seems to be valid because it depends on the performance of the system

_**How would you solve this problem manually if you had to?**_

If I had to solve the problem manually I would have to :

* Check the image to determine their category then think about the words associated with the image.

* Think about the writing style based on the audience targeted.

* Write an ad using all the elements of the previous steps. Make the ad good enough to capture the attention and the interest of the viewer.

* Review the error to check for possible grammatical mistakes.

_**What kind of data do you need, and how much of it?**_

I need a large and diverse dataset of images to train my model. The dataset should be representative of the type of images that would be submit.

The images in the dataset should be high quality and have enough complexity to ensure the system can effectively handle a range of images.

I need different type of ads in terms of language too.

The amount of data will depend on the complexity of the system and the quality of them.

Ideally we will use a very large amount of data for this system to have the best performance we can.

However, a large amount of data could be challenging in termes of processing and training.

_**What are the relevant features in the data that will help you solve the problem?**_

* Visual features : like colors, objects and composition of the image.

* Product information : Includes information about the product such as its features, benefits,...

* Target audience information : like interests, demographics, budgets, preferences. Can be used for more fitting ads

* Ad strategy information : Goal of the ad, the tone ...

* Language and writing style : This can ensure that the generated ad is appropriate for the target audience.

_**How will you verify that your solution is working?**_

* Human verification : We can have a person to review that the generated ad is coherent and provide us with feedback on the quality, the revelance,...

* A/B testing : Compare an ad written manually and an ad generated by AI. Can help verify that our system is performant.

* Performance metrics : Check the engagement, the conversion rates for businesses that use our system.

* Continuous monitoring : Check the performance overtime to ensure that it remains effective and revelant.

_**What are the implications of your solution for future developments?**_

My solution needs an interface to handle the submission of an image/keywords and display the description of the product

## Retrieve the data

### List the data i need

In order to develop an effective description generation tool , it's essential to carefully define and collect the necessary data. The success of the machine learning model and the quality of generated descriptions heavily depend on the quality and diversity of the data used for training and testing.

1. Image Data

Selecting a high-quality image dataset is crucial for training the model. I have to consider the following factors when choosing my image dataset:

Diversity: Ensure that the dataset covers a wide range of subjects, scenes, and contexts relevant to the intended application of the description generation tool.

Size: A larger dataset often leads to better model performance. I have to aim to have a substantial number of images to capture various scenarios.

Resolution: Higher resolution images generally provide more details but it's important to strike a balance to avoid excessive computational requirements.

2. Description Retrieval

Collecting Examples: Retrieve descriptive sentences from a dataset to use as examples for building a final description. These sentences can serve as templates or reference points during the generation process. An hundred of descriptions can be good enough. I also need to make sure that they are diverse enough.

## Find and document where I can obtain the data

1. Images

I have chosen to leverage ResNet50 for image analysis. ResNet50 is an advanced artificial intelligence (AI) model crafted for effective processing and comprehension of images. Developed by Microsoft, it tackles the task of executing intricate image recognition algorithms on devices that may have constrained computational capabilities, such as mobile phones and other edge devices.

2. Description

I have chosen to use [Ebay API](https://developer.ebay.com/) to get the description dataset I need to build my tool. With their API you can retrieve a lot of data from existing ads on their application with ease. You just have to create an account on Ebay Developers Program and connect to their api via a personal key.

To technically fetch the data, I will be utilizing the [ebay_rest](https://github.com/matecsaj/ebay_rest) library, which includes helpful utilities to assist me in extracting the necessary information from the eBay API."


## Verify how much place data will have to take

### Images

Average Image Size: 500 KB
Number of Images: 10,000

### Description

Average Description Size: 200 characters (approx. 400 bytes)
Number of Descriptions: 10,000

### Calculations:

Total Image Size: 500 KB * 10,000 = 5,000,000 KB (or 4.77 GB)
Total Description Size: 400 bytes * 1,000 = 400,000 bytes (or 3.81 MB)


## Verify legal obligations, obtain necessary authorization if required.

Here's [API LICENSE AGREEMENT](https://developer.ebay.com/join/api-license-agreement)

## Create a workspace

I have strategically organized my project into three distinct repositories, each serving a specific purpose to enhance modularity, maintainability, and collaboration:

- Frontend Repository:

This repository focuses on the user interface and the overall application. It includes the frontend components, user interactions, and the interface through which users interact with the system.
https://github.com/IssaDia/turbo-complete-app


- Algorithm Repository:

The algorithm repository is dedicated to housing the image analysis algorithm. Here, the core logic and processing capabilities reside, ensuring a clean separation of concerns. This repository is responsible for analyzing the images and generating meaningful results.
https://github.com/IssaDia/turbo-complete-algo

Data Retrieval and Storage Repository:

The third repository handles data retrieval and storage. It interacts with external APIs or sources to fetch the necessary data, such as images or any other relevant information. Additionally, it manages the storage of processed data, ensuring a centralized and organized data repository.
https://github.com/IssaDia/turbo_complete-data

This three-repository structure provides several benefits, including clearer code organization, easier collaboration among team members, and the flexibility to update or modify each component independently. It also facilitates the use of version control systems and continuous integration, streamlining the development and deployment processes.

You can access to a specific documentation for each project on their github repo.

## Retrieve the data

Here's the method I use to get descriptions from EBAY API

```
 def insert_description(self, keyword, num_elements):

# Step 1: Create an instance of the eBay REST API client
        ebay_api_client = EBAY_REST_PROVIDER()

# Step 2: Fetch the descriptions using a specific use case

        fetch_descriptions = GET_DESCRIPTIONS_USE_CASE(ebay_api_client)
        client = self._mongodb_client._client 
        try:

# Step 3: Check if descriptions already exist for the given keyword and number of elements

            existing_descriptions = self.get_descriptions(keyword, num_elements)

# Step 3a: If descriptions exist, return them without inserting new ones
            if existing_descriptions:
                return existing_descriptions

 # Step 4: If descriptions don't exist, fetch new descriptions from the eBay API
            descriptions = fetch_descriptions.execute(keyword, num_elements)

# Step 5: Connect to the MongoDB database
            client = self._mongodb_client._client
            db = client.turbo

# Step 6: Access the 'description' collection in the 'turbo' database
            collection = db.description

# Step 7: Prepare a list of description documents for insertion
            description_documents = [
                {
                    "id": description.description_id,
                    "category": description.description_category,
                    "text": description.description_text,
                    "keyword": description.description_keyword
                }
                for description in descriptions
            ]

# Step 8: Insert the description documents into the MongoDB collection
            collection.insert_many(description_documents, ordered=True, bypass_document_validation=False, session=None)
        except Exception as e:
# Step 9: Handle any exceptions that may occur during the insertion process
            print(f"An error occurred while inserting descriptions: {e}")
```


## Convert the data in a format i can  manipulate easily(without changing it)

At first I chose to build a CSV with all my descriptions and pass it to the algorythm directly after cleaning it but after reflexion I rather store them in a database and retrieve data using an api.

The format of a description in the database looks like this:

```
class Description() :
    def __init__(self, description_id, description_category, description_text):
        self.description_id = description_id
        self.description_category = description_category
        self.description_text = description_text
```
So I get all these specific data from Ebay api

## Ensure that sensitive data is either removed or protected (anonymized).

To ensure that sensitive data are removed from the descriptions I receive from ebay api, I made a method that strip the email and phone from the text : 

```
def strip_email_phone(text : str):
    return  re.sub(r'\S+@\S+|\b(?:\+\d{1,2}\s?)?\(?\d{1,4}\)?[-.\s]?\d{1,5}[-.\s]?\d{1,6}\b', '', text)
```