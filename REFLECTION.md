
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

## Member 2 – [Full Name]

### Individual Reflection

---

## Member 3 – [Full Name]

### Individual Reflection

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


---

## Member 5 – [Full Name]

### Individual Reflection

