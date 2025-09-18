# Machine-Learning-for-Early-Screening-of-Lung-Cancer
Task (1) – Domain Understanding: Classification

Variable Name	    Retain or Drop 	   Brief justification for retention or dropping
Patient ID            DROP	         patient ID should not be retained around because this can result in overfitting, the                                         model memorizes these unique identifiers and introduces noise (Kuhn and Johnson, 2013).

Genomic Sex         	RETAIN         Because each sex is differently affected by genetic variables that affect                                                    susceptibility and treatment outcomes. (BioMed Central).

Age                   RETAIN	       Age is retained because there is a high age-related correlation with lung cancer                                             incidence, with the risk rising especially in those over 75. age is an essential factor                                      in predictive modelling and accurate lung cancer screening(Cancer Research UK)                                               (HealthDay).

Blood Type	   DROP	Since there is not sufficient proof relation between blood type and  lung cancer risk, it is typically not advised to include blood type as a component in lung cancer screening models. (Oxford University Press)( GeeksforGeeks). 

Siblings	 DROP	The "siblings" feature is removed since the number of siblings without context adds more noise to the model and does not offer useful information for estimating the risk of lung cancer(GeeksforGeeks).

Year of Birth	 DROP	The year of birth is unnecessary because age is a more accurate and useful indicator of lung cancer risk(GeeksforGeeks).

Month of Birth	 DROP	Apart from what age already tells us about lung cancer risk, the month of birth is not likely to add any more relevant prognostic information. Calculating both can be superfluous because age is a more direct indicator of risk(GeeksforGeeks).

Adopted	 DROP
	Adoption status is included for needless complication and perhaps noise (Systematic review of the relationship between family history and lung cancer risk. British Journal of cancer).
Pregnancies	DROP	Not relevant to keep because increase overfit in model. (
GeeksforGeeks)

Parent Alive 	DROP	There is no impact of this in attribute in the screening of lung cancer.
Smoking Status	RETAIN	Because studies demonstrate a high association between smoking and the incidence of lung cancer.(https://pubmed.ncbi.nlm.nih.gov/27174888/,malhotra).

Daily Cigarettes 	RETAIN	Regular cigarette smoking is maintained because studies have shown that models incorporating this feature have high sensitivity in predicting lung cancer incidence and mortality. This is because it greatly improves the accuracy of lung cancer risk prediction models(https://www.forbes.com/sites/saibala/2023/01/16/mit--mass-general-hospital-have-developed-an-ai-system-that-can-detect-lung-cancer/).
Yellow Skin 	RETAIN	Because jaundice can indicate liver dysfunction due to cancer spreading to the liver, aiding in identifying advanced disease and improving accuracy. (https://www.cancer.org/cancer/types/lung-cancer/detection-diagnosis-staging/signs-symptoms.html).
Anxiety	DROP	Anxiety has no direct correlation to the risk of lung cancer, it is removed from the model (van Tuijl et al., 2023b).
Peer Pressure 	DROP	Its indirect nature and the inherent difficulty in representing it. Additionally, its inclusion would add noise and complexity. (What is Noise in Machine Learning, no date).
COPD Diagnosis 	RETAIN	COPD Diagnosis is retained in the model due to its substantial association with the development of lung cancer. Consequently, it is a critical variable in ensuring precise risk prediction and modelling (COPD prevalence is increased in lung cancer). 
Fatigue	DROP	It decreases the forecast precision and elevates the likelihood of overfitting (Turner et al., 2006).
Allergy	DROP 	The development of lung cancer is not significantly influenced by general allergies due to the absence of a clear and direct biological mechanism. Adding this feature into a model of lung cancer may introduce noise, (Turner et al., 2006).
Wheezing 	RETAIN	Including wheezing into the model assists to find the possibility of lung cancer cases (American Cancer Society, 2019) (Prediction lung cancer–in machine learning perspective,2020).
Alcohol Consumption 	RETAIN	Alcohol consumption should remain a feature in the model due to the possibility that it increases the risk of developing lung cancer (R. Thomas Gentry, 2011).
Coughing 	RETAIN	Coughing represents a prevalent and consequential symptom of lung cancer and including this feature into the model may facilitate early identification (Prediction lung cancer–in machine learning perspective,2020).
Shortness of Breath	RETAIN	Shortness of breath is a prevalent and significant symptom associated with lung cancer. (Prediction lung cancer–in machine learning perspective,2020).
Swallowing Difficulty 	DROP	It may introduce noise into the model. The accuracy of the predictive model is subsequently diminished (Kuhn and Johnson, 2013).
Chest Pain 	RETAIN	Retains chest pain due to its substantial and prevalent association with this cancer (Prediction lung cancer–in machine learning perspective,2020). 
Lung Cancer 	RETAIN	The classification model maintains lung cancer as the target variable due to its critical role in evaluating performance metrics such as accuracy, precision, recall, and others (Kuhn and Johnson, 2013).
Task (2) – Data Understanding: Producing Experimental Designing
Basic statistical description:
 
Measurement scale type of retained attributes:





 

Plot the distribution of your target variable
 
Task (3) – Data Preparation: Cleaning and Transforming data 	
(A) Investigating and Mitigating Issues in the Dataset
Variable Name	Issue description 	Proposed mitigation	Justification for used mitigation 
GENOMIC_SEX	Inconsistent Data, Missing values.	Changing categorical value into a numerical value (like M=0, F=1),
Using mode to fill the missing value. 	Filling through the Central tendency, add code for converting categorical values into numerical ones.
Age	Missing values, Inconsistent Data, possible outliers. 	Use the mode to fill the null value, change text value into number then remove outliers or cap outliers.	Filling with a mode reduces bias and is within a realistic range.
DAILY_CIGARETTES	Significant amount of missing data, Data type inconsistency and Possible outliers.
	DAILY_CIGARETTES should be filled with 0 (non-smokers) when SMOKING_STATUS is 1, Using replace function to change text value into numerical, Using the IQR method to remove outliers. Change text value into number.	The daily consumption of non-smokers is 0 cigarettes. Because outliers can affect the result of the model.

COPD_DIAGNOSES	Missing values (18 missing).	Using mode to fill the missing value.	Mode is the ay used to fill missing values.
Constant_Exhaustion
	Inconsistent Data, Missing value 	Using replace() normalise the data, fill null value with mode.	Using mode to fill null values 
WHEEZING	Missing values	Fill null value by using mode.	Fill the most repeated value in missing data.
ALCOHOL_CONSUMPTION	Null values 	Imputing this value by mode.	Add mode finish the null values.
SHORTNESS_OF_BREATH	possible absence of values	Add value by mode.	Impute mode method for missing data.
CHEST_PAIN	Null values	Filled by mode.	Mode is used to filling all empty values

(B) Implementing Suggested Solutions for Determined Dataset Problems.
DAILY_CIGARETTES, AGE
Both columns have missing values and same methods use for data cleaning.

 
Issue description:
Significant missing data in DAILY_CIGRETTES and in AGE it is few. whereas data type is inconsistency, and possible outliers.
Proposed Mitigation:
DAILY_CIGRETTES                                                                              AGE                                                                                                          
                 

The DAILY_CIGARETTES variable contains the most null values, while AGE has a relatively low number of null values. 
Convert the written words into numerical values for both columns. 
Use the Interquartile Range (IQR) technique for to eliminate outliers d=from both features.
DAILY_CIGARETTES                                                                         AGE
                                                                                                   
After Proposed Mitigation:
Now there is 0 null value of DAILY_CIGRETTES and AGE.

 
GENOMIC SEX and Constant_Exhaustion:
Issue description:
Missing values are present in the GENOMIC_SEX and Constant_Exhaustion columns.

 

Inconsistent data in both column these are GENOMIC_SEX and Constant_Exhaustion.

GENOMIC_SEX                                                              Constant_Exhaustion
                                                                                     
                        
All Female and Male values in the GENOMIC_SEX column were converted to F and M, respectively. Then, the variable GENOMIC_SEX has been converted to numerical values (M=0, F=1), same as in Constant_Exhaustion (Yes and No) converted into (2 and 1) the mode has been used to fill in any missing values.
After Proposed Mitigation:                                             
GENOMIC_SEX                                                                   Constant_Exhaustion                                    
The GENOMIC_SEX and Constant_Exhaustion columns currently contain no null values.
 

COPD_DIAGNOSES, WHEEZING, SHORTNESS_OF_BREATH
Issue description:
Apart from the absence of data in these variables, there are no issues to report. All of these variables are categorical.
 
There is no requirement for additional filling or replacing values in these variables after the mode has been employed to fill all missing values.
After Proposed Mitigation:         
    
     
LUNG_CANCER
Issue description:
There are 3 missing value in this variable 
 
The LUNG_CANCER variable only has three missing values, which have been filled in by applying the mode value.
After Proposed Mitigation:         
 

Task (4) Modelling: Create Predictive Classification Models
(A)Table of classification models.
Algorithm Name	Algorithm Type	Learnable Parameters	Some Possible Hyperparameters 	Imported Python package to use the algorithm
NB	Parametric	
Class prior probabilities, Mean and Variance of each feature per class. Class conditional probabilities, class_prior_
, theta_
	var_smoothing	From sklearn.naive_bayes import GaussianNB
ANN (MLP)	Non parametric	Weights and biases	hidden_layer_sizes, activation, solver, alpha	from sklearn.neural_network import MLPClassifier

Linear SVM	Parametric	Gamma,c	C, kernel, degree, and gamma	from sklearn.svm import SVC
KNN (K=9)	Non parametric	Distances of from centre to other points. ( n_neighbors = 9)	n_neighbors, cv=10, 'metric':['euclidean'
,'manhattan']

	from sklearn.neighbors import KNeighborsClassifier


(B) Building predictive classification models.
(1) Screenshots of Feature Names and Data Shapes
 
                                                         
(2) The training-test split ratio
The split ratios that are most frequently employed are 80/20 and 70/30.while 80/20 are implemented in this project. The 80/20 split ratio is preferred over other ratios because it guarantees a significant amount of data for training, which allows the model to learn effectively while simultaneously maintaining a robust testing set to accurately evaluate performance. This ratio serves to mitigate overfitting.
Insights into the model's robustness and stability can be gained by observing its performance with 80/20 splits. This dual approach is especially important for datasets with class imbalances, as the classification performance of minority classes can be significantly influenced by the split ratio. The study endeavours to determine the most effective balance between training and testing data by examining these various splits, thereby guaranteeing the generalizability and reliability of the model's performance (Bishop, 2006). 

(3) The purpose of Utilizing the Training-Test Approach in Contrast to Validation Sets in K-Fold Cross-Validation.

The training-test split approach and K-fold cross-validation are both important methods for testing models in machine learning, with both achieving different goals.
Training-Test Split Approach: This method entails the random division of the dataset into two components: a training set and a test set. The training set is used to train the model, and the test set is used to evaluate it. This method is advantageous for preliminary evaluations and when computational resources are restricted, as it offers a rapid and uncomplicated evaluation of the model's performance on unseen data (Brownlee, 2020). Nevertheless, the performance estimate may be subject to variation based on the slicing of the data, which may introduce bias or variance (Friedman, Hastie, & Tibshirani, 2001).

K-Fold Cross-Validation: By dividing the dataset into K equally sized folds, K-fold cross-validation enhances the training-test split. Each fold serves as the test set once, while the remaining folds serve as the training set. The model is trained and validated, K times. By averaging the performance across all folds, this method reduces the impact of data partitioning variability, thereby providing a more robust evaluation (Mitchell, 1997). It is especially advantageous for small datasets, as it is essential to utilize as much data as possible for training, as well as for hyperparameter tuning and model selection (Kuhn & Johnson, 2013).
When to use each approach.
The train-test split approach is suitable when the dataset is sufficiently large, ensuring that both the training and test sets accurately represent the problem domain. This implies that the dataset contains an adequate number of records to encompass both common and uncommon cases, which could necessitate thousands to millions of examples. It is also the preferred method for computational efficiency, particularly in the case of expensive models such as deep neural networks, where repeated evaluations are unfeasible. Furthermore, it is implemented when a rapid performance assessment is required for a vast dataset and an efficient model (Brownlee, 2020). 
K-fold cross-validation is appropriate for small datasets, as the separation of data into train and test sets would not provide sufficient data for effective training and evaluation. The dataset is randomly divided into 'k' groups in K-fold cross-validation. The test set is comprised of one group, while the remaining groups serve as the training set. Scores are computed on the test set after the model has been trained on the training set. This process is repeated until each distinct group has been utilized as the test set (Kuhn & Johnson, 2013). 

(4) Ensuring All Models Are Tested on the Same Test Dataset.
Ensures all models are tested on the same test dataset.
 
The stratify=y parameter guarantees that the class distribution of the target variable y is maintained in both the training and test sets. This preserves the proportion of Lung Cancer Negatives to Lung Cancer Positives in both sets.

Task (5) Evaluation: How good are the models:

(A)The test confusion matrix for each trained model:
1. Confusion matrix of Neive Bayes
. 


2. Confusion matrix of K Nearest Neighbour (KNN).
 

3.Confusion matrix of Support Vector Machine (SVM) with a Linear Kernel.
 
4. Confusion matrix Artificial Neural Network (ANN) with Multilayer Perceptron (MLP).
 




(B) State which evaluation metric/metrics to USE or NOT USE.
Metrics	USE or DO NOT USE	Justification in relation to the success criteria	Model Name	Test Score
Accuracy	NOT USE	When the target class is well-balanced, accuracy is beneficial; however, it is not an appropriate option for unbalanced classes. A model that accurately predicts 57 out of 60 cases will achieve 95% accuracy by predicting all cases as negative. Nevertheless, it is unable to identify any genuine positive cases, making this high level of accuracy meaningless as it does not fulfil the primary objective of identifying lung cancer cases (Accuracy vs. precision vs. recall in machine learning:).	ANN (MLP)	0.85
			Linear SVM	0.83
			KNN (K=9)	0.86
			NB	0.83
Recall	USE	By optimizing for recall, the model guarantees that it identifies the maximum number of positive instances, despite the possibility of some false positives (Accuracy vs. precision vs. recall in machine learning:). 	ANN (MLP)	0.97
			Linear SVM	1.0
			KNN (K=9)	0.97
			NB	0.93
Precision	USE	It is effective for issues involving imbalanced classes, that is not possible in accuracy. Precision is particularly advantageous when the cost of a false positive is significant (Accuracy vs. precision vs. recall in machine learning:).
	ANN (MLP)	0.86
			Linear SVM	0.83
			KNN (K=9)	0.87
			NB	0.87
F-Score	USE	The F1 score is instrumental in the comparison and selection of models that achieve the optimal balance between precision and recall, thereby optimizing the overall efficacy of predictions. Due to this, it is an appropriate metric for applications in which both false positives and false negatives have substantial repercussions. By employing the F1 score, practitioners can make data-driven decisions in a more efficient and effective manner, thereby increasing the predictive models' impact in a variety of domains (Understanding the Importance of F1 Score in Machine Learning).
	ANN (MLP)	0.91
			Linear SVM	0.90
			KNN (K=9)	0.92
			NB	0.90
AUC-ROC	USE	It measures the area under the ROC curve, which illustrates the classifier's performance at varying decision thresholds by plotting the True Positive rate (TPR) against the False Positive rate (FPR). ROC AUC is an exceptional metric for classifying and ranking, but it may be less intuitive for stakeholders and does not consider the cost of errors. In situations where the class imbalance is severe, the ROC AUC may be used in conjunction with other metrics, such as precision and recall, to avoid creating a false impression of high quality (How to explain the ROC AUC score and ROC curve?).	ANN (MLP)	0.60
			Linear SVM	0.5
			KNN (K=9)	0.64
			NB	0.62

(C) Best Classification Model(s) Based on Performance Metrics

The most appropriate model is KNN Linear
How KNN (K=9) Meets the Requirements of Healthcare Professionals.
KNN (K=9) has a recall score of 0.97, indicating that it accurately identifies 97% of lung cancer cases.
With a precision score of 0.87. KNN (K=9) that is accurate 87% of the time when it predicts a case as positive for lung cancer. This is crucial for the prevention of false positives, which can result in unnecessary stress and additional testing for patients. Healthcare professionals can concentrate their resources on patients who are most likely to require additional examination and treatment by maintaining a high level of precision.
As evidenced by a high F-Score for KNN (K=9), The precision and recall of KNN (K=9) are effectively balanced, as evidenced by the F-Score of 0.92). In the medical field, false positives (missed diagnoses) and false negatives (unnecessary treatment) have substantial repercussions, making it imperative to maintain this equilibrium. A reliable and balanced approach to lung cancer diagnosis is essential for making informed clinical decisions.

KNN (K=9) exhibits a strong capacity to differentiate between positive and negative cases across a variety of thresholds, as evidenced by an AUC-ROC score of 0.64. This metric demonstrates the model's ability to differentiate and rank individuals with lung cancer from those without.

Benefits: The early detection of lung cancer is essential for the effective treatment and improved patient survival rates, and KNN (K=9) supports this by ensuring high recall.
Resource Optimization: Healthcare professionals can more effectively allocate resources and avoid unnecessary tests and procedures by reducing the number of false positives with high precision.
Balanced Approach: The high F-Score indicates that KNN (K=9) can effectively manage the trade-offs between precision and recall, thereby offering a comprehensive tool for healthcare decision-making.
Reliable Performance: The AUC-ROC score suggests that the model is effective in ranking and distinguishing between cases, which further enhances the reliability of its predictions.

(D) Improve the performance of the model.
(1) The number of K folds used for cross-validation 
cross-validation folds used is 10.
The dataset was divided into 10 smaller sets (folds), and the model was trained and validated 10 times. Each time, the validation set was a different fold, and the training set was the remaining folds. The average of the values computed across these 10 folds is the performance measure reported.

(2) Document of the estimated best hyperparameters.
 
The KNN model with n_neighbors =9, which implies that each prediction will be based on the 9 nearest neighbours.
The dataset is partitioned into 10 subsets, or folds, that are equally sized in 10-fold cross-validation. Displays the mean cross-validation score and performs 10-fold cross-validation.

 


Generates an array of integers that spans the range of 1 to 24, inclusive.Defines the distance metric for locating the nearest neighbours, which determines the method of calculating the distance between points. Principles Tested: 'euclidean' (straight-line distance in Euclidean space) and 'manhattan' (sum of absolute differences of Cartesian coordinates, like grid travel distance).

(3) Confusion matrix for the best models before and after tuning.
                                                                                                               
                    Before tunning                                                                           After tunning     
                                   

(4) Documenting the New Scores

Metric	Before Tuning	After Tuning	Interpretation
Precision	0.8783	0.9034	Improved: the model is better at accurately identifying positive instances among predictions, thereby reducing the number of false positives.
Recall	0.9708	0.9298	Slight reduction: the model is less effective in identifying all positive instances, resulting in an increase in false negatives.
F1 Score	0.9222	0.9164	Slight reduction: the ratio between precision and recall is marginally diminished.
AUC-ROC	0.6471	0.7149	Significant improving enhanced ability to differentiate between positive and negative classes.

(5) Generalization:

Precision increased from 0.8783 to 0.9034. This suggests that the model is more effective at detecting true positives among the instances it predicted as positive after tuning. This reduces the number of false positives. A minute reduction seen in both Recall and F1 score after the model. where as reduction in recall could impact overall model performance. However, AUC-ROC score rise significantly after the tunning the model even with improve of this it rise performance of positive classes higher than the negative classes. 
Generalization: the generalization of model is not good because of drop in the score of Recall and f1 score after tunning the model which raises the problem of overfitting.
The potential consequences of missing positive cases in critical healthcare applications should be carefully assessed, particularly in recall decrease. 

overall, the hyperparameter tuning has improved the generalization of the model in accordance with the success criteria by enhancing precision and AUC-ROC, while simultaneously maintaining a reasonable balance with recall and F1 score. this is in line with the success criteria.

e) The Research Question and Criticism of the Most Effective Model
The K-Nearest Neighbours (KNN) model with tuned hyperparameters (n_neighbors=9, metric='manhattan') based on the performance metrics. The KNN model had a precision score of 0.8783, recall score of 0.9708, F1 score of 0.9222, and AUC-ROC of 0.6471 prior to tuning. The precision score increased to 0.9034 after tuning, while the recall score slightly decreased to 0.9298. The F1 score marginally decreased to 0.9164, and the AUC-ROC improved to 0.7149. 
Limitation:
The accuracy of KNN's predictions may be compromised by outliers and noisy data.
Potential Overfitting: A decrease in recall indicates that the model may be misclassifying a greater number of true positives following the tuning process. This could be indicative of overfitting, in which the model is learning specific details of the training data that do not generalize well to unseen examples.
Loss of Balance: The F1-score is a combination of precision and recall.expand_more A decrease implies an imbalance in favour of precision. This may be permissible if false positives are highly detrimental (e.g., spam filtering); however, it could be detrimental if the identification of all true positives is equally important.




















                                                                        















                                                          
   REFERENCES

•	What is Noise in Machine Learning. (no date). DataHeroes. Available from https://dataheroes.ai/glossary/noise-in-machine-learning/#:~:text=In%20the%20context%20of%20machine.
•	Young, R.P., Hopkins, R.J., Christmas, T., Black, P.N., Metcalf, P. and Gamble, G.D., 2009. COPD prevalence is increased in lung cancer, independent of age, sex and smoking history. European Respiratory Journal, 34(2), pp.380-386.

•	Turner, M.C., Chen, Y., Krewski, D. and Ghadirian, P., 2006. An overview of the association between allergy and cancer. International journal of cancer, 118(12), pp.3124-3132.

•	American Cancer Society. (2019). Lung Cancer Signs & Symptoms | Common Symptoms of Lung Cancer. www.cancer.org. Available from https://www.cancer.org/cancer/types/lung-cancer/detection-diagnosis-staging/signs-symptoms.html.

•	R. Thomas Gentry. (2011). Alcohol and Cancer Epidemiology. Springer eBooks, 19–35. Available from https://doi.org/10.1007/978-1-4614-0040-0_3 [Accessed 25 May 2024].

•	Banerjee, N. and Das, S., 2020, March. Prediction lung cancer–in machine learning perspective. In 2020 International conference on computer science, engineering and applications (ICCSEA) (pp. 1-5). IEEE.

•	Kuhn, M. and Johnson, K. (2013) Applied predictive modeling New York: Springer.

•	1.9. Naive Bayes — scikit-learn 0.23.2 documentation. (no date). scikit-learn.org. Available from https://scikit-learn.org/stable/modules/naive_bayes.html#gaussian-naive-bayes.
•	Chen, H., Wang, N., Du, X., Mei, K., Zhou, Y. and Cai, G., 2023. Classification prediction of breast cancer based on machine learning. Computational intelligence and neuroscience, 2023(1), p.6530719.
•	https://machinelearningmastery.com/train-test-split-for-evaluating-machine-learning-algorithms/
•	Barral, V., Escudero, C.J., García-Naya, J.A. and Maneiro-Catoira, R., 2019. NLOS identification and mitigation using low-cost UWB devices. Sensors, 19(16), p.3464.
•	Brownlee, J. (2020b). Train-Test Split for Evaluating Machine Learning Algorithms. Machine Learning Mastery. Available from https://machinelearningmastery.com/train-test-split-for-evaluating-machine-learning-algorithms/.
•	Accuracy vs. precision vs. recall in machine learning: what’s the difference? (no date). www.evidentlyai.com. Available from https://www.evidentlyai.com/classification-metrics/accuracy-precision-recall.
•	Understanding the Importance of F1 Score in Machine Learning. (2024). Available from https://graphite-note.com/understanding-the-importance-of-f1-score-in-machine-learning-3/ [Accessed 30 June 2024].
•	How to explain the ROC AUC score and ROC curve? (no date). www.evidentlyai.com. Available from https://www.evidentlyai.com/classification-metrics/explain-roc-curve#:~:text=ROC%20AUC%20score%20shows%20how.
•	Matakidou, A., Eisen, T. and Houlston, R.S., 2005. Systematic review of the relationship between family history and lung cancer risk. British Journal of cancer, 93(7), pp.825-833.).
•	https://www.cancer.org/cancer/types/lung-cancer/detection-diagnosis-staging/signs-symptoms.html

