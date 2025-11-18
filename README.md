Home loan eligibility prediction



The project operates in the domain of financial services and risk management. Financial institutions, such as banks, need to predict if a potential borrower will default on their loan payments. The prediction process involves analyzing a wide range of applicant data to make an informed lending decision.



Key components



Data sources

The project involves analyzing multiple datasets to get a comprehensive view of an applicant's financial situation. Key datasets include:



* application\_train: Contains the core application data for each loan.
* bureau: Holds information about previous credits the applicant had with other financial institutions.
* bureau\_balance: Provides monthly snapshots of the previous credits found in the bureau dataset.
* previous\_application: Details past loan applications the applicant submitted to the current financial institution.
* installments\_payments: Contains a record of the applicant's past installment payments.
* credit\_card\_balance: Provides monthly credit card balance data.
* POS\_CASH\_balance: Includes point-of-sale and cash loan data.





Report on Completed Steps:



So far, we have performed the following steps in the Home Loan Eligibility Prediction project:



Project Domain and Data Overview: 

Introduced the project domain (financial services and risk management) and listed the key datasets involved (application\_train, bureau, bureau\_balance, previous\_application, installments\_payments, credit\_card\_balance, POS\_CASH\_balance).

Data Preprocessing:

* Mounted Google Drive to access the datasets.
* Imported necessary libraries (pandas, numpy, seaborn, matplotlib, warnings).
* Loaded all the specified datasets into pandas DataFrames.
* Checked the dimensions (shape) of each loaded dataset.
* Displayed the head of the application\_train dataset to get a preview of the data.
* Listed the columns of the application\_train dataset.
* Obtained information about the data types and non-null values in the application\_train dataset using info().
* Generated descriptive statistics for the numerical columns in application\_train using describe().T.
* Checked for duplicate rows in application\_train.
* Visualized the distribution of the target variable (TARGET) in application\_train and counted the values, noting the data imbalance.
* Calculated and displayed a table of missing values and their percentages for all columns in application\_train.
* Used D-Tale to interactively explore the application\_train data.
* Displayed the head of the columns identified as having missing values.
* Counted the data types in application\_train.
* Counted the unique values for object type columns in application\_train.
* Exploratory Data Analysis (EDA):
* Created a function plot\_bar\_gen to generate bar plots showing the count of values for a categorical feature and the percentage of loans defaulted within each category.
* Generated bar plots for several categorical features including NAME\_CONTRACT\_TYPE, CODE\_GENDER, FLAG\_OWN\_CAR, FLAG\_OWN\_REALTY, NAME\_FAMILY\_STATUS, NAME\_INCOME\_TYPE, CNT\_CHILDREN, CNT\_FAM\_MEMBERS, OCCUPATION\_TYPE, ORGANIZATION\_TYPE, NAME\_EDUCATION\_TYPE, NAME\_HOUSING\_TYPE, REG\_REGION\_NOT\_LIVE\_REGION, REG\_REGION\_NOT\_WORK\_REGION, REG\_CITY\_NOT\_LIVE\_CITY, and REG\_CITY\_NOT\_WORK\_CITY.
* Created a function plot\_distribution\_gen to plot the distribution of numerical features, with an option to separate the distributions based on the target variable.
* Created a function get\_thresh to calculate the outlier threshold for a numerical feature (mean + 3 \* standard deviations).
* Plotted the distribution of DAYS\_EMPLOYED and AMT\_INCOME\_TOTAL, with DAYS\_EMPLOYED separated by target.
* Created a function create\_income\_band to categorize AMT\_INCOME\_TOTAL into bands.
* Applied the create\_income\_band function to the data DataFrame.
* Visualized the distribution of the created INCOME\_BAND for both defaulting and repaying clients.
* Created a function replace\_day\_outliers to replace the value 365243 with NaN in columns containing "DAYS".
* Applied replace\_day\_outliers to all loaded DataFrames.
* Created a function remove\_missing\_col to remove columns with more than 60% missing values.
* Defined a custom transformer DataFrameImputer to impute missing values (median for numerical, mode for object).
* Applied one-hot encoding to the data\_new DataFrame to handle categorical variables, creating data\_train.
* Dropped the SK\_ID\_CURR column from the training data and applied DataFrameImputer and MinMaxScaler to the features.

Model Building:

* Separated the features (X) and the target variable (y) from the data\_train DataFrame.
* Split the data into training and testing sets using train\_test\_split with stratification based on the target variable.
* Imported various machine learning models (Logistic Regression, RandomForestClassifier, DecisionTreeClassifier, GaussianNB, KNeighborsClassifier, XGBClassifier) and evaluation metrics.
* Trained and evaluated several models (Logistic Regression, RandomForestClassifier, DecisionTreeClassifier, KNeighborsClassifier, XGBClassifier) using accuracy score and printed the accuracy for each.
* Generated a bar plot to compare the accuracy scores of the trained models.
* Printed the classification report for the predictions made by the XGBoost classifier (which had the highest accuracy among the tested models).

These steps have covered initial data loading, exploration, preprocessing, and preliminary model training and evaluation. The next steps would typically involve more detailed feature engineering, handling class imbalance, model tuning, and potentially exploring more advanced models.





Based on the comparison report we generated, here's a conclusion on the best-suited model among those we've trained:



The comparison report shows the performance of each model based on Accuracy, focusing on the 'Target 1' class (loan defaults), which is the minority class and often the most important to predict in imbalanced datasets like this one.



While Logistic Regression, RandomForestClassifier, and XGBClassifier have similar overall accuracy, the F1-Score for 'Target 1' is a better indicator of a model's ability to balance precision and recall for the minority class.



Looking at the 'F1-Score (Target 1)' column in the report, the XGBoost Classifier has the highest F1-Score (0.07) among the tested models. This indicates that it provides the best balance between correctly identifying loan defaults (Recall) and not incorrectly flagging too many non-defaults as defaults (Precision) compared to the other models in this initial evaluation.



Therefore, based on this initial comparison, the XGBoost Classifier appears to be the best-suited model among the ones tested for predicting loan eligibility with this dataset, particularly for identifying potential loan defaults.



However, it's important to note that the F1-Score for the minority class is still quite low (0.07). This suggests that there is significant room for improvement, likely by addressing the class imbalance, performing more extensive feature engineering, and tuning the model's hyperparameters.



\## Report on Challenges Faced:



Throughout the initial data preprocessing and model building phases of this Home Loan Eligibility Prediction project, several challenges were encountered:



1\.  \*\*Data Imbalance:\*\* The primary dataset (`application\_train`) exhibits a significant class imbalance, with a much larger number of clients who repaid their loans (TARGET=0) compared to those who defaulted (TARGET=1). This imbalance can lead to models that are biased towards the majority class and perform poorly in identifying the minority class (defaults), which is crucial for this problem. The initial model evaluation, particularly the low F1-Score for the minority class, highlights this challenge.



2\.  \*\*Missing Values:\*\* Several datasets, especially `application\_train`, contain a substantial number of missing values across many columns. Handling these missing values appropriately is critical as they can negatively impact model performance. While we implemented a simple median/mode imputation strategy, more sophisticated imputation techniques or strategies for dealing with columns with a very high percentage of missing values might be necessary.



3\.  \*\*Large Dataset Size:\*\* The project involves working with multiple large datasets. Loading, processing, and analyzing these datasets can be computationally intensive and require efficient memory management.



4\.  \*\*Feature Engineering:\*\* The raw datasets contain a wealth of information, but creating relevant features by combining and transforming data from different sources (like the bureau and previous application data) is a complex but necessary step to improve model performance. This initial phase focused on basic preprocessing, and more advanced feature engineering is a key area for future work.



5\.  \*\*Outliers:\*\* Some numerical features, such as `DAYS\_EMPLOYED`, contained outlier values that needed to be addressed. While we replaced a specific outlier value (365243) with NaN, a more comprehensive outlier detection and handling strategy might be beneficial.



6\.  \*\*Model Performance on Minority Class:\*\* Despite achieving relatively high overall accuracy with some models, the performance on the minority class (loan defaults), as indicated by the low F1-Score, is a significant challenge. This reinforces the need for techniques specifically designed to address class imbalance, such as oversampling, undersampling, or using algorithms that are less sensitive to imbalance.



Addressing these challenges in the subsequent steps of the project will be crucial for building a robust and effective home loan eligibility prediction model.

