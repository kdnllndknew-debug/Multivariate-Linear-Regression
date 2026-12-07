# Implementation of Multivariate Linear Regression
## Aim
To write a python program to implement multivariate linear regression and predict the output.
## Equipment’s required:
1.	Hardware – PCs
2.	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
### Step1
<br>
Start the program and import the required libraries (pandas and sklearn.linear_model).

### Step2
<br>

Load the dataset (carsemission.csv) and separate it into independent variables (
𝑋
X: Weight and Volume) and the dependent variable (
𝑦
y: CO2).

### Step3
<br>

Train a LinearRegression model using 
𝑋
X and 
𝑦
y, then print the calculated coefficients and y-intercept.

### Step4
<br>
Predict the CO₂ emission for a new input (Weight = 3300, Volume = 1300) using the trained model and display the result.

### Step5
<br>
Stop the program.




## Program:
```
# Dataset Setup - Run this cell before starting the experiment

import pandas as pd

url = "https://raw.githubusercontent.com/arunpradeep-sec/Linear-Algebra-Lab/main/carsemission.csv"

df = pd.read_csv(url)
df.to_csv("carsemission.csv", index=False)

print("Dataset loaded successfully.")



import pandas as pd
from sklearn import linear_model
df = pd.read_csv("carsemission.csv")
X = df[['Weight', 'Volume']]
y = df['CO2']
regr = linear_model.LinearRegression()
regr.fit(X, y)
print('Coefficients:', regr.coef_)
print('Intercept:', regr.intercept_)
input_data = pd.DataFrame({'Weight': [3300], 'Volume': [1300]})
predictedCO2 = regr.predict(input_data)
print('Predicted CO2 for the corresponding weight and volume:', predictedCO2)


```
## Output:


<img width="821" height="540" alt="Screenshot 2026-12-07 200913" src="https://github.com/user-attachments/assets/232b6b6e-0695-41e2-8174-4a0f5973e6c1" />


## Result
Thus the multivariate linear regression is implemented and predicted the output using python program.
