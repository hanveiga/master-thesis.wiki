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





---

American Restaurant
245
[ 8.3         0.94523418  0.7709147   0.14107143  0.74517045]
Venue:  Bar
239
10
[ 9.2         0.90920544  0.75903861  0.21103896  0.71714015]
Venue:  Coffee Shop
229
10
[ 10.7          0.86011153   0.72596491   0.22748737   0.67045455]
Venue:  Café
222
10
[ 12.8          0.8389911    0.6714224    0.10550325   0.60653409]
Venue:  Burger Joint
199
10
[ 13.2          0.78319905   0.63955224   0.28666209   0.59356061]
Venue:  Pizza Place
198
10
[ 14.2          0.73652882   0.61980565   0.29419656   0.56316288]
Venue:  Hotel
196
10
[ 14.           0.76090003   0.624532     0.30105381   0.56969697]
Venue:  Restaurant
190
10
[ 14.4          0.68556065   0.61238902   0.38661325   0.55719697]
Venue:  Breakfast Spot
173
10
[ 14.5          0.64927539   0.56928514   0.45345178   0.55435606]
Venue:  Mall
173
10
[ 12.7          0.60860717   0.63233086   0.59679837   0.60909091]
Venue:  Italian Restaurant
166
10
[ 17.3          0.61067577   0.4827233    0.31977941   0.46827652]
Venue:  Movie Theater
165
10
[ 16.6          0.57987358   0.49987893   0.39602133   0.48910985]
Venue:  Mexican Restaurant
165
10
[ 12.6          0.72624373   0.59041999   0.49116597   0.61164773]
Venue:  General Entertainment
164
10
[ 13.           0.5591225    0.60167088   0.63875817   0.59971591]
Venue:  Fast Food Restaurant
158
10
[ 15.4          0.49584663   0.50663381   0.54815553   0.52556818]
Venue:  Building
158
10
[ 15.4          0.48941494   0.51443223   0.55705543   0.52585227]
Venue:  Department Store
157
10
[ 16.           0.44513225   0.4979345    0.56607345   0.50823864]
Venue:  Music Venue
156
10
[ 14.3          0.58074326   0.53585827   0.54401584   0.56003788]
Venue:  Airport
155
10
[ 14.8          0.50258496   0.52502914   0.58880881   0.54412879]
Venue:  Park
152
10
[ 16.1          0.40896868   0.47376068   0.588761     0.50454545]
Venue:  Asian Restaurant
152
10
[ 15.           0.46512552   0.5034145    0.60246212   0.53806818]
Venue:  Office
150
10
[ 16.3          0.50331548   0.46136933   0.49960668   0.49857955]
Venue:  Sandwich Place
146
10
[ 15.1          0.47415183   0.48931575   0.588597     0.53560606]
Venue:  Event Space
145
10
[ 15.7          0.52605806   0.48151656   0.52652254   0.51609848]
Venue:  Multiplex
143
10
[ 15.4          0.42790076   0.46393001   0.61135175   0.52537879]
Venue:  Grocery Store
143
10
[ 15.           0.49369721   0.47277164   0.58119553   0.53901515]
Venue:  Bakery
143
10
[ 16.           0.41898205   0.43491841   0.58548918   0.50710227]
Venue:  Pub
141
10
[ 15.           0.46410201   0.45480339   0.58191369   0.53787879]
Venue:  Seafood Restaurant
136
10
[ 15.9          0.33608059   0.41896825   0.63833408   0.51060606]
Venue:  Steakhouse
133
10
[ 14.8          0.45376836   0.46522678   0.62980419   0.54441288]
Venue:  BBQ Joint
124
10
[ 15.1          0.31131868   0.38049256   0.67394086   0.53532197]
Venue:  Home (private)
123
10
[ 13.1          0.33833342   0.49981685   0.77532363   0.5969697 ]
Venue:  Sports Bar
123
10
[ 12.8          0.47388889   0.48974747   0.69583937   0.60587121]
Venue:  Sushi Restaurant
122
10
[ 12.8          0.3134768    0.48563492   0.78816225   0.60625   ]
Venue:  Other Great Outdoors
121
10
[ 13.8          0.26779221   0.41165584   0.77196898   0.57556818]
Venue:  Chinese Restaurant
121
10
[ 13.7          0.23318085   0.41247475   0.79241845   0.57869318]
Venue:  Japanese Restaurant
120
10
[ 13.4          0.22108947   0.41080808   0.81081643   0.58806818]
Venue:  Lounge
120
10
[ 13.7          0.42468989   0.44070707   0.67197685   0.57859848]
Venue:  Neighborhood
119
10
[ 12.4          0.27639666   0.46674603   0.81392055   0.61808712]
Venue:  Diner
117
10
[ 13.4          0.2295621    0.36425325   0.79077161   0.58825758]

