# Inference on full dataset:

## Twitter data to predict foursquare venue type check-ins

Best classifier: Adaboost

| Venue    | Accuracy % | Precision % | Recall % | True Neg. Rate % | Relevant words |
| ------------- |:-------------|:-----|:-----|:-----|----------|
| Church   | 77.4 | 77.1 | 60.3 | 88.4| (1000, .02) (church, .09) (sea, .02) (church, .07) (handle, .02) (la, .02) (st, .02) (buena, .02) (church, .09) (mile, .02) (nike, .02) (wi, .02)|
| Wine Bar   | 73.1 | 36.1 | 25.3 | 86.8| (honda, .02) (denny, .02) (especially, .02) (games, .02) (mcdonald, .02) (wine, .02) (york, .02) (80, .02) (kitchen, .02) (manchester, .02) (oops, .02) (rack, .02) (represent, .02) (wine, .02) (york, .03) |
| Gym   | 71.0 | 63.13 | 69.0 | 72.9 | (brotheri, .02) (fitness, .03) (gym, .03) (ymca, .02) (door, .02) (fitness, .03) (gym, .03) (wine, .02) (drink, .02) (fitness, .02) (good, .02) (gym, .03) (pic, .02) (wine, .02) (ymca, .02)  |
| Gym / Fitness Center   | 71.0 | 63.13 | 69.0 | 72.9 | (brotheri, .02) (fitness, .03) (gym, .03) (ymca, .02) (door, .02) (fitness, .03) (gym, .03) (wine, .02) (drink, .02) (fitness, .02) (good, .02) (gym, .03) (pic, .02) (wine, .02) (ymca, .02)  |
| Concert Hall   | 71.0 | 63.13 | 69.0 | 72.9 | (brotheri, .02) (fitness, .03) (gym, .03) (ymca, .02) (door, .02) (fitness, .03) (gym, .03) (wine, .02) (drink, .02) (fitness, .02) (good, .02) (gym, .03) (pic, .02) (wine, .02) (ymca, .02)  |
| Theater   | 71.0 | 63.13 | 69.0 | 72.9 | (brotheri, .02) (fitness, .03) (gym, .03) (ymca, .02) (door, .02) (fitness, .03) (gym, .03) (wine, .02) (drink, .02) (fitness, .02) (good, .02) (gym, .03) (pic, .02) (wine, .02) (ymca, .02)  |
| Resort   | 71.0 | 63.13 | 69.0 | 72.9 | (brotheri, .02) (fitness, .03) (gym, .03) (ymca, .02) (door, .02) (fitness, .03) (gym, .03) (wine, .02) (drink, .02) (fitness, .02) (good, .02) (gym, .03) (pic, .02) (wine, .02) (ymca, .02)  |
| Museum   | 71.0 | 63.13 | 69.0 | 72.9 | (brotheri, .02) (fitness, .03) (gym, .03) (ymca, .02) (door, .02) (fitness, .03) (gym, .03) (wine, .02) (drink, .02) (fitness, .02) (good, .02) (gym, .03) (pic, .02) (wine, .02) (ymca, .02)  |
| Performing Arts Venue   | 71.0 | 63.13 | 69.0 | 72.9 | (brotheri, .02) (fitness, .03) (gym, .03) (ymca, .02) (door, .02) (fitness, .03) (gym, .03) (wine, .02) (drink, .02) (fitness, .02) (good, .02) (gym, .03) (pic, .02) (wine, .02) (ymca, .02)  |


Venue:  Gym / Fitness Center
194
fitness, 0.02
gym, 0.04
ipad, 0.02
nice, 0.02
salon, 0.02
spa, 0.03
worki, 0.02
workout, 0.02
ymca, 0.02
defender, 0.02
fitness, 0.03
gym, 0.03
spa, 0.02
vintage, 0.02
82, 0.02
fitness, 0.04
gym, 0.02
niece, 0.02
spa, 0.02
workout, 0.02
ymca, 0.02
[ 19.66666667   0.51388889   0.54722222   0.76858814   0.6827957 ]
Venue:  Concert Hall
162
baltimore, 0.02
blueberry, 0.02
music, 0.02
accident, 0.02
fifty, 0.03
pete, 0.02
premium, 0.02
wins, 0.02
42, 0.02
care, 0.02
concert, 0.02
logging, 0.02
message, 0.02
oil, 0.02
wins, 0.02
[ 19.           0.37867647   0.41135621   0.80917874   0.69354839]
Venue:  Theater
148
parking, 0.02
posted, 0.02
rat, 0.02
rehearsal, 0.02
theatre, 0.02
wood, 0.02
btw, 0.02
cafe, 0.02
plenty, 0.02
theatre, 0.03
twitter, 0.02
exercise, 0.02
moving, 0.02
theatre, 0.02
vista, 0.02
[ 20.33333333   0.2394528    0.40740741   0.86160777   0.67204301]
Venue:  Resort
173
2012, 0.02
airport, 0.02
crab, 0.02
hotel, 0.03
las, 0.02
resort, 0.04
bite, 0.02
dr, 0.02
experiencing, 0.02
hotel, 0.02
resort, 0.06
vista, 0.02
hotel, 0.03
marina, 0.02
resort, 0.04
[ 14.66666667   0.38967895   0.46383442   0.87293084   0.76344086]
Venue:  Museum
91
arts, 0.02
corner, 0.02
county, 0.02
duke, 0.02
got, 0.02
marion, 0.02
museum, 0.04
plaza, 0.02
result, 0.02
museum, 0.03
sat, 0.02
weather, 0.02
museum, 0.04
theatre, 0.02
weather, 0.02
[ 13.           0.20740741   0.34074074   0.90381295   0.79032258]
Venue:  Performing Arts Venue
131
arts, 0.03
pain, 0.02
pool, 0.02
sip, 0.02
troll, 0.02
golden, 0.02
heck, 0.02
neck, 0.02
pain, 0.02
dem, 0.02
du, 0.02
hoteli, 0.02
pain, 0.02
safe, 0.02
theatre, 0.03
[ 19.33333333   0.14160401   0.22121212   0.86311172   0.68817204]
Venue:  College & University
25
01, 0.02
4th, 0.03
everybody, 0.02
exam, 0.06
view, 0.02
01, 0.03
education, 0.03
exam, 0.04
fridays, 0.02
gallery, 0.02
grid, 0.02
isi, 0.02
pier, 0.02
program, 0.02
readyi, 0.02
ride, 0.02
settled, 0.03
belongs, 0.02
education, 0.02
favor, 0.02
frozen, 0.02
paper, 0.03
pm, 0.02
shake, 0.02
university, 0.02
view, 0.02
/local/virtualenvs/py2.7/lib/python2.7/site-packages/numpy/lib/nanfunctions.py:598: RuntimeWarning: Mean of empty slice
  warnings.warn("Mean of empty slice", RuntimeWarning)
[ 2.66666667  0.                 nan  1.          0.95698925]
Venue:  Vegetarian / Vegan Restaurant
94
als, 0.02
exploring, 0.02
federal, 0.02
pot, 0.02
restaurant, 0.02
sushi, 0.02
york, 0.02
2013, 0.02
anthem, 0.02
church, 0.02
foods, 0.02
polar, 0.02
restaurant, 0.02
si, 0.02
sweeti, 0.02
urban, 0.02
christ, 0.02
factory, 0.02
kitchen, 0.02
polar, 0.02
shop, 0.02
sweeti, 0.02
teach, 0.02
union, 0.02
veggie, 0.02
voted, 0.02
[ 13.66666667   0.13425926   0.18253968   0.87253752   0.77956989]

## Twitter + Instagram data to predict foursquare venue type check-ins

| Venue    | Accuracy % | Precision % | Recall % | True Neg. Rate % | Relevant words |
| ------------- |:-------------|:-----|:-----|:-----|----------|
| Church   | 77.4 | 77.1 | 60.3 | 88.4| (1000, .02) (church, .09) (sea, .02) (church, .07) (handle, .02) (la, .02) (st, .02) (buena, .02) (church, .09) (mile, .02) (nike, .02) (wi, .02)|
| Wine Bar   | 73.1 | 36.1 | 25.3 | 86.8| (honda, .02) (denny, .02) (especially, .02) (games, .02) (mcdonald, .02) (wine, .02) (york, .02) (80, .02) (kitchen, .02) (manchester, .02) (oops, .02) (rack, .02) (represent, .02) (wine, .02) (york, .03) |
| Gym   | 71.0 | 63.13 | 69.0 | 72.9 | (brotheri, .02) (fitness, .03) (gym, .03) (ymca, .02) (door, .02) (fitness, .03) (gym, .03) (wine, .02) (drink, .02) (fitness, .02) (good, .02) (gym, .03) (pic, .02) (wine, .02) (ymca, .02)  |
| Gym / Fitness Center   | 71.0 | 63.13 | 69.0 | 72.9 | (brotheri, .02) (fitness, .03) (gym, .03) (ymca, .02) (door, .02) (fitness, .03) (gym, .03) (wine, .02) (drink, .02) (fitness, .02) (good, .02) (gym, .03) (pic, .02) (wine, .02) (ymca, .02)  |
| Concert Hall   | 71.0 | 63.13 | 69.0 | 72.9 | (brotheri, .02) (fitness, .03) (gym, .03) (ymca, .02) (door, .02) (fitness, .03) (gym, .03) (wine, .02) (drink, .02) (fitness, .02) (good, .02) (gym, .03) (pic, .02) (wine, .02) (ymca, .02)  |
| Theater   | 71.0 | 63.13 | 69.0 | 72.9 | (brotheri, .02) (fitness, .03) (gym, .03) (ymca, .02) (door, .02) (fitness, .03) (gym, .03) (wine, .02) (drink, .02) (fitness, .02) (good, .02) (gym, .03) (pic, .02) (wine, .02) (ymca, .02)  |
| Resort   | 71.0 | 63.13 | 69.0 | 72.9 | (brotheri, .02) (fitness, .03) (gym, .03) (ymca, .02) (door, .02) (fitness, .03) (gym, .03) (wine, .02) (drink, .02) (fitness, .02) (good, .02) (gym, .03) (pic, .02) (wine, .02) (ymca, .02)  |
| Museum   | 71.0 | 63.13 | 69.0 | 72.9 | (brotheri, .02) (fitness, .03) (gym, .03) (ymca, .02) (door, .02) (fitness, .03) (gym, .03) (wine, .02) (drink, .02) (fitness, .02) (good, .02) (gym, .03) (pic, .02) (wine, .02) (ymca, .02)  |
| Performing Arts Venue   | 71.0 | 63.13 | 69.0 | 72.9 | (brotheri, .02) (fitness, .03) (gym, .03) (ymca, .02) (door, .02) (fitness, .03) (gym, .03) (wine, .02) (drink, .02) (fitness, .02) (good, .02) (gym, .03) (pic, .02) (wine, .02) (ymca, .02)  |


Venue:  Gym / Fitness Center
194
fitness, 0.02
gym, 0.04
ipad, 0.02
nice, 0.02
salon, 0.02
spa, 0.03
worki, 0.02
workout, 0.02
ymca, 0.02
defender, 0.02
fitness, 0.03
gym, 0.03
spa, 0.02
vintage, 0.02
82, 0.02
fitness, 0.04
gym, 0.02
niece, 0.02
spa, 0.02
workout, 0.02
ymca, 0.02
[ 19.66666667   0.51388889   0.54722222   0.76858814   0.6827957 ]
Venue:  Concert Hall
162
baltimore, 0.02
blueberry, 0.02
music, 0.02
accident, 0.02
fifty, 0.03
pete, 0.02
premium, 0.02
wins, 0.02
42, 0.02
care, 0.02
concert, 0.02
logging, 0.02
message, 0.02
oil, 0.02
wins, 0.02
[ 19.           0.37867647   0.41135621   0.80917874   0.69354839]
Venue:  Theater
148
parking, 0.02
posted, 0.02
rat, 0.02
rehearsal, 0.02
theatre, 0.02
wood, 0.02
btw, 0.02
cafe, 0.02
plenty, 0.02
theatre, 0.03
twitter, 0.02
exercise, 0.02
moving, 0.02
theatre, 0.02
vista, 0.02
[ 20.33333333   0.2394528    0.40740741   0.86160777   0.67204301]
Venue:  Resort
173
2012, 0.02
airport, 0.02
crab, 0.02
hotel, 0.03
las, 0.02
resort, 0.04
bite, 0.02
dr, 0.02
experiencing, 0.02
hotel, 0.02
resort, 0.06
vista, 0.02
hotel, 0.03
marina, 0.02
resort, 0.04
[ 14.66666667   0.38967895   0.46383442   0.87293084   0.76344086]
Venue:  Museum
91
arts, 0.02
corner, 0.02
county, 0.02
duke, 0.02
got, 0.02
marion, 0.02
museum, 0.04
plaza, 0.02
result, 0.02
museum, 0.03
sat, 0.02
weather, 0.02
museum, 0.04
theatre, 0.02
weather, 0.02
[ 13.           0.20740741   0.34074074   0.90381295   0.79032258]
Venue:  Performing Arts Venue
131
arts, 0.03
pain, 0.02
pool, 0.02
sip, 0.02
troll, 0.02
golden, 0.02
heck, 0.02
neck, 0.02
pain, 0.02
dem, 0.02
du, 0.02
hoteli, 0.02
pain, 0.02
safe, 0.02
theatre, 0.03
[ 19.33333333   0.14160401   0.22121212   0.86311172   0.68817204]
Venue:  College & University
25
01, 0.02
4th, 0.03
everybody, 0.02
exam, 0.06
view, 0.02
01, 0.03
education, 0.03
exam, 0.04
fridays, 0.02
gallery, 0.02
grid, 0.02
isi, 0.02
pier, 0.02
program, 0.02
readyi, 0.02
ride, 0.02
settled, 0.03
belongs, 0.02
education, 0.02
favor, 0.02
frozen, 0.02
paper, 0.03
pm, 0.02
shake, 0.02
university, 0.02
view, 0.02
/local/virtualenvs/py2.7/lib/python2.7/site-packages/numpy/lib/nanfunctions.py:598: RuntimeWarning: Mean of empty slice
  warnings.warn("Mean of empty slice", RuntimeWarning)
[ 2.66666667  0.                 nan  1.          0.95698925]
Venue:  Vegetarian / Vegan Restaurant
94
als, 0.02
exploring, 0.02
federal, 0.02
pot, 0.02
restaurant, 0.02
sushi, 0.02
york, 0.02
2013, 0.02
anthem, 0.02
church, 0.02
foods, 0.02
polar, 0.02
restaurant, 0.02
si, 0.02
sweeti, 0.02
urban, 0.02
christ, 0.02
factory, 0.02
kitchen, 0.02
polar, 0.02
shop, 0.02
sweeti, 0.02
teach, 0.02
union, 0.02
veggie, 0.02
voted, 0.02
[ 13.66666667   0.13425926   0.18253968   0.87253752   0.77956989]

# Progressive prediction:
Classifier: Adaboost
Inference from Twitter to Foursquare

Some seem to work...

Some seem a lot worse...

One reason could be that because there are a lot more negatives than positives, the first few predictions will give majority 0's, so by default the accuracy will be better. Need to plot the other curves.

Classifier: Adaboost
Inference from Twitter + Instagram to Foursquare

# Quantifying the value of information:
1. Which tweet contains more information? 
The one that will contain the words / features which our classifier prefers for a given task. 

2. Quantify the value of the tweet / profile using recommender systems. For instance, imagine we have a set of ads to show - like, ads about bars, gyms, etc. How do we rank the ads such that the user is more likely to click. The user is more likely to click if he indeed attends this type of venues. 
How would this work?

1. Present ads. Is the user likely to click? (i.e. have they visited these places)
2. Introduce information about the user to recommender system
3. Rerank ads and present them to user. Is the user going to click on them? Record the number of clicks.
4. Introduce more information about the user to rerank ads.
5. When is the ranking most effective?

User loses privacy when, by introducing more information about the user, the system can make better recommendations. The monetary value associated to this is whether the ad is likely to get clicked or not.

User is private when, even introducing most information, the recommender system performs equal to the average user or equal to the beginning.
