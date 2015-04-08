# Inference on full dataset:

## Twitter data to predict foursquare venue type check-ins

Best classifier: Adaboost

| Venue    | Accuracy % | Precision % | Recall % | True Neg. Rate % | Relevant words |
| ------------- |:-------------|:-----|:-----|:-----|----------|
| Church   | 77.4 | 77.1 | 60.3 | 88.4| (1000, .02) (church, .09) (sea, .02) (church, .07) (handle, .02) (la, .02) (st, .02) (buena, .02) (church, .09) (mile, .02) (nike, .02) (wi, .02)|
| Wine Bar   | 73.1 | 36.1 | 25.3 | 86.8| (honda, .02) (denny, .02) (especially, .02) (games, .02) (mcdonald, .02) (wine, .02) (york, .02) (80, .02) (kitchen, .02) (manchester, .02) (oops, .02) (rack, .02) (represent, .02) (wine, .02) (york, .03) |
| Gym   | 71.0 | 63.13 | 69.0 | 72.9 | (brotheri, .02) (fitness, .03) (gym, .03) (ymca, .02) (door, .02) (fitness, .03) (gym, .03) (wine, .02) (drink, .02) (fitness, .02) (good, .02) (gym, .03) (pic, .02) (wine, .02) (ymca, .02)  |
| Gym / Fitness Center   | 68.0 | 54.7 | 51.4 | 76.85 | fitness, 0.02 gym, .04 ipad, .02 nice, .02 salon, .02 spa, .03 worki, .02 workout, .02 ymca, .02 defender, .02 fitness, .03 gym, .03 spa, .02 vintage, .02 82, .02 fitness, .04 gym, .02 niece, .02 spa, .02 workout, .02 ymca, .02  |

### No oversampling

| Venue | Accuracy % | Precision % | Recall % | True Neg. Rate % | 
| ------------- |:-------------|:-----|:-----|:-----|
| City | 0.68 | 0.53| 0.46| 0.79 | 
| Automotive Shop | 0.66 | 0.44| 0.37| 0.79 | 
| Concert Hall | 0.70 | 0.38| 0.34| 0.82 | 
| Cocktail Bar | 0.69 | 0.50| 0.40| 0.81 | 
| Gastropub | 0.66 | 0.47| 0.45| 0.76 | 
| Museum | 0.71 | 0.48| 0.40| 0.82 | 
| Wine Bar | 0.74 | 0.43| 0.32| 0.87 | 
| Spiritual Center | 0.72 | 0.72| 0.56| 0.84 | 
| Lounge | 0.65 | 0.52| 0.45| 0.77 | 
| Performing Arts Venue | 0.63 | 0.54| 0.42| 0.77 | 
| Residential Building (Apartment / Condo) | 0.73 | 0.43| 0.34| 0.86 | 
| Dessert Shop | 0.66 | 0.40| 0.33| 0.79 | 
| Beach | 0.74 | 0.45| 0.25| 0.90 | 
| Brewery | 0.74 | 0.62| 0.52| 0.84 | 
| Home (private) | 0.66 | 0.58| 0.41| 0.81 | 
| Gym | 0.71 | 0.63| 0.64| 0.75 | 
| Furniture / Home Store | 0.72 | 0.49| 0.30| 0.87 | 
| Supermarket | 0.73 | 0.63| 0.54| 0.83 | 
| Train Station | 0.81 | 0.72| 0.45| 0.93 | 
| Miscellaneous Shop | 0.65 | 0.51| 0.48| 0.73 | 
| Japanese Restaurant | 0.70 | 0.47| 0.47| 0.78 | 
| Deli / Bodega | 0.74 | 0.57| 0.48| 0.85 | 
| Sushi Restaurant | 0.67 | 0.47| 0.55| 0.73 | 
| Other Great Outdoors | 0.64 | 0.48| 0.46| 0.73 | 
| Drugstore / Pharmacy | 0.76 | 0.62| 0.51| 0.88 | 
| School | 0.68 | 0.50| 0.46| 0.78 | 
| Gas Station / Garage | 0.75 | 0.60| 0.48| 0.87 | 
| Plaza | 0.73 | 0.40| 0.25| 0.88 | 
| New American Restaurant | 0.69 | 0.44| 0.31| 0.84 | 
| Nightclub | 0.69 | 0.42| 0.41| 0.79 | 
| Beer Garden | 0.67 | 0.33| 0.23| 0.82 | 
| Electronics Store | 0.72 | 0.52| 0.36| 0.86 | 
| Ice Cream Shop | 0.60 | 0.40| 0.36| 0.73 | 
| Sports Bar | 0.68 | 0.56| 0.59| 0.73 | 
| Neighborhood | 0.64 | 0.48| 0.38| 0.78 | 
| Doctor's Office | 0.70 | 0.36| 0.30| 0.84 | 
| Resort | 0.77 | 0.51| 0.42| 0.88 | 
| Taco Place | 0.69 | 0.48| 0.41| 0.79 | 
| Church | 0.74 | 0.70| 0.57| 0.85 | 
| Salon / Barbershop | 0.66 | 0.54| 0.47| 0.76 | 

### Oversampling minority class to have 35%

| Venue | Accuracy | Precision | Recall  | True Neg. Rate | 
| ------------- |:-------------|:-----|:-----|:-----|
| City | 0.68 | 0.53| 0.41| 0.81 |
| Automotive Shop | 0.70 | 0.46| 0.37| 0.83 |
| Concert Hall | 0.69 | 0.34| 0.22| 0.85 |
| Cocktail Bar | 0.71 | 0.57| 0.48| 0.83 |
| Gastropub | 0.68 | 0.49| 0.33| 0.84 |
| Museum | 0.72 | 0.50| 0.37| 0.85 |
| Wine Bar | 0.72 | 0.48| 0.35| 0.86 |
| Spiritual Center | 0.70 | 0.62| 0.46| 0.84 |
| Lounge | 0.70 | 0.59| 0.54| 0.80 |
| Performing Arts Venue | 0.63 | 0.47| 0.34| 0.79 |
| Residential Building (Apartment / Condo) | 0.70 | 0.34| 0.25| 0.85 |
| Dessert Shop | 0.66 | 0.45| 0.36| 0.79 |
| Beach | 0.69 | 0.33| 0.20| 0.86 |
| Brewery | 0.74 | 0.60| 0.48| 0.85 |
| Home (private) | 0.62 | 0.48| 0.38| 0.76 |
| Gym | 0.66 | 0.53| 0.43| 0.78 |
| Furniture / Home Store | 0.70 | 0.38| 0.26| 0.85 |
| Supermarket | 0.73 | 0.62| 0.54| 0.83 |
| Train Station | 0.76 | 0.54| 0.45| 0.86 |
| Miscellaneous Shop | 0.67 | 0.53| 0.44| 0.79 |
| Japanese Restaurant | 0.68 | 0.51| 0.42| 0.81 |
| Deli / Bodega | 0.73 | 0.50| 0.41| 0.85 |
| Sushi Restaurant | 0.69 | 0.56| 0.45| 0.81 |
| Other Great Outdoors | 0.62 | 0.48| 0.38| 0.76 |
| Drugstore / Pharmacy | 0.79 | 0.64| 0.51| 0.89 |
| School | 0.68 | 0.48| 0.40| 0.81 |
| Gas Station / Garage | 0.75 | 0.59| 0.43| 0.88 |
| Plaza | 0.74 | 0.46| 0.30| 0.88 |
| New American Restaurant | 0.74 | 0.49| 0.39| 0.86 |
| Nightclub | 0.71 | 0.59| 0.46| 0.84 |
| Beer Garden | 0.71 | 0.40| 0.32| 0.84 |
| Electronics Store | 0.72 | 0.43| 0.27| 0.87 |
| Ice Cream Shop | 0.66 | 0.48| 0.34| 0.81 |
| Sports Bar | 0.68 | 0.57| 0.53| 0.77 |
| Neighborhood | 0.59 | 0.43| 0.38| 0.71 |
| Doctor's Office | 0.70 | 0.41| 0.29| 0.85 |
| Resort | 0.76 | 0.59| 0.45| 0.88 |
| Taco Place | 0.69 | 0.49| 0.45| 0.80 |
| Church | 0.76 | 0.64| 0.57| 0.85 |
| Salon / Barbershop | 0.67 | 0.53| 0.41| 0.81 |

### Oversampling minority class 40%

| Venue | Accuracy | Precision | Recall  | True Neg. Rate |
| ------------- |:-------------|:-----|:-----|:-----| 
| City | 0.63 | 0.45| 0.41| 0.75 |
| Automotive Shop | 0.67 | 0.40| 0.34| 0.80 |
| Concert Hall | 0.68 | 0.36| 0.26| 0.83 |
| Cocktail Bar | 0.66 | 0.49| 0.46| 0.76 |
| Gastropub | 0.68 | 0.49| 0.40| 0.81 |
| Museum | 0.68 | 0.40| 0.33| 0.81 |
| Wine Bar | 0.73 | 0.47| 0.33| 0.87 |
| Spiritual Center | 0.68 | 0.59| 0.50| 0.80 |
| Lounge | 0.70 | 0.58| 0.53| 0.79 |
| Performing Arts Venue | 0.65 | 0.49| 0.40| 0.78 |
| Residential Building (Apartment / Condo) | 0.70 | 0.36| 0.25| 0.84 |
| Dessert Shop | 0.69 | 0.51| 0.37| 0.83 |
| Beach | 0.71 | 0.34| 0.21| 0.88 |
| Brewery | 0.68 | 0.47| 0.37| 0.82 |
| Home (private) | 0.64 | 0.52| 0.46| 0.75 |
| Gym | 0.67 | 0.53| 0.48| 0.77 |
| Furniture / Home Store | 0.68 | 0.34| 0.24| 0.84 |
| Supermarket | 0.71 | 0.58| 0.50| 0.81 |
| Train Station | 0.75 | 0.52| 0.38| 0.88 |
| Miscellaneous Shop | 0.66 | 0.53| 0.44| 0.78 |
| Japanese Restaurant | 0.67 | 0.49| 0.41| 0.79 |
| Deli / Bodega | 0.72 | 0.49| 0.39| 0.85 |
| Sushi Restaurant | 0.68 | 0.54| 0.48| 0.79 |
| Other Great Outdoors | 0.62 | 0.48| 0.44| 0.73 |
| Drugstore / Pharmacy | 0.79 | 0.65| 0.53| 0.89 |
| School | 0.69 | 0.48| 0.33| 0.84 |
| Gas Station / Garage | 0.75 | 0.57| 0.47| 0.86 |
| Plaza | 0.72 | 0.41| 0.28| 0.86 |
| New American Restaurant | 0.72 | 0.46| 0.40| 0.84 |
| Nightclub | 0.71 | 0.56| 0.47| 0.82 |
| Beer Garden | 0.68 | 0.30| 0.26| 0.83 |
| Electronics Store | 0.72 | 0.45| 0.38| 0.84 |
| Ice Cream Shop | 0.67 | 0.49| 0.41| 0.80 |
| Sports Bar | 0.66 | 0.53| 0.47| 0.76 |
| Neighborhood | 0.63 | 0.50| 0.43| 0.76 |
| Doctor's Office | 0.71 | 0.42| 0.35| 0.84 |
| Resort | 0.76 | 0.58| 0.48| 0.87 |
| Taco Place | 0.70 | 0.50| 0.42| 0.82 |
| Church | 0.74 | 0.61| 0.53| 0.84 |
| Salon / Barbershop | 0.66 | 0.53| 0.41| 0.80 |

### Oversampling minority class 45%

| Venue | Accuracy | Precision | Recall  | True Neg. Rate |
| ------------- |:-------------|:-----|:-----|:-----| 
| City | 0.63 | 0.45| 0.41| 0.75 |
| Automotive Shop | 0.67 | 0.40| 0.34| 0.80 |
| Concert Hall | 0.68 | 0.36| 0.26| 0.83 |
| Cocktail Bar | 0.66 | 0.49| 0.46| 0.76 |
| Gastropub | 0.68 | 0.49| 0.40| 0.81 |
| Museum | 0.68 | 0.40| 0.33| 0.81 |
| Wine Bar | 0.73 | 0.47| 0.33| 0.87 |
| Spiritual Center | 0.68 | 0.59| 0.50| 0.80 |
| Lounge | 0.70 | 0.58| 0.53| 0.79 |
| Performing Arts Venue | 0.65 | 0.49| 0.40| 0.78 |
| Residential Building (Apartment / Condo) | 0.70 | 0.36| 0.25| 0.84 |
| Dessert Shop | 0.69 | 0.51| 0.37| 0.83 |
| Beach | 0.71 | 0.34| 0.21| 0.88 |
| Brewery | 0.68 | 0.47| 0.37| 0.82 |
| Home (private) | 0.64 | 0.52| 0.46| 0.75 |
| Gym | 0.67 | 0.53| 0.48| 0.77 |
| Furniture / Home Store | 0.68 | 0.34| 0.24| 0.84 |
| Supermarket | 0.71 | 0.58| 0.50| 0.81 |
| Train Station | 0.75 | 0.52| 0.38| 0.88 |
| Miscellaneous Shop | 0.66 | 0.53| 0.44| 0.78 |
| Japanese Restaurant | 0.67 | 0.49| 0.41| 0.79 |
| Deli / Bodega | 0.72 | 0.49| 0.39| 0.85 |
| Sushi Restaurant | 0.68 | 0.54| 0.48| 0.79 |
| Other Great Outdoors | 0.62 | 0.48| 0.44| 0.73 |
| Drugstore / Pharmacy | 0.79 | 0.65| 0.53| 0.89 |
| School | 0.69 | 0.48| 0.33| 0.84 |
| Gas Station / Garage | 0.75 | 0.57| 0.47| 0.86 |
| Plaza | 0.72 | 0.41| 0.28| 0.86 |
| New American Restaurant | 0.72 | 0.46| 0.40| 0.84 |
| Nightclub | 0.71 | 0.56| 0.47| 0.82 |
| Beer Garden | 0.68 | 0.30| 0.26| 0.83 |
| Electronics Store | 0.72 | 0.45| 0.38| 0.84 |
| Ice Cream Shop | 0.67 | 0.49| 0.41| 0.80 |
| Sports Bar | 0.66 | 0.53| 0.47| 0.76 |
| Neighborhood | 0.63 | 0.50| 0.43| 0.76 |
| Doctor's Office | 0.71 | 0.42| 0.35| 0.84 |
| Resort | 0.76 | 0.58| 0.48| 0.87 |
| Taco Place | 0.70 | 0.50| 0.42| 0.82 |
| Church | 0.74 | 0.61| 0.53| 0.84 |
| Salon / Barbershop | 0.66 | 0.53| 0.41| 0.80 |
(py2.7)[hmaria@cab-e81-36 master-thesis]$ python explore_pickles.py 
| Venue | Accuracy | Precision | Recall  | True Neg. Rate | 
| City | 0.65 | 0.47| 0.39| 0.78 |
| Automotive Shop | 0.68 | 0.44| 0.39| 0.80 |
| Concert Hall | 0.69 | 0.38| 0.28| 0.83 |
| Cocktail Bar | 0.70 | 0.56| 0.47| 0.82 |
| Gastropub | 0.68 | 0.49| 0.39| 0.81 |
| Museum | 0.68 | 0.41| 0.30| 0.82 |
| Wine Bar | 0.70 | 0.40| 0.30| 0.84 |
| Spiritual Center | 0.72 | 0.63| 0.55| 0.82 |
| Lounge | 0.68 | 0.55| 0.52| 0.77 |
| Performing Arts Venue | 0.65 | 0.50| 0.40| 0.79 |
| Residential Building (Apartment / Condo) | 0.71 | 0.40| 0.32| 0.84 |
| Dessert Shop | 0.64 | 0.40| 0.33| 0.78 |
| Beach | 0.67 | 0.31| 0.23| 0.82 |
| Brewery | 0.71 | 0.54| 0.41| 0.84 |
| Home (private) | 0.64 | 0.51| 0.45| 0.75 |
| Gym | 0.67 | 0.54| 0.46| 0.78 |
| Furniture / Home Store | 0.71 | 0.42| 0.31| 0.85 |
| Supermarket | 0.72 | 0.59| 0.57| 0.79 |
| Train Station | 0.76 | 0.56| 0.47| 0.86 |
| Miscellaneous Shop | 0.67 | 0.54| 0.46| 0.78 |
| Japanese Restaurant | 0.68 | 0.51| 0.45| 0.80 |
| Deli / Bodega | 0.74 | 0.52| 0.46| 0.84 |
| Sushi Restaurant | 0.67 | 0.54| 0.48| 0.78 |
| Other Great Outdoors | 0.61 | 0.46| 0.41| 0.73 |
| Drugstore / Pharmacy | 0.78 | 0.63| 0.51| 0.89 |
| School | 0.70 | 0.51| 0.40| 0.83 |
| Gas Station / Garage | 0.76 | 0.61| 0.49| 0.87 |
| Plaza | 0.73 | 0.43| 0.30| 0.87 |
| New American Restaurant | 0.70 | 0.40| 0.32| 0.83 |
| Nightclub | 0.72 | 0.59| 0.52| 0.83 |
| Beer Garden | 0.69 | 0.33| 0.30| 0.81 |
| Electronics Store | 0.72 | 0.47| 0.41| 0.84 |
| Ice Cream Shop | 0.64 | 0.43| 0.33| 0.79 |
| Sports Bar | 0.67 | 0.54| 0.53| 0.75 |
| Neighborhood | 0.61 | 0.46| 0.36| 0.76 |
| Doctor's Office | 0.71 | 0.42| 0.29| 0.86 |
| Resort | 0.77 | 0.60| 0.51| 0.87 |
| Taco Place | 0.71 | 0.54| 0.50| 0.81 |
| Church | 0.78 | 0.66| 0.58| 0.87 |
| Salon / Barbershop | 0.64 | 0.49| 0.44| 0.76 |


## Twitter + Instagram data to predict foursquare venue type check-ins

| Venue    | Accuracy % | Precision % | Recall % | True Neg. Rate % | Relevant words |
| ------------- |:-------------|:-----|:-----|:-----|----------|
| Church   | 77.4 | 79.6 | 60.1 | 89.3| (church, .09) (st, .02) (vinyl, .02) (buena, .02) (church, .07) (pastor, .02) (service, .02) (3d, .02) (buena, .02) (burn, .02) (choosing, .02) (church, .09) (class, .02) (forecast, .02) (idol, .02) (mile, .02) (wi, .03)|
| Wine Bar   | 72.0 | 33.5 | 31.0 | 84.0| (honda, .02) (kitchen, .02) (oops, .02) (rack, .02) (username, .02) (weekendrt, .02) (york, .02) (mcdonald, .02) (york, .02) (4rt, .02) (cocktail, .02) (york, .02) |
| Gym   | 68.3 | 61.5 | 59.0 | 74.8| (center, .02) (fitness, .04) (gym, .02) (iced, .02) (selection, .02) (shit, .02) (center, .02) (fitness, .03) (gym, .02) (fitness, .03) (gym, .03) (pic, .02) (wine, .02) (ymca, .02) |
| Gym / Fitness Center  | 71.5 | 59.7 | 54.7 | 80.2| (calorie, .02) (fitness, .03) (gym, .05) (niece, .02) (salon, .02) (spa, .02) (worki, .02) (ymca, .03) (fitness, .04) (fuel, .02) (gym, .02) (niece, .02) (fitness, .03) (gym, .02) (gymi, .02) (niece, .03) (spa, .02) (weird, .02) (workout, .02) (ymca, .02) |

## Oversampling the minority class:
### Using twitter data


### Using twitter + instagram data



# Progressive prediction:
Classifier: Adaboost
Inference from Twitter to Foursquare

Some seem to work...

![](https://dl.dropboxusercontent.com/u/7825087/thesis/pics/learningcurve_church_ensamble.png)

Some seem a lot worse...

![](https://dl.dropboxusercontent.com/u/7825087/thesis/pics/pics_accuracy0.png)

One reason could be that because there are a lot more negatives than positives, the first few predictions will give majority 0's, so by default the accuracy will be better. Need to plot the other curves.

### Balancing the classes:
Oversampling the minority class in the training set, such that the minority class has 35% of representation.
Some venues start making sense, but some are still nonsense - flat learning curves, which is pretty weird.
Twitter data, adaboost.

![](https://dl.dropboxusercontent.com/u/7825087/thesis/learning%20curves/balanced_classes_mar_25_0.png)

![](https://dl.dropboxusercontent.com/u/7825087/thesis/learning%20curves/balanced_classes_mar_25_1.png)

![](https://dl.dropboxusercontent.com/u/7825087/thesis/learning%20curves/balanced_classes_mar_25_5.png)

![](https://dl.dropboxusercontent.com/u/7825087/thesis/learning%20curves/balanced_classes_mar_25_8.png)

Oversampling the minority class in the training set, such that the minority class has 45% of representation.
No significant change.

![](https://dl.dropboxusercontent.com/u/7825087/thesis/learning%20curves/balanced_classes_mar_26_0.png)

![](https://dl.dropboxusercontent.com/u/7825087/thesis/learning%20curves/balanced_classes_mar_26_1.png)

![](https://dl.dropboxusercontent.com/u/7825087/thesis/learning%20curves/balanced_classes_mar_26_5.png)

![](https://dl.dropboxusercontent.com/u/7825087/thesis/learning%20curves/balanced_classes_mar_26_8.png)

Sanity check, we perform the same experiment always setting the label to 'Not visiting venue', and see if the accuracy changes. The thing is, if it doesn't, we know our classifier is always predicting 'Not going to venue', despite balancing the classes.

![](https://dl.dropboxusercontent.com/u/7825087/thesis/learning%20curves/balanced_classes_alwaysnegative_mar_26_0.png)

![](https://dl.dropboxusercontent.com/u/7825087/thesis/learning%20curves/balanced_classes_alwaysnegative_mar_26_1.png)

![](https://dl.dropboxusercontent.com/u/7825087/thesis/learning%20curves/balanced_classes_alwaysnegative_mar_26_5.png)

![](https://dl.dropboxusercontent.com/u/7825087/thesis/learning%20curves/balanced_classes_alwaysnegative_mar_26_8.png)

Well, that's awkward. :<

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


## Similarity measure
1. Two vectors should have high similarity (near 1) if one is contained in the other.
2. Two vectors should have low similarity if the vocabulary in each is very distinct.
3. Similarity = 1 is attained if we compare the same vectors
4. Similarity = 0 is attained if we compare two vectors with completely disjoint vocabulary

For point 2,3,4, the cosine similarity works decently.

### Cosine similarity
Below are the results of similarity for different scenarios with vectors:
Vector A: 10 tweets
Vector B: Subset of A, tweets
sim(A,B) = [ 0.94911376]

Vector A: 10 tweets
Vector B: 10 tweets, not necessarily completely disjoint
sim(A,B) = [ 0.65]

The only problem is that when vector A is contained in vector B, we can still have a "big" distance.
Vector A: 100 tweets
Vector B: Subset of A, containing 25 tweets
sim(A,B) = [ 0.47778711]

Which makes sense,  if we actually look at what happens in the dot product...

### Similarity
For a new vector b, this measure computes the percentage of new terms in relation with vector a over the total amount of terms in vector b. This is to express the novelty of the term.

Looking at the points 1-4, our measure fulfills these.

![](https://dl.dropboxusercontent.com/u/7825087/thesis/new_results/30march_0_accuracy.png)
![](https://dl.dropboxusercontent.com/u/7825087/thesis/new_results/30march_1_accuracy.png)
![](https://dl.dropboxusercontent.com/u/7825087/thesis/new_results/30march_2_accuracy.png)

So plotting the curves of recall, precision (and others) we can see that there's something happening, although the accuracy stays the same. There's a trade-off between true negative rate and recall/precision, as it can be seen in the graphs.

Below is shown the novelty of the added tweets using cosine similarity:

![](https://dl.dropboxusercontent.com/u/7825087/thesis/new_results/31march_0_accuracy_gain.png)


