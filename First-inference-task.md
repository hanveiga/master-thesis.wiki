## Task 1
**Description:** Train 1 class classifiers on several venues (picked according to specificity and data abundance). Given a twitter timeline, predict whether the user visits this type of venues of not. (Whether a check in in this type of venue has been observed).   
Several venue types were chosen manually, where the venue types that can, in a way, describe behaviour or interest of the user. For instance, if user goes to Art museums, maybe the user has an interest in art, if user checks in to university, they may be associated to university, if user checkins into Night clubs, they might like to go out at night. Conversely, knowing whether a user is likely to visit "Food" type venue doesn't give us much information about their interests/ behaviour because majority of the users do that. These are purely speculative choices and in addition, the number of raw checkins observed were also a key reason to choose these particular type of venues, because if there are too little checkins in our dataset, there's probably little to be learned there.

**Validation procedure:** If user has checkedin in this type of venue or not.

### Results:

Nightclub
Music Venue
High School
Vegetarian / Vegan Restaurant AND Vegetarian

#### Gaussian NaiveBayes with full hashtag corpus
**Gym / Fitness Center:**     

| Folds | Recall % | Precision % | True Neg Rate % | Accuracy % |
| ------- |:-----:|--------:| -----:|----:|
| 10  | 21.96% | 39.18 % | 84.14 %  | 66.76 % |
| 20  | 22.68% | 40.43%  | 83.80 %  | 66.69 % |
| 40  |  20.99% | 43.51 %| 83.59% | 67.26% |



## Task 2
**Description:** Train regression to predict the average spending of the user based on their twitter feed.

**Validation procedure:** Measure RMSE.

### Results
Error Lower bound: 0    
RMSE Upper bound: sqrt((max-min)^9 * num_test_users)

### Linear regression     

| Folds | Error % of upper bound | 
| ------- |-----:|
| 10  | 29.90% |
| 20  | 27.13% |
| 40  |  24.55% |
| 100  | 20.49% |


### Observations
Loss function for task 2 should be adjusted. Even if it looks like there's a "small" error - missed by 0.5 - it's actually a lot. Weight the error more, or have an "exponential type" error (or something).

## Task 3
Start with a short amount of hashtags and increment the hashtags and measure improvement of the prediction of whether the user is likely to visit different type of venues. 

1. Train multiple binary classifiers for venue type. E.g. Vegan Restaurants, Gym, High School, etc.
1.1. Use heuristic to find places with enough check-ins and enough users checking in

2. Take test users and truncate their hashtags vector. Predict the likelihood of them visiting the places. Increase the truncated vector, predict again, etc... See if prediction becomes more accurate as we introduce more hashtags. Plot overall error, per user and mean accross all test users.

## Task 3: Dab into Progressive prediction
**Setup:**
0. Built heuristic to find venues which are most visited in the user universe.
1. Train several the classifiers as in task 1 - 20 most visited venues, for instance.   
2. For the test cases, truncate the hashtag vector
3. Make prediction vector (each entry i attains value 0 or 1, whether user goes to venue type i) - record error
4. Increment hashtag vector
5. Predict and record error
6. Repeat until we recover the full hashtag vector

We hope to see if accuracy increases as we add more information.

The first plots we get are terrible:

![](https://dl.dropboxusercontent.com/u/7825087/thesis/pics/looks_bad.png)

![](https://dl.dropboxusercontent.com/u/7825087/thesis/pics/looks_less_bad.png)

![](https://dl.dropboxusercontent.com/u/7825087/thesis/pics/err.png)

Why is this so awful? My main hipothesis is that probably because our classifiers were not so good in the first place. Secondly, we probably don't have enough data - as in, maybe the hashtag universe is so sparse there's very little overlap between each user's usage of hashtags. 

What do?
1. Try to get train better classifiers. Do feature engineering, consider not just using hashtags (Although that seemed to be a nice thing...)
2. Choose the venues to build the classifiers on in a better way - incorporate the hierachical categories of the places.
