Organization of uploaded materials:

* One notebook submitted via Zip file. To see each individual member's contribution, see ipynb files in Github.
* Our "report" is on this ReadMe, but for optimal understanding, please read text sections in the code files.
* Please include uploaded slides as part of "report" as they contain further insights.


Isabella: 
When using Ridge Regression, we received very high alpha values for each milestone. This means that there was high variability in our data, and the model imposed a high penalty the many of our independent variables (reduce coefficients to nearly 0). This could have also been done to reduce multicollinearity.

What we can take away from this step is that our data is highly noisy, and multicollinearity is a huge isssue. This is a common issue for smaller datasets. Going forward, a linear regression model is definitely not ideal. We decided to only keep variables pertaining to the performance of the overall team on an average basis. It might be appropriate to set a lower threshold to drop correlated features (easier to drop even more features) and run a multiple variable logistic regression.

I decided to pick average group productivity attributes. Using the average as opposed to the total might provide a more exact look at what a "typical" week looks like throughout this entire milestone/period of time.

There is still an issue of multicollinearity. Some cases are more obvious, for example, it makes sense that "meetingHoursAverage" is highly correlated with "inPersonMeetingHoursAverage" because a high proportion of meetings are likely in-person.
Some cases are more subtle. For example, "helpHoursAverage" having a moderately high association with "meetingHoursAverage" is more of a 2nd degree effect; perhaps teams that are more motivated in general will seek more help and hold longer meetings to produce final deliverables of higher quality.
For now, DropCorrelatedFeatures was used to help with cases of severe multicollinearity.

Given this is a small dataset, logistic regression appears to be a fairly strong predictor as all three milestones each produced accuracy scores > 0.5.
However, the accuracy of these models decreases as the milestone increases. There are multiple reasons for why this might occur; perhaps, spending more time working with the team does not necessarily increase the quality of the final deliverable on which the final grade is most dependent on (diminishing returns).

Based on the confusion matrices, it appears that the bulk of our model's mistakes are false positives (predicted A, acutally F).
It is possible that this is due to a small sample size or high multicollinearity (model has a hard time "learning" which variables are most valuable for prediction).


Tasnim Raisa: 

Comparative Analysis of Models

To determine which milestone is most effective at predicting the final SE Process grade, we compared three classification models: Logistic Regression, Decision Tree, and Random Forest across T1, T3, and T5.
We used the same 15 previously selected teamwork features for all three milestones. Each dataset was divided into 80% training data and 20% testing data, while maintaining similar proportions of A and F grades.
After training the models, we compared their performance using accuracy, precision, recall, and macro F1 scores. Since the dataset contains more A grades than F grades, using multiple evaluation metrics helped us better understand the performance of each model.

Interpretation of Results

- Logistic Regression: Achieved its highest accuracy at T1 (76.9%), followed by T3 (66.7%) and T5 (60%). This shows that prediction  accuracy decreased across later milestones.
- Decision Tree: Performed best at T1 with an accuracy of 69.2% and the highest macro F1 score among the models, indicating better balanced performance across both grade categories.
- Random Forest: Maintained an accuracy of 66.7% at both T3 and T5. However, its low macro F1 scores suggest that it struggled to predict F grades.

Conclusion

Overall, T1 showed the strongest predictive performance in our analysis. Although we might expect predictions to improve as more teamwork data becomes available, our results suggest that early teamwork behavior may already provide valuable information about final project outcomes.
However, the small sample size, unequal distribution of grades, and differences in sample sizes across milestones may have influenced these results. Therefore, we cannot definitively conclude that earlier milestones are always better predictors of final grades.
