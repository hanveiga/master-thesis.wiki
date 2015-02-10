## Task 1
**Description:** Train 1 class classifiers on several venues (picked according to specificity and data abundance). Measure likelihood of user visiting this type of venue.

**Validation procedure:** Think a bit about it, still. Maybe measure whether the user has been there or not.

**Training set:**

**Test set:**

### Results:

## Task 2
**Description:** Train regression to predict the average spending of the user based on their twitter feed.

**Validation procedure:** Measure RMSE.


**Training set:**


**Test set:**

### Results
Error Lower bound: 0    
Error Upper bound: max-min * num_users = 1116

| Model | Error | | | |
| Folds     | 10 | 20 | 30 |
| ------- |:----:| -----:|--------:| -----:|
| LinearRegression  | 11.73379  | - | -  |-  |
