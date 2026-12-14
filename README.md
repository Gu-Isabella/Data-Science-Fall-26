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
