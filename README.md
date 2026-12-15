Organization of uploaded materials:

* One notebook submitted via Zip file. To see each individual member's contribution, see ipynb files in Github.
* Our "report" is on this ReadMe, but for optimal understanding, please read text sections in the code files.
* Please include uploaded slides as part of "report" as they contain further insights.

Carol Wu:
Importing the data as the first step. We have chosen to use three milestones as these are the most important steps of the process and have omitted the ones inbetween.
Let's start by looking at the dataset and see the distribution of different teams that we have.
I wanted to explore the average number of hours each group put in, as I thought it would be relevant to our question.
I then broke down the number of hours that each team spent doing each type of task. This would give us some insight into how the teams compare with each other. I also split this up between A and Fs to get insight on if there was a clear difference in outcome by how teams split time. This was ran for M1 and M5 to see if there were any differences.
I wanted to get the distributions of each team makeup more in detail, so I visualized the differences between each team and split them by if they got an A or F. Help from Geminai Ai was used to create the graph: creating the labels to put on the bars, plotting four charts side by side.
Looking at the Milestone 1 dataset first, here is a correlation matrix to take a look at what features overlap the most with each other.
We can see the area on the lower right of the grid has a lot of correlation with each other. Looking at the variable names, we see that these features all have something to do with commit messages, so this makes sense. Some features like 'commitCount' and 'uniqueCommitCount' basically have a correlation value of 1 and are identical. Looking at the top left, there is also some scattered correlation as all of those features relate to hours that the team worked on the project, and it has some high correlation spots as well.
This matrix for milestone 3 looks pretty much identical to that for milestone 1. They have high correlation in the same spots, those being hours worked on the project and commit messages.
Milestone 5 is the Final Delivery step of the project this dataset was tracking, with this correlation matrix, we see a jump in how much all of the features are correlated all of a sudden. This is especially true with the upper left area with all the variables related to meeting time.
Before we do anything to the features, lets split the test and training sets first.
After splitting the dataset, we can scale the datasets so that when we do feature selection, the features with bigger values don't overpower the smaller ones.
After scaling, we can do the feature selection. As we saw from above in the correlation matrices, there are a lot of correlated variables, and even some with a correlation value of almost 1.
After dropping the variables with a threshold of 0.9, we need to scale the weight of each each according to their collinearity. For this step, we used Ridge regression as it doesn't drop any more features and only scales them.

To prevent multicolinearity from impacting our models, we Googled "how to remove highly correlated variables in python" as we didn't cover this handling techniques extensively in class.

It suggested we use "DropCorrelatedFeatures" (see code below). DropCorrelatedFeatures is a feature selection function that groups together highly correlated variables. It then allows us to drop variables that have a correlation above a specified threshold. We chose to use Pearson R2, and drop any features.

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
