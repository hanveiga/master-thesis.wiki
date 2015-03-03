Setup:
One class classifiers for the following venues:

|Venue Type | % users visited |
|-----|--------|
| School |35.54 |
| City | 35.19 |
| Miscellaneous Shop| 34.84 |
| Cocktail Bar | 34.49 |
| Sushi Restaurant | 34.15 |
| Museum | 34.15 |
| Ice Cream Shop | 33.45 |
| Taco Place | 33.45 |
| Automotive Shop | 33.10 |
| Gastropub | 33.10 |
| Brewery | 32.06 |
| Chinese Restaurant | 32.06 | 
| Resort | 31.01 | 
| Dessert Shop | 31.01 |
| Deli / Bodega | 31.01 |
| Wine Bar | 30.66 | 
| Nightclub | 30.31 | 
| Gas Station / Garage | 29.97 | 
| Furniture / Home Store |  29.62 |
| New American Restaurant | 28.92 |


These are the automatically chosen venues from the **60th to the 80th** most visited ones.
Starting with **10 hashtags** and adding **50 hashtags** at a time. The hashtags are ordered in time, the **top of the list is the most recent tweet**.
 
Cross validation with **20 folds** was performed, and the accuracy values measured:

![](https://dl.dropboxusercontent.com/u/7825087/thesis/pics/errors_mar3_mean_2.png)

![](https://dl.dropboxusercontent.com/u/7825087/thesis/pics/errors_mar3_mean.png)

What happens in the middle of the graph is that majority of the users don't have more hashtags, so there are only a few points contributing for this result.

Comment: There are too many parameters to adjust... 
