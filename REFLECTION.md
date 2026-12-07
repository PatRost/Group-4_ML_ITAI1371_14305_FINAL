
# Final Machine Learning Project – Reflection Journal

**Course:** ITAI 1371 – Introduction to Machine Learning  
**Class:** 14305  
**Group:** Group 4  
**Project:** Diabetes Prediction Using Machine Learning  

---

## Member 1 – Patrick Rostand Gandjouon Tchassem

### Individual Reflection

This final machine learning project helped me develop a better understanding of the complete machine learning process, from data preprocessing to model training, evaluation, and interpretation of results.

One of the most important lessons I learned was the importance of data quality. The professor's feedback from our midterm project helped me understand how duplicate records, data leakage, and inconsistent engineered features can affect the reliability of machine learning models. I also learned why oversampling should only be applied to the training dataset and why engineered features should remain consistent with their original numerical values.

Another important learning experience was understanding the differences between accuracy, precision, recall, F1-score, and ROC-AUC. Before this project, I primarily associated model performance with accuracy. However, working with an imbalanced diabetes dataset helped me understand that high accuracy does not necessarily mean that a model is effective at identifying positive cases.

I also learned how classification threshold optimization can improve model performance by adjusting the balance between precision and recall. Using the validation dataset for threshold optimization while keeping the testing dataset independent helped me understand the importance of fair and reliable model evaluation.

The ensemble modeling portion of the project was particularly interesting. I initially expected that combining multiple strong models would automatically produce better results. However, the Bayesian Ensemble performed best during validation, while Gradient Boosting achieved the highest independent testing F1-score of 0.8066. This demonstrated that ensemble models do not always outperform individual classifiers.

Comparing validation and testing results also helped me understand model generalization. The relatively small differences between the two datasets suggested that our models maintained consistent performance on the available data.

This project also improved my understanding of the practical consequences of machine learning predictions. In diabetes prediction, false negatives are particularly concerning because they represent patients with diabetes who were incorrectly classified as not having the condition.

Overall, this project strengthened my knowledge of classification algorithms, data preprocessing, class imbalance, ensemble learning, and model evaluation. It also improved my ability to interpret machine learning results and understand the limitations of predictive models.

In future projects, I would focus more on reducing false negatives, investigating data leakage, improving model performance, and maintaining organized and reproducible notebooks that clearly address project requirements.

---

## Member 2 – Kenneth Kouokam

The part of this project that stayed with me was seeing two numbers describe the same model so differently. Gradient Boosting got 97.01% of the test predictions right, but it still missed about 29 out of every 100 records labeled as diabetes-positive. Most of the records were negative, so the model could make a lot of correct predictions while still missing positive cases. When I look at a result like this again, my first question will be, “Which cases did it get wrong?”

I also have a better understanding of what a classification threshold does. In our project, the group chose a threshold of 0.65 for Gradient Boosting using the validation data. I found it helpful to think about a record with a score of 0.60. At the usual cutoff of 0.50, the model would classify it as positive. At 0.65, it would classify the same record as negative. Its score stayed the same, but the decision changed. That example helped me understand how adjusting a cutoff can reduce false alarms while also missing some positive cases.

The difference between validation and testing became clearer to me when I saw that two models placed first. The Bayesian Ensemble had the highest validation F1-score, while Gradient Boosting had the highest test F1-score at 0.8066. Both results make sense because they come from different sets of records. Validation gave the group a place to compare options and choose settings. Keeping the test data separate meant we could see how those choices held up on examples the group hadn’t used to make them.

If I continued this project, I’d start with the positive cases the model missed. I’d want to know whether many of their scores fell just below 0.65 or whether the model gave them very low scores. That distinction would help me decide what to investigate next. Cases close to the cutoff would give me a reason to study the threshold more closely on validation data. Cases far below it would make me look more carefully at what the model had learned from the available features.

---

## Member 3 – Hashim Sayed Hoosini

This final stage of our project was a major shift from data cleaning to actual model building. In our midterm, we spent all our time fixing missing values and repairing broken logic like bad BMI labels. This time, our challenge was getting six different classification algorithms to actually work together on our balanced training set. Our class split of 70% train, 15% validation, and 15% test worked perfectly. By keeping the validation and test sets completely separate before we used SMOTENC on our training data, we kept our evaluations honest and avoided any accidental data leaks.

Evaluating the individual models showed me that accuracy is a terrible metric for healthcare. For instance, when we first ran our models, standard classifiers like Logistic Regression and KNN had high overall accuracy but very poor precision. They were basically guessing "healthy" for almost everyone because of the original class imbalance. Random Forest and Gradient Boosting performed much better. This taught me that in medical machine learning, finding the minority class (the sick patients) is what actually matters, even if it means sacrificing a little bit of overall accuracy.

Finding our own classification thresholds was the most practical lesson of the whole lab. Normally, models use a default 0.5 probability cutoff to make a decision. When we manually tested different thresholds on our validation set, we saw our F1-scores improve significantly. For our top model, Gradient Boosting, shifting the threshold to 0.65 helped us balance precision and recall. It showed me that tuning model thresholds is just as important as tuning model parameters if you want to make predictions that are useful in a real hospital.

We also got to build and compare two types of ensembles using our top three models. Setting up the Soft Voting ensemble (which averages predicted probabilities) and the Bayesian ensemble (which weights models based on their validation performance) was a great exercise. Even though our individual Gradient Boosting model ended up keeping the highest overall testing F1-score of 0.8066, building the Bayesian ensemble showed me how multiple models can collaborate to reduce error rates and make our predictions more stable.

And finally, this project was a great learning experience that showed me how machine learning models can help make predictions in the real world. Our final model achieved an outstanding accuracy of 97.01% and an F1-score of 0.8066. Seeing these strong results on our testing set was very encouraging, and it taught me how useful classification metrics are for verifying model quality.

---

## Member 4 – Anavictoria Cavazos

### Individual Reflection

Working with the diabetes dataset helped me see many aspects of machine learning when working with data. I see how your data has to be 
good for your model to be good, and the data can be the line between a good model and a model that needs to be improved. Going more in 
depth, I understood more about the definition of terms and how they function or are performed in this dataset. For instance, f1-score 
combines precision and recall, giving a better idea of when showing the score, how well the model actually is when predicting. It balances 
positive case detection with false positive prevention. Then, high recall means very few positive cases are missed, and low precision 
means many of the positive predictions are actually false positives. In addition, this dataset helped me see how logistic regression can 
often give a false positive, meaning it shows moderate risk scores to those who were actually healthy. Then gradient boosting is seen that 
can actually learn from past mistakes and, by that adjusting itself to predict better. Emphasizing the idea that for this dataset gradient 
boosting was a better use than logistic regression.

Moving on to threshold, it sets the rule for the percentage that counts as ‘yes’ the person has diabetes. By default, this number is set 
at 50%, but once that number was raised to  65% and 90%, with 65 being for gradient boosting and 90 for logistic regression. This change 
was seen in the number of the f1-scores as they improved, showing a higher number. 

In our dataset, once that change was made in step 5, the f1-score for logistic regression went from .58 to .73, it improved. The same 
occurred with gradient boosting, but since it was already better at separating positive and negative cases, it did not need to be raised 
as much, with its F1-score coming later in step 7, improving  from .76 to .8066.
Now, although these improvements were made, and gradient boosting ended with a 97.01% accuracy, it still missed approximately 28.81% of 
actual diabetes cases, meaning that in a technical sense it would not be the best fit in real-world clinical setting. Now this was 
previously mentioned in our assignment, but I reiterate it because I want to emphasize what it teaches and shows. The idea it shows is 
that even though we chose this dataset for the final, when it comes to the real world and especially in the medical area and other fields 
that are serious, we want to be careful with our model’s accuracy and want to make sure it is really good because otherwise we can leave a 
huge gap for error and use a poor model where there is no room for mistakes.

Another key takeaway was seen in steps 6-8 had to do with combining the models. The results show how complexity is not always parallel to 
the idea that more is better since the ensemble methods did not necessarily beat the single model. Furthermore when comparing the 
validation and testing results it was seen that there was an F1-socre gap of only 0.0075. This shows me the importance of keeping testing 
data away to prevent data leakage and how it can be a benefit to the consistency of the model as well as seeing how well it actually 
performs. 

Overall, working with and analyzing the parts used for this dataset showed me how a model can be improved; it also showed me that every 
dataset is different, which means that what may work for one model may not work for another. With that being said, I now see the 
importance of working on the model’s performance and seeing the whole process of machine learning and how to properly use or work with it. 


## Member 5- Saimi Manasiya

### Individual Reflection

Working on this final machine learning project helped me understand how machine learning can be used to solve real-world problems, especially in the healthcare field. Before this project, I had a basic understanding of machine learning, but working with the diabetes dataset helped me understand how data is used to train models and make predictions.

One of the most important things I learned was that data preparation plays a major role in machine learning. If the data contains errors, missing values, or incorrect information, it can affect the results of the model. I also learned that preparing the data properly is just as important as selecting the right machine learning algorithm.

Another thing I learned was the difference between accuracy, precision, recall, and F1-score. Initially, I thought that a model with higher accuracy was always better. However, this project helped me understand that accuracy does not tell the complete story. Since our project was about predicting diabetes, identifying people who actually have diabetes was very important. Missing a positive case could have serious consequences.

I also learned how changing the classification threshold can affect the predictions. Our project used a threshold of 0.65 for Gradient Boosting, which helped improve its F1-score. This helped me understand that machine learning models can be adjusted to achieve a better balance between identifying positive cases and avoiding incorrect predictions.

Another interesting part of the project was comparing different machine learning models. We learned that combining multiple models does not always guarantee better results. Gradient Boosting achieved the highest testing F1-score of 0.8066, with an accuracy of 97.01%. However, it still missed some actual diabetes cases. This showed me that even a model with high accuracy has limitations and should not be considered perfect.

Overall, this project improved my understanding of how machine learning works in practical situations. I learned that choosing the right model, preparing data correctly, evaluating results, and understanding the limitations of predictions are all important parts of the machine learning process.

In future projects, I would like to improve my practical knowledge of machine learning algorithms, understand the coding process better, and learn how to build models that produce more reliable predictions. This project gave me a better understanding of machine learning and how it can be useful in solving real-world problems.


