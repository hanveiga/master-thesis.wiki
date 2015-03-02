Setup:
One class classifiers for the following venues:

|Venue Type | % users visited |
|-----|--------|
| | |

(u'School', 0.3554006968641115)
(u'City', 0.3519163763066202)
(u'Miscellaneous Shop', 0.34843205574912894)
(u'Cocktail Bar', 0.34494773519163763), (u'Sushi Restaurant', 0.34146341463414637), (u'Museum', 0.34146341463414637), (u'Ice Cream Shop', 0.3344947735191638), (u'Taco Place', 0.3344947735191638), (u'Automotive Shop', 0.3310104529616725), (u'Gastropub', 0.3310104529616725), (u'Brewery', 0.3205574912891986), (u'Chinese Restaurant', 0.3205574912891986), (u'Resort', 0.31010452961672474), (u'Dessert Shop', 0.31010452961672474), (u'Deli / Bodega', 0.31010452961672474), (u'Wine Bar', 0.30662020905923343), (u'Nightclub', 0.30313588850174217), (u'Gas Station / Garage', 0.29965156794425085), (u'Furniture / Home Store', 0.2961672473867596), (u'New American Restaurant', 0.289198606271777)

These are the automatically chosen venues from the 60th to the 80th most visited ones.
Starting with 100 hashtags and adding 50 hashtags at a time.

Cross validation with 20 folds was performed, and the accuracy values measured:
![](https://dl.dropboxusercontent.com/u/7825087/thesis/pics/errors_mar_3_mean_2.png)

What happens in the middle of the graph is that majority of the users don't have more hashtags, so there are only a few points contributing for this result.
