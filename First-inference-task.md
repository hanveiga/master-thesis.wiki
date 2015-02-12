## Task 1
**Description:** Train 1 class classifiers on several venues (picked according to specificity and data abundance). Given a twitter timeline, predict whether the user visits this type of venues of not. (Whether a check in in this type of venue has been observed).   
Several venue types were chosen manually, where the venue types that can, in a way, describe behaviour or interest of the user. For instance, if user goes to Art museums, maybe the user has an interest in art, if user checks in to university, they may be associated to university, if user checkins into Night clubs, they might like to go out at night. Conversely, knowing whether a user is likely to visit "Food" type venue doesn't give us much information about their interests/ behaviour because majority of the users do that. These are purely speculative choices and in addition, the number of raw checkins observed were also a key reason to choose these particular type of venues, because if there are too little checkins in our dataset, there's probably little to be learned there.

**Validation procedure:** If user has checkedin in this type of venue or not.

### Results:

Nightclub
Music Venue
High School
Vegetarian / Vegan Restaurant AND Vegetarian

Gym / Fitness Center   
[error, recall, precision, truenegrate, accuracy]   

#### Gaussian NaiveBayes with full hashtag corpus
**Gym:**     



| Folds | Error (raw) | Recall % | Precision % | True Neg Rate % | Accuracy % |
| ------- |:----:| -----:|--------:| -----:|----:|
| 10  | 10.8 | 21.96% | 39.18 % | 84.14 %  | 66.76 % |
| 20  |   | - | -  |-  | |
| 40  |   | - | -  |-  | |
| 100  |   | - | -  |-  | |

## Task 2
**Description:** Train regression to predict the average spending of the user based on their twitter feed.

**Validation procedure:** Measure RMSE.

### Results
Error Lower bound: 0    
Error Upper bound: max-min * num_test_users = 25*3 = 75

| Model | Error (10 folds) | | | |
| ------- |:----:| -----:|--------:| -----:|
| LinearRegression  | 11.73379  | - | -  |-  |

### Observations
Loss function for task 2 should be adjusted. Even if it looks like there's a "small" error - missed by 0.5 - it's actually a lot. Weight the error more, or have an "exponential type" error (or something).