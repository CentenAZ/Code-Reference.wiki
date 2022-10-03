# Machine Learning
**Machine learning** is a branch of artificial intelligence that serves to imitate the way humans learn to predict patterns in data

**Supervised learning** is the approach in machine learning of using **labeled datasets**
	- Classification
	- Regression (prediction)

**Unsupervised learning** is the approach in machine learning of analyzing and clustering **unlabeled data**
	- Clustering
	- Association
	- Dimensionality reduction


# Data Analysis Points & Terms
**Cross Validation** is the comparison of different machine learning models to see which is best for the situation


**Confusion Matrix** is a table of output data to determine the **performance** of an algorithm
![ConfusionMatrixDataAnalysis](https://user-images.githubusercontent.com/58229529/193705185-b4036c8f-b8ff-4a63-960d-47d3fb0f2e0b.png)

[Data Points](https://en.wikipedia.org/wiki/Confusion_matrix)


**Sensitivity** is the data point that tells us the percent of the data that was **truly positive**
**Specificity** is the data point that tells us the percent of the data that was **truly negative**

[Sensitivity & Specificity](https://en.wikipedia.org/wiki/Sensitivity_and_specificity)

![SensitivitySpecificity](https://user-images.githubusercontent.com/58229529/193705223-8380d199-59e7-439e-ae2d-a8bdee77b24f.png)


**Bias** is the behavior in which a machine learning method cannot capture the true relationship or produces "biased" results.
![Bias](https://user-images.githubusercontent.com/58229529/193705287-457d6d31-8ecb-4d64-81bf-2f24310472e8.png)


**Variance** difference in the model of datasets (commonly the training and actual datasets)


**Odds** is the ratio from **something happening** to **something not happening**. 
**Probability** is the ratio of **something happening** to **everything that could** happen

odds = probability / (1-probability)

Finding the **log(odds)** help to make the comparison of odds more symmetrical


# Linear Regression (Least Squares)
#### Formula for  Linear Fit Accuracy (sum of squared residuals)
	LESS IS BETTER.
The **sum of squared residuals** is the method/formula that determines the accuracy of the estimated model. It shows the discrepancy between the model and the data as well
(b-y<sub>1</sub>)<sup>2</sup> + (b-y<sub>2</sub>)<sup>2</sup> + (b-y<sub>3</sub>)<sup>2</sup> + ... = **sum of squared residuals**
	For Exact Values with y=mx+b
	((m*x<sub>1</sub>+b)-y<sub>1</sub>)<sup>2</sup> + ((m*x<sub>2</sub>+b)-y<sub>2</sub>)<sup>2</sup> + ((m*x<sub>3</sub>+b)-y<sub>3</sub>)<sup>2</sup> + ... = **sum of squared residuals**

- Using the average data values and finding the sum of the squared residuals from the average line. We can find the **SS(mean)** or the "sum of squares around the mean"
	**SS(mean)** = (data - mean)<sup>2</sup>
	**Var(mean)** = SS(mean) / n
	    -> **Variation around the mean** = (data - mean)<sup>2</sup> / n
	    -> Variance is the average of the sum of squares

- **R**<sup>2</sup> tells us the amount of variation that can be explained from a data category on the graph
![Pasted image 20220628230906](https://user-images.githubusercontent.com/58229529/193705010-6f94df7d-6e12-4399-a3fa-1874c60352a5.png)
-> R<sup>2</sup> = (var(mean) - var(fit)) / var (mean)

