# Inference on full dataset:

## Twitter data to predict foursquare venue type check-ins

Best classifier: Adaboost

| Venue    | Accuracy % | Precision % | Recall % | True Neg. Rate % | Relevant words |
| ------------- |:-------------|:-----|:-----|:-----|----------|
| Church   | 77.4 | 77.1 | 60.3 | 88.4| (1000, .02) (church, .09) (sea, .02) (church, .07) (handle, .02) (la, .02) (st, .02) (buena, .02) (church, .09) (mile, .02) (nike, .02) (wi, .02)|
| Wine Bar   | 73.1 | 36.1 | 25.3 | 86.8| (honda, .02) (denny, .02) (especially, .02) (games, .02) (mcdonald, .02) (wine, .02) (york, .02) (80, .02) (kitchen, .02) (manchester, .02) (oops, .02) (rack, .02) (represent, .02) (wine, .02) (york, .03) |
| Gym   | 71.0 | 63.13 | 69.0 | 72.9 | (brotheri, .02) (fitness, .03) (gym, .03) (ymca, .02) (door, .02) (fitness, .03) (gym, .03) (wine, .02) (drink, .02) (fitness, .02) (good, .02) (gym, .03) (pic, .02) (wine, .02) (ymca, .02)  |
| Gym / Fitness Center   | 68.0 | 54.7 | 51.4 | 76.85 | fitness, 0.02 gym, .04 ipad, .02 nice, .02 salon, .02 spa, .03 worki, .02 workout, .02 ymca, .02 defender, .02 fitness, .03 gym, .03 spa, .02 vintage, .02 82, .02 fitness, .04 gym, .02 niece, .02 spa, .02 workout, .02 ymca, .02  |

## Twitter + Instagram data to predict foursquare venue type check-ins

| Venue    | Accuracy % | Precision % | Recall % | True Neg. Rate % | Relevant words |
| ------------- |:-------------|:-----|:-----|:-----|----------|
| Church   | 77.4 | 79.6 | 60.1 | 89.3| (church, .09) (st, .02) (vinyl, .02) (buena, .02) (church, .07) (pastor, .02) (service, .02) (3d, .02) (buena, .02) (burn, .02) (choosing, .02) (church, .09) (class, .02) (forecast, .02) (idol, .02) (mile, .02) (wi, .03)|
| Wine Bar   | 72.0 | 33.5 | 31.0 | 84.0| (honda, .02) (kitchen, .02) (oops, .02) (rack, .02) (username, .02) (weekendrt, .02) (york, .02) (mcdonald, .02) (york, .02) (4rt, .02) (cocktail, .02) (york, .02) |
| Gym   | 68.3 | 61.5 | 59.0 | 74.8| (center, .02) (fitness, .04) (gym, .02) (iced, .02) (selection, .02) (shit, .02) (center, .02) (fitness, .03) (gym, .02) (fitness, .03) (gym, .03) (pic, .02) (wine, .02) (ymca, .02) |
| Gym / Fitness Center  | 71.5 | 59.7 | 54.7 | 80.2| (calorie, .02) (fitness, .03) (gym, .05) (niece, .02) (salon, .02) (spa, .02) (worki, .02) (ymca, .03) (fitness, .04) (fuel, .02) (gym, .02) (niece, .02) (fitness, .03) (gym, .02) (gymi, .02) (niece, .03) (spa, .02) (weird, .02) (workout, .02) (ymca, .02) |

Without exploring too much in detail, there seems like there is a general tendency for the classifier to get better when adding instagram information.

## Oversampling the minority class:
Note: twitter only / insta+twitter

### No oversampling

Average performance across 40 venues:      

| Accuracy | Precision | Recall | True Neg rate |
| --------- |:-------|----|------|
| 69.7 / 69.5 | 50.7 / 50.2  | 42.2 / 41.3 | 81.3 / 81.5 |

![](https://dl.dropboxusercontent.com/u/7825087/thesis/new_results/0oversampling.png)

| Venue | Accuracy | Precision | Recall  | True Neg. Rate |
| ------------- |:-------------|:-----|:-----|:-----|
| City | 0.68 /  0.70 | 0.53 /  0.58 | 0.46 /  0.57 | 0.79 /  0.77 |
| Automotive Shop | 0.66 /  0.69 | 0.44 /  0.51 | 0.37 /  0.45 | 0.79 /  0.80 |
| Concert Hall | 0.70 /  0.71 | 0.38 /  0.40 | 0.34 /  0.25 | 0.82 /  0.87 |
| Cocktail Bar | 0.69 /  0.67 | 0.50 /  0.46 | 0.40 /  0.44 | 0.81 /  0.77 |
| Gastropub | 0.66 /  0.66 | 0.47 /  0.47 | 0.45 /  0.44 | 0.76 /  0.77 |
| Museum | 0.71 /  0.73 | 0.48 /  0.51 | 0.40 /  0.39 | 0.82 /  0.86 |
| Wine Bar | 0.74 /  0.74 | 0.43 /  0.42 | 0.32 /  0.37 | 0.87 /  0.85 |
| Spiritual Center | 0.72 /  0.71 | 0.72 /  0.72 | 0.56 /  0.53 | 0.84 /  0.84 |
| Lounge | 0.65 /  0.65 | 0.52 /  0.49 | 0.45 /  0.43 | 0.77 /  0.77 |
| Performing Arts Venue | 0.63 /  0.60 | 0.54 /  0.50 | 0.42 /  0.32 | 0.77 /  0.78 |
| Residential Building (Apartment / Condo) | 0.73 /  0.71 | 0.43 /  0.38 | 0.34 /  0.29 | 0.86 /  0.86 |
| Dessert Shop | 0.66 /  0.68 | 0.40 /  0.43 | 0.33 /  0.31 | 0.79 /  0.83 |
| Beach | 0.74 /  0.67 | 0.45 /  0.27 | 0.25 /  0.15 | 0.90 /  0.83 |
| Brewery | 0.74 /  0.74 | 0.62 /  0.63 | 0.52 /  0.51 | 0.84 /  0.84 |
| Home (private) | 0.66 /  0.65 | 0.58 /  0.55 | 0.41 /  0.41 | 0.81 /  0.79 |
| Gym | 0.71 /  0.68 | 0.63 /  0.61 | 0.64 /  0.51 | 0.75 /  0.79 |
| Furniture / Home Store | 0.72 /  0.68 | 0.49 /  0.38 | 0.30 /  0.29 | 0.87 /  0.83 |
| Supermarket | 0.73 /  0.75 | 0.63 /  0.65 | 0.54 /  0.61 | 0.83 /  0.83 |
| Train Station | 0.81 /  0.76 | 0.72 /  0.55 | 0.45 /  0.40 | 0.93 /  0.88 |
| Miscellaneous Shop | 0.65 /  0.67 | 0.51 /  0.57 | 0.48 /  0.46 | 0.73 /  0.79 |
| Japanese Restaurant | 0.70 /  0.71 | 0.47 /  0.47 | 0.47 /  0.45 | 0.78 /  0.81 |
| Deli / Bodega | 0.74 /  0.72 | 0.57 /  0.51 | 0.48 /  0.37 | 0.85 /  0.86 |
| Sushi Restaurant | 0.67 /  0.69 | 0.47 /  0.50 | 0.55 /  0.44 | 0.73 /  0.80 |
| Other Great Outdoors | 0.64 /  0.62 | 0.48 /  0.44 | 0.46 /  0.45 | 0.73 /  0.71 |
| Drugstore / Pharmacy | 0.76 /  0.78 | 0.62 /  0.67 | 0.51 /  0.55 | 0.88 /  0.88 |
| School | 0.68 /  0.67 | 0.50 /  0.46 | 0.46 /  0.40 | 0.78 /  0.79 |
| Gas Station / Garage | 0.75 /  0.73 | 0.60 /  0.56 | 0.48 /  0.47 | 0.87 /  0.84 |
| Plaza | 0.73 /  0.77 | 0.40 /  0.54 | 0.25 /  0.28 | 0.88 /  0.92 |
| New American Restaurant | 0.69 /  0.74 | 0.44 /  0.56 | 0.31 /  0.45 | 0.84 /  0.86 |
| Nightclub | 0.69 /  0.69 | 0.42 /  0.45 | 0.41 /  0.43 | 0.79 /  0.79 |
| Beer Garden | 0.67 /  0.71 | 0.33 /  0.41 | 0.23 /  0.28 | 0.82 /  0.86 |
| Electronics Store | 0.72 /  0.70 | 0.52 /  0.46 | 0.36 /  0.29 | 0.86 /  0.86 |
| Ice Cream Shop | 0.60 /  0.60 | 0.40 /  0.38 | 0.36 /  0.38 | 0.73 /  0.70 |
| Sports Bar | 0.68 /  0.66 | 0.56 /  0.53 | 0.59 /  0.54 | 0.73 /  0.73 |
| Neighborhood | 0.64 /  0.64 | 0.48 /  0.48 | 0.38 /  0.40 | 0.78 /  0.77 |
| Doctor's Office | 0.70 /  0.69 | 0.36 /  0.34 | 0.30 /  0.27 | 0.84 /  0.83 |
| Resort | 0.77 /  0.77 | 0.51 /  0.56 | 0.42 /  0.46 | 0.88 /  0.88 |
| Taco Place | 0.69 /  0.68 | 0.48 /  0.47 | 0.41 /  0.40 | 0.79 /  0.79 |
| Church | 0.74 /  0.75 | 0.70 /  0.74 | 0.57 /  0.58 | 0.85 /  0.87 |
| Salon / Barbershop | 0.66 /  0.63 | 0.54 /  0.49 | 0.47 /  0.49 | 0.76 /  0.71 |

### Oversampling minority class to have 35%

![](https://dl.dropboxusercontent.com/u/7825087/thesis/new_results/35oversampling.png)

| Venue | Accuracy | Precision | Recall  | True Neg. Rate |
| ------------- |:-------------|:-----|:-----|:-----|
| City | 0.68 /  0.67 | 0.53 /  0.52 | 0.41 /  0.40 | 0.81 /  0.81 |
| Automotive Shop | 0.70 /  0.69 | 0.46 /  0.45 | 0.37 /  0.39 | 0.83 /  0.81 |
| Concert Hall | 0.69 /  0.69 | 0.34 /  0.36 | 0.22 /  0.23 | 0.85 /  0.85 |
| Cocktail Bar | 0.71 /  0.69 | 0.57 /  0.55 | 0.48 /  0.44 | 0.83 /  0.82 |
| Gastropub | 0.68 /  0.67 | 0.49 /  0.48 | 0.33 /  0.38 | 0.84 /  0.81 |
| Museum | 0.72 /  0.72 | 0.50 /  0.51 | 0.37 /  0.38 | 0.85 /  0.85 |
| Wine Bar | 0.72 /  0.72 | 0.48 /  0.46 | 0.35 /  0.31 | 0.86 /  0.87 |
| Spiritual Center | 0.70 /  0.70 | 0.62 /  0.61 | 0.46 /  0.52 | 0.84 /  0.81 |
| Lounge | 0.70 /  0.70 | 0.59 /  0.59 | 0.54 /  0.54 | 0.80 /  0.79 |
| Performing Arts Venue | 0.63 /  0.63 | 0.47 /  0.46 | 0.34 /  0.36 | 0.79 /  0.77 |
| Residential Building (Apartment / Condo) | 0.70 /  0.69 | 0.34 /  0.35 | 0.25 /  0.26 | 0.85 /  0.84 |
| Dessert Shop | 0.66 /  0.68 | 0.45 /  0.51 | 0.36 /  0.40 | 0.79 /  0.81 |
| Beach | 0.69 /  0.71 | 0.33 /  0.38 | 0.20 /  0.23 | 0.86 /  0.87 |
| Brewery | 0.74 /  0.71 | 0.60 /  0.54 | 0.48 /  0.43 | 0.85 /  0.83 |
| Home (private) | 0.62 /  0.65 | 0.48 /  0.54 | 0.38 /  0.42 | 0.76 /  0.78 |
| Gym | 0.66 /  0.67 | 0.53 /  0.57 | 0.43 /  0.44 | 0.78 /  0.81 |
| Furniture / Home Store | 0.70 /  0.71 | 0.38 /  0.41 | 0.26 /  0.29 | 0.85 /  0.86 |
| Supermarket | 0.73 /  0.72 | 0.62 /  0.62 | 0.54 /  0.53 | 0.83 /  0.83 |
| Train Station | 0.76 /  0.77 | 0.54 /  0.61 | 0.45 /  0.42 | 0.86 /  0.90 |
| Miscellaneous Shop | 0.67 /  0.64 | 0.53 /  0.49 | 0.44 /  0.47 | 0.79 /  0.73 |
| Japanese Restaurant | 0.68 /  0.70 | 0.51 /  0.56 | 0.42 /  0.43 | 0.81 /  0.83 |
| Deli / Bodega | 0.73 /  0.72 | 0.50 /  0.46 | 0.41 /  0.40 | 0.85 /  0.83 |
| Sushi Restaurant | 0.69 /  0.69 | 0.56 /  0.56 | 0.45 /  0.47 | 0.81 /  0.81 |
| Other Great Outdoors | 0.62 /  0.59 | 0.48 /  0.44 | 0.38 /  0.43 | 0.76 /  0.69 |
| Drugstore / Pharmacy | 0.79 /  0.78 | 0.64 /  0.62 | 0.51 /  0.46 | 0.89 /  0.90 |
| School | 0.68 /  0.68 | 0.48 /  0.47 | 0.40 /  0.33 | 0.81 /  0.84 |
| Gas Station / Garage | 0.75 /  0.76 | 0.59 /  0.62 | 0.43 /  0.47 | 0.88 /  0.87 |
| Plaza | 0.74 /  0.71 | 0.46 /  0.41 | 0.30 /  0.32 | 0.88 /  0.84 |
| New American Restaurant | 0.74 /  0.73 | 0.49 /  0.48 | 0.39 /  0.33 | 0.86 /  0.87 |
| Nightclub | 0.71 /  0.69 | 0.59 /  0.55 | 0.46 /  0.40 | 0.84 /  0.84 |
| Beer Garden | 0.71 /  0.73 | 0.40 /  0.42 | 0.32 /  0.29 | 0.84 /  0.87 |
| Electronics Store | 0.72 /  0.71 | 0.43 /  0.44 | 0.27 /  0.33 | 0.87 /  0.85 |
| Ice Cream Shop | 0.66 /  0.64 | 0.48 /  0.44 | 0.34 /  0.37 | 0.81 /  0.77 |
| Sports Bar | 0.68 /  0.66 | 0.57 /  0.54 | 0.53 /  0.49 | 0.77 /  0.76 |
| Neighborhood | 0.59 /  0.61 | 0.43 /  0.47 | 0.38 /  0.43 | 0.71 /  0.71 |
| Doctor's Office | 0.70 /  0.72 | 0.41 /  0.45 | 0.29 /  0.30 | 0.85 /  0.87 |
| Resort | 0.76 /  0.75 | 0.59 /  0.56 | 0.45 /  0.46 | 0.88 /  0.86 |
| Taco Place | 0.69 /  0.73 | 0.49 /  0.56 | 0.45 /  0.50 | 0.80 /  0.83 |
| Church | 0.76 /  0.75 | 0.64 /  0.64 | 0.57 /  0.51 | 0.85 /  0.86 |
| Salon / Barbershop | 0.67 /  0.66 | 0.53 /  0.51 | 0.41 /  0.45 | 0.81 /  0.77 |


### Oversampling minority class 40%

![](https://dl.dropboxusercontent.com/u/7825087/thesis/new_results/40oversampling.png)

| Venue | Accuracy | Precision | Recall  | True Neg. Rate |
| ------------- |:-------------|:-----|:-----|:-----|
| City | 0.63 /  0.67 | 0.45 /  0.52 | 0.41 /  0.44 | 0.75 /  0.79 |
| Automotive Shop | 0.67 /  0.69 | 0.40 /  0.47 | 0.34 /  0.40 | 0.80 /  0.81 |
| Concert Hall | 0.68 /  0.70 | 0.36 /  0.39 | 0.26 /  0.25 | 0.83 /  0.86 |
| Cocktail Bar | 0.66 /  0.68 | 0.49 /  0.52 | 0.46 /  0.45 | 0.76 /  0.80 |
| Gastropub | 0.68 /  0.65 | 0.49 /  0.42 | 0.40 /  0.34 | 0.81 /  0.79 |
| Museum | 0.68 /  0.70 | 0.40 /  0.46 | 0.33 /  0.34 | 0.81 /  0.84 |
| Wine Bar | 0.73 /  0.71 | 0.47 /  0.42 | 0.33 /  0.31 | 0.87 /  0.85 |
| Spiritual Center | 0.68 /  0.70 | 0.59 /  0.59 | 0.50 /  0.52 | 0.80 /  0.80 |
| Lounge | 0.70 /  0.67 | 0.58 /  0.54 | 0.53 /  0.47 | 0.79 /  0.78 |
| Performing Arts Venue | 0.65 /  0.62 | 0.49 /  0.45 | 0.40 /  0.36 | 0.78 /  0.76 |
| Residential Building (Apartment / Condo) | 0.70 /  0.70 | 0.36 /  0.38 | 0.25 /  0.31 | 0.84 /  0.83 |
| Dessert Shop | 0.69 /  0.65 | 0.51 /  0.43 | 0.37 /  0.37 | 0.83 /  0.78 |
| Beach | 0.71 /  0.68 | 0.34 /  0.32 | 0.21 /  0.22 | 0.88 /  0.84 |
| Brewery | 0.68 /  0.70 | 0.47 /  0.53 | 0.37 /  0.39 | 0.82 /  0.84 |
| Home (private) | 0.64 /  0.66 | 0.52 /  0.54 | 0.46 /  0.46 | 0.75 /  0.77 |
| Gym | 0.67 /  0.67 | 0.53 /  0.55 | 0.48 /  0.47 | 0.77 /  0.78 |
| Furniture / Home Store | 0.68 /  0.70 | 0.34 /  0.39 | 0.24 /  0.30 | 0.84 /  0.84 |
| Supermarket | 0.71 /  0.70 | 0.58 /  0.57 | 0.50 /  0.50 | 0.81 /  0.81 |
| Train Station | 0.75 /  0.76 | 0.52 /  0.57 | 0.38 /  0.43 | 0.88 /  0.88 |
| Miscellaneous Shop | 0.66 /  0.67 | 0.53 /  0.53 | 0.44 /  0.47 | 0.78 /  0.77 |
| Japanese Restaurant | 0.67 /  0.67 | 0.49 /  0.47 | 0.41 /  0.40 | 0.79 /  0.79 |
| Deli / Bodega | 0.72 /  0.73 | 0.49 /  0.49 | 0.39 /  0.42 | 0.85 /  0.84 |
| Sushi Restaurant | 0.68 /  0.67 | 0.54 /  0.53 | 0.48 /  0.45 | 0.79 /  0.78 |
| Other Great Outdoors | 0.62 /  0.61 | 0.48 /  0.45 | 0.44 /  0.39 | 0.73 /  0.73 |
| Drugstore / Pharmacy | 0.79 /  0.76 | 0.65 /  0.56 | 0.53 /  0.50 | 0.89 /  0.86 |
| School | 0.69 /  0.68 | 0.48 /  0.46 | 0.33 /  0.33 | 0.84 /  0.83 |
| Gas Station / Garage | 0.75 /  0.76 | 0.57 /  0.60 | 0.47 /  0.46 | 0.86 /  0.87 |
| Plaza | 0.72 /  0.72 | 0.41 /  0.42 | 0.28 /  0.32 | 0.86 /  0.85 |
| New American Restaurant | 0.72 /  0.70 | 0.46 /  0.42 | 0.40 /  0.32 | 0.84 /  0.84 |
| Nightclub | 0.71 /  0.69 | 0.56 /  0.55 | 0.47 /  0.46 | 0.82 /  0.81 |
| Beer Garden | 0.68 /  0.70 | 0.30 /  0.36 | 0.26 /  0.30 | 0.83 /  0.82 |
| Electronics Store | 0.72 /  0.72 | 0.45 /  0.44 | 0.38 /  0.35 | 0.84 /  0.85 |
| Ice Cream Shop | 0.67 /  0.65 | 0.49 /  0.46 | 0.41 /  0.34 | 0.80 /  0.80 |
| Sports Bar | 0.66 /  0.68 | 0.53 /  0.56 | 0.47 /  0.56 | 0.76 /  0.75 |
| Neighborhood | 0.63 /  0.63 | 0.50 /  0.49 | 0.43 /  0.43 | 0.76 /  0.74 |
| Doctor's Office | 0.71 /  0.72 | 0.42 /  0.43 | 0.35 /  0.27 | 0.84 /  0.87 |
| Resort | 0.76 /  0.75 | 0.58 /  0.57 | 0.48 /  0.45 | 0.87 /  0.87 |
| Taco Place | 0.70 /  0.74 | 0.50 /  0.58 | 0.42 /  0.52 | 0.82 /  0.84 |
| Church | 0.74 /  0.77 | 0.61 /  0.64 | 0.53 /  0.58 | 0.84 /  0.85 |
| Salon / Barbershop | 0.66 /  0.64 | 0.53 /  0.50 | 0.41 /  0.37 | 0.80 /  0.79 |


### Oversampling minority class 45%

![](https://dl.dropboxusercontent.com/u/7825087/thesis/new_results/45oversampling.png)

| Venue | Accuracy | Precision | Recall  | True Neg. Rate |
| ------------- |:-------------|:-----|:-----|:-----|
| City | 0.65 /  0.67 | 0.47 /  0.50 | 0.39 /  0.45 | 0.78 /  0.77 |
| Automotive Shop | 0.68 /  0.69 | 0.44 /  0.46 | 0.39 /  0.37 | 0.80 /  0.82 |
| Concert Hall | 0.69 /  0.67 | 0.38 /  0.34 | 0.28 /  0.23 | 0.83 /  0.83 |
| Cocktail Bar | 0.70 /  0.68 | 0.56 /  0.52 | 0.47 /  0.44 | 0.82 /  0.80 |
| Gastropub | 0.68 /  0.69 | 0.49 /  0.51 | 0.39 /  0.37 | 0.81 /  0.84 |
| Museum | 0.68 /  0.69 | 0.41 /  0.44 | 0.30 /  0.29 | 0.82 /  0.85 |
| Wine Bar | 0.70 /  0.73 | 0.40 /  0.48 | 0.30 /  0.35 | 0.84 /  0.87 |
| Spiritual Center | 0.72 /  0.68 | 0.63 /  0.58 | 0.55 /  0.53 | 0.82 /  0.77 |
| Lounge | 0.68 /  0.65 | 0.55 /  0.52 | 0.52 /  0.47 | 0.77 /  0.76 |
| Performing Arts Venue | 0.65 /  0.63 | 0.50 /  0.46 | 0.40 /  0.37 | 0.79 /  0.77 |
| Residential Building (Apartment / Condo) | 0.71 /  0.70 | 0.40 /  0.38 | 0.32 /  0.31 | 0.84 /  0.83 |
| Dessert Shop | 0.64 /  0.63 | 0.40 /  0.40 | 0.33 /  0.37 | 0.78 /  0.75 |
| Beach | 0.67 /  0.70 | 0.31 /  0.35 | 0.23 /  0.21 | 0.82 /  0.87 |
| Brewery | 0.71 /  0.72 | 0.54 /  0.56 | 0.41 /  0.48 | 0.84 /  0.82 |
| Home (private) | 0.64 /  0.65 | 0.51 /  0.54 | 0.45 /  0.45 | 0.75 /  0.78 |
| Gym | 0.67 /  0.64 | 0.54 /  0.50 | 0.46 /  0.42 | 0.78 /  0.76 |
| Furniture / Home Store | 0.71 /  0.69 | 0.42 /  0.37 | 0.31 /  0.31 | 0.85 /  0.82 |
| Supermarket | 0.72 /  0.70 | 0.59 /  0.58 | 0.57 /  0.48 | 0.79 /  0.82 |
| Train Station | 0.76 /  0.75 | 0.56 /  0.53 | 0.47 /  0.42 | 0.86 /  0.87 |
| Miscellaneous Shop | 0.67 /  0.67 | 0.54 /  0.54 | 0.46 /  0.45 | 0.78 /  0.79 |
| Japanese Restaurant | 0.68 /  0.65 | 0.51 /  0.48 | 0.45 /  0.39 | 0.80 /  0.78 |
| Deli / Bodega | 0.74 /  0.73 | 0.52 /  0.50 | 0.46 /  0.40 | 0.84 /  0.85 |
| Sushi Restaurant | 0.67 /  0.68 | 0.54 /  0.54 | 0.48 /  0.44 | 0.78 /  0.81 |
| Other Great Outdoors | 0.61 /  0.61 | 0.46 /  0.46 | 0.41 /  0.40 | 0.73 /  0.72 |
| Drugstore / Pharmacy | 0.78 /  0.78 | 0.63 /  0.64 | 0.51 /  0.49 | 0.89 /  0.89 |
| School | 0.70 /  0.66 | 0.51 /  0.41 | 0.40 /  0.30 | 0.83 /  0.81 |
| Gas Station / Garage | 0.76 /  0.77 | 0.61 /  0.63 | 0.49 /  0.48 | 0.87 /  0.88 |
| Plaza | 0.73 /  0.70 | 0.43 /  0.36 | 0.30 /  0.28 | 0.87 /  0.84 |
| New American Restaurant | 0.70 /  0.71 | 0.40 /  0.43 | 0.32 /  0.37 | 0.83 /  0.83 |
| Nightclub | 0.72 /  0.71 | 0.59 /  0.57 | 0.52 /  0.51 | 0.83 /  0.81 |
| Beer Garden | 0.69 /  0.69 | 0.33 /  0.34 | 0.30 /  0.26 | 0.81 /  0.83 |
| Electronics Store | 0.72 /  0.72 | 0.47 /  0.46 | 0.41 /  0.39 | 0.84 /  0.84 |
| Ice Cream Shop | 0.64 /  0.66 | 0.43 /  0.49 | 0.33 /  0.37 | 0.79 /  0.80 |
| Sports Bar | 0.67 /  0.66 | 0.54 /  0.54 | 0.53 /  0.50 | 0.75 /  0.75 |
| Neighborhood | 0.61 /  0.63 | 0.46 /  0.48 | 0.36 /  0.43 | 0.76 /  0.74 |
| Doctor's Office | 0.71 /  0.72 | 0.42 /  0.45 | 0.29 /  0.30 | 0.86 /  0.87 |
| Resort | 0.77 /  0.77 | 0.60 /  0.61 | 0.51 /  0.54 | 0.87 /  0.87 |
| Taco Place | 0.71 /  0.72 | 0.54 /  0.55 | 0.50 /  0.43 | 0.81 /  0.84 |
| Church | 0.78 /  0.77 | 0.66 /  0.66 | 0.58 /  0.55 | 0.87 /  0.87 |
| Salon / Barbershop | 0.64 /  0.64 | 0.49 /  0.50 | 0.44 /  0.42 | 0.76 /  0.76 |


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


## Novelty
Below is shown the novelty of the added tweets using cosine similarity:
![](https://dl.dropboxusercontent.com/u/7825087/thesis/new_results/31march_1_accuracy_gain_cosinedist.png)

Using slighly modified jaccard distance
![](https://dl.dropboxusercontent.com/u/7825087/thesis/new_results/1april_1_accuracy_gain_novelty.png)

Some examples of sets of tweets which "improve the classifier most":
0.11    
'Love u forever momma lords #tplords @alextplords http://t.co/hjmzmh0Dof'    
'Ready for a beautiful family day - first stop - church :) http://t.co/EO1atbVTlQ'      
'Love you GOD! #potentialchurch @potentialchurch http://t.co/zylMDcxFRD'        
'Photo: I?m watching What?s Your Number? ?Love her http://t.co/izli0HVeoR'         
'#joelosteen #prayer #goodbye #letitgo #jcn http://t.co/4FyFO43mWj'   

0.11     
'#teamCatholic #justbecause #meanwhileatoctane #icecubephotoshoot #youheardme #perfecticecube http://t.co/j5M6BkO4MA', u'Sheesh.'     
'Vespers (@ Our Lady Of Sorrows Catholic Church in Homewood, AL) http://t.co/2BwUwxr7sa'     
'Saint Anthony (@ Cathedral of Saint Paul) http://t.co/fHY9BdskEv'    
'@bwjerabek OMG did you just call me lame?'    

0.12    
u'@El_Chorizo what will you be doing while listening to #techradio'    
"I'm at Starbucks in Bartlesville, OK https://t.co/7N2oNaRNDD"     
"Our big participation in Instagtam's #wwwim8 from Bartlesville, OK.  In the pic are @celestetownsend? http://t.co/AHGwd44CUX"     
'How to discourage artists in the church (or at work for that matter)\n\nhttp://t.co/kddQ9XJ9KC'       
'Wish you were here #monumentvalleygame http://t.co/wwOTdihoIJ'    

Check ins are often preferred.

##Relevant features for the classifier:
###Twitter:   

church:
![](https://dl.dropboxusercontent.com/u/7825087/thesis/new_results/wordcloud_church_oversamp0_twitter_appearstwice.png)

beach:
![](https://dl.dropboxusercontent.com/u/7825087/thesis/new_results/wordcloud_beach_oversamp45_twitter.png)

###Twitter + Instagram:    

Church:
![](https://dl.dropboxusercontent.com/u/7825087/thesis/new_results/wordcloud_church_oversamp0_twitterisnta_appearstwice.png)

Beach:

![](https://dl.dropboxusercontent.com/u/7825087/thesis/new_results/wordcloud_beach_oversamp45_twitterinstagram.png)

## With relevancy
![](https://dl.dropboxusercontent.com/u/7825087/thesis/new_results/15april_3_accuracy_gain_cos_avg.png)
![](https://dl.dropboxusercontent.com/u/7825087/thesis/new_results/15april_2_accuracy_gain_cos.png)
![](https://dl.dropboxusercontent.com/u/7825087/thesis/new_results/15april_1_accuracy_gain_cos.png)
![](https://dl.dropboxusercontent.com/u/7825087/thesis/new_results/15april_0_accuracy_gain_cos.png)


## active choosing
lambda = 0.9
0.563106796117, 0, 1.0, 0.0, 0
0.587378640777, 0.777777777778, 0.98275862069, 0.0777777777778, 0.141414141414

