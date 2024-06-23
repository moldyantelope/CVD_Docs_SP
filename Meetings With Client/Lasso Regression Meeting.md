# Lasso Regression Meeting
**Date:** 19/6/2024  
**Time:** 12:00  
**Location:** Building 28 
**Attendees:** Bart, Oskar, Lucas, Sophie, Tom, Stephanie  
**Chair:** Stephanie  
**Minutes:** Oskar  

## Agenda

1. **Opening**

2. **Approval of Agenda**

3. **Announcements**

4. **Lasso regression **
- If you have a municipality with few bewoners compared to one with many and you train it on the welfare measure of all of NL → should normalize to the population 
- For each municipality, normalize the features, then use in the lasso regression 
- Can leave the average house price → already normalized should be fine 
- Look into each feature and determine if it is necessary 
- Learn the coefficients with all the municipalities
- Normalized value for delft, get normalized value back
- Look into normalizing crime stats 
- Prediction model
- Ideally show the prediction using previous years 
- Prediction would start 2015 → 3 years to train on
- Don’t use prediction to train 2016 for example
- Intensive om te berekenen 
- 19sec for one prediction value 
- Possible further looking into training the prediction regressively so on the prediction value 
- Can also implement it and either speed it up in the demo or just so the implementation is there for future engineers 
- If we can’t get it, we should still show it but explain we are using hard coded coefficients 

5. **Closing**
12:37
