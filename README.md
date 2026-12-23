# Diabetes Prediction

[Analysis notebook](diabetes_prediction.ipynb) · [Python script](diabetes_prediction.py) · [Dataset](health%20care%20diabetes_New.csv)

# Overview

In this project, the objective is to predict whether the person has Diabetes or not based on various features such as Pregnancies, Insulin Level, Age, BMI. The data set that has used in this project has taken from the kaggle . "This dataset is originally from the National Institute of Diabetes and Digestive and Kidney Diseases. The objective of the dataset is to diagnostically predict whether or not a patient has diabetes, based on certain diagnostic measurements included in the dataset. Used classification machine learning approaches.

# Motivation

The motivation was to experiment with end to end machine learning model " Diabetes is an increasingly growing health issue due to our inactive lifestyle. If it is detected in time then through proper medical treatment, adverse effects can be prevented. To help in early detection, technology can be used very reliably and efficiently. Using machine learning we have built a predictive model that can predict whether the patient is diabetes positive or not.". This is also sort of fun to work on a project like this which could be beneficial for the society.

# Data Summary & Column Description


**Pregnancies** =  'the condition or period of being pregnant.'

**Glucose**    = 'type of sugar in the blood and is the major source of energy for the body's cells.'

**BloodPressure** = 'the force of blood pushing against the walls of your arteries as your heart pumps blood through your body'

**SkinThickness** = 'Thick skin is thicker due to it containing an extra layer in the epidermis, called the stratum lucidum'

**Insulin** = 'a hormone produced in the pancreas by the islets of Langerhans, which regulates the amount of glucose in the blood. The lack of insulin causes a form of diabetes.'

**BMI**  = 'Body mass index (BMI) is a ratio of a person's weight in kilograms to the square of their height in meters.'

**DiabetesPedigreeFunction** = 'The 'DiabetesPedigreeFunction' is a function that scores the probability of diabetes based on family history, with a realistic range of 0.08 to 2.42'

**Age**. = 'The length of time that a person has lived'

**Outcome** = Diabetes, Yes or No




# Exploratory data analysis(EDA)

**BloodPressure Variable**

First we checked the distribution of data. data is normally distributed.

![download (2)](docs/images/blood-pressure.png)

**Insulin Variable**

Insulin variable distribution was right skewed upon checking found that there were a lot of 0 values. To make data normally disturbed used median method and replaced 0 with median of non zero values.

![download (3)](docs/images/insulin.png)


**Median** 

Replaced all rows with NA or 0 with Median. We also tried Mean but distribution was right skewed so found median more useful approach for our use case.


**Output variable**

Explored the output variable and seems data is balanced where 65% values are o(no diabetes)  and 35% values are 1(yes diabetes).


![download (4)](docs/images/outcome.png)



**Correlation Matrix**

Upon reviewing correlation matrix did not find any strong correlation between variables but there are some variables that shows some natural mild correlation listed below.
pregnancies and age correlation value is 0.54.
Skinthickness and BMI correlation value is 0.54. 
Glucose & outcome correlation value is 0.49.


![download (5)](docs/images/correlations.png)



**Pair scatter plot**

![download (7)](docs/images/pair-plot.png)



**PCA**

![download](docs/images/pca.png)


![download (1)](docs/images/explained-variance.png)


# Machine learning Mdel 

**Decision Tree**

Implemented decision tree algorithm to predict the diabetes. Built with entropy as splitting method Highest precision (76%) achieved with tree depth 7.  


![download (8)](docs/images/decision-tree-depth.png)


![download (9)](docs/images/decision-tree.png)


<img width="456" alt="Screenshot 2024-08-02 at 10 20 57 AM" src="docs/images/decision-tree-confusion.png">

**Decision tree classification report**


<img width="795" alt="Screenshot 2024-08-02 at 10 21 09 AM" src="docs/images/decision-tree-report.png">




**Random Forest**


![download (10)](docs/images/forest-depth.png)


<img width="403" alt="Screenshot 2024-08-02 at 10 24 17 AM" src="docs/images/forest-confusion.png">


**Random Forest classification report**


<img width="765" alt="Screenshot 2024-08-02 at 10 24 27 AM" src="docs/images/forest-report.png">


**Feature Importance in Random Forest**

Most important variables are - glucose, BMI, DPF


![download (11)](docs/images/feature-importance.png)


**Conclusion**

<img width="811" alt="Screenshot 2024-08-02 at 10 26 10 AM" src="docs/images/conclusion.png">



# Learning Objective
The following points were the objective of the project .

#Data gathering

#Descriptive Analysis

#Data Visualizations

#Data Preprocessing

#Data Modelling

#Model Evaluation

#Model Deployment

#Technical Aspect

#Training a machine learning model using scikit-learn.

#A user has to put details like Number of Pregnancies, Insulin Level, Age, BMI etc .
Once it get all the fields information , the prediction is displayed.

## Credits and sources

The original project presentation credits Shankar Gurjar and Kshitij Upasani. The [Pima Indians Diabetes Database](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database) comes from the National Institute of Diabetes and Digestive and Kidney Diseases.

Two early commits also contained files from the [TMDB 5000 Movie Dataset](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata). These files are unrelated to the diabetes analysis. The dataset carries the following notice.

> This product uses the TMDB API but is not endorsed or certified by TMDB.

[Source snapshot](https://github.com/Sayed-Mahdi/Diabetes_Prediction/tree/cb98eb7dd9e8b8244ddb0db580b72b0defca7348) · The original Git history records commits by Shankar Gurjar.
