House Price Prediction
A simple machine learning project using linear regression to predict house prices.
What I Built
I made a program that tries to predict house prices based on features like area, bedrooms, bathrooms, number of floors, and when the house was built.
The Dataset
The dataset has 2000 houses with these features:

Area (square feet)
Number of bedrooms
Number of bathrooms
Number of floors
Year built
Price (what we're trying to predict)

What I Learned
This project taught me some important stuff about machine learning:
Things I got wrong at first:

Only used one feature (Area) when I should've used all of them
Made mistakes with the train/test split that caused data leakage
Had shape errors with my target variable
Messed up the statsmodels part

What I fixed:

Now using all the numeric features
Proper train/test split with correct scaling
Changed target from DataFrame to Series
Fixed the statsmodels code so it actually works

How to Run It

Install the packages:

bashpip install pandas numpy scikit-learn matplotlib seaborn statsmodels jupyter

Run the notebook:

bashjupyter notebook house_price_corrected.ipynb
Results
The model doesn't work great (R² is basically 0) but that's because the dataset doesn't have strong relationships between features and price. The important thing is I learned how to do it properly without errors.
Files

house_price.csv - the data
main.ipynb - my original code with mistakes
house_price_corrected.ipynb - fixed version
ERROR_ANALYSIS.md - explains what was wrong

Note
I'm still learning, so if you see issues or have suggestions, let me know!
