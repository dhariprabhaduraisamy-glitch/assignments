Task1:
Label Column:
	repeat_purchase_flag

This is the target variable because it directly represents  the customer made a repeat purchase within 30 days the outcome  want to predict.

Data Leakage Column:
	discount_used_on_repeat_order

This column contains information about the repeat purchase itself which occurs after the prediction point so including it may leak future information into the model.


Task2:

Step 1: Exploratory Data Analysis (EDA)

 	EDA helps understand data distribution, detect missing values, identify outliers, and uncover relationships between variables before modeling.

Step 2: Data Preprocessing / Feature Engineering
 
	Cleaning data, handling missing values, scaling features, and selecting relevant variables ensures the model learns meaningful patterns and avoids garbage input.