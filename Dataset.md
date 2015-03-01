## High level description

**Total number of check-ins:** 50875   
**Total number of cities:** 2705    
**Total number of countries:** 60    
**Total number of venue types:** 532    
**Total number of users:** 279  
**Total number of venue categories appearing:**  76520 (differs from number of check-ins because we count the multiple categories per venue)

### Breakdown by venue type

![](https://dl.dropboxusercontent.com/u/7825087/thesis/pics/venue_type_breakdown.png)

By subcategories (Example:)
![](https://dl.dropboxusercontent.com/u/7825087/thesis/pics/Arts%20%26%20Entertainment_perc.png)
![](https://dl.dropboxusercontent.com/u/7825087/thesis/pics/Arts%20%26%20Entertainment.png)

### Breakdown by city
![](https://dl.dropboxusercontent.com/u/7825087/thesis/pics/city.png)

| Top cities    | % of total | Lowest # of check-ins  |
| ------------- |:-------------:| -----:|
| 20     | 35.17 | 395 |
| 40      | 45.52 |   212 |
| 60 | 52.34    |    149 |
| 80 |  57.31  | 110 |
| 100| 61.11  | 85 |

### Breakdown by country
![](https://dl.dropboxusercontent.com/u/7825087/thesis/pics/country.png)

### Most visited venue type
Accross different users. Each user contributes +1 value (if they were ever observed in this venue type). Thus, a venue type attains the "maximum value" when all users were observed there.

| Venue type    | % users who visited |
| ------------- | -----:|
| Food | 95.7928802589 |
| Shop & Service | 91.5857605178 |
| Professional & Other Places | 90.4530744337 |
| Arts & Entertainment | 89.1585760518 |
| Nightlife Spot | 85.5987055016 |
| Outdoors & Recreation | 84.6278317152 |
| Travel & Transport | 83.4951456311 |
| American Restaurant | 76.0517799353 |
| Bar | 74.2718446602 |
| Coffee Shop | 69.5792880259 |
| Café | 67.4757281553 |
| Food & Drink Shop | 64.0776699029 |
| Hotel | 62.783171521 |
| Burger Joint | 60.0323624595 |
| Restaurant | 59.8705501618 |
| Pizza Place | 56.4724919094 |
| Movie Theater | 54.6925566343 |
| Breakfast Spot | 53.3980582524 |
| Italian Restaurant | 53.2362459547 |
| States & Municipalities | 52.5889967638 |
| Mall | 51.2944983819 |
| Airport | 51.2944983819 |
| Mexican Restaurant | 51.1326860841 |
| Gym / Fitness Center | 50.4854368932 |
| Office | 50.4854368932 |
| Music Venue | 48.8673139159 |
| Residence | 48.7055016181 |
| College & University | 48.2200647249 |
| General Entertainment | 48.0582524272 |
| Building | 48.0582524272 |
| Sandwich Place | 47.4110032362 |
| Department Store | 46.1165048544 |
| Fast Food Restaurant | 45.6310679612 |
| Asian Restaurant | 45.6310679612 |
| Clothing Store | 45.4692556634 |
| Park | 45.3074433657 |
| Medical Center | 44.6601941748 |
| Bakery | 44.498381877 |
| Pub | 43.8511326861 |
| Event Space | 43.8511326861 |
| Grocery Store | 43.6893203883 |
| Multiplex | 43.2038834951 |
| Athletics & Sports | 42.5566343042 |
| Seafood Restaurant | 42.2330097087 |
| Steakhouse | 41.4239482201 |
| Stadium | 40.6148867314 |
| Government Building | 39.644012945 |
| BBQ Joint | 39.1585760518 |
| Diner | 38.996763754 |
| Chinese Restaurant | 37.3786407767 |
| Spiritual Center | 36.7313915858 |
| Home (private) | 36.569579288 |
| Other Great Outdoors | 36.569579288 |
| Gym | 36.0841423948 |
| Neighborhood | 36.0841423948 |
| Sports Bar | 35.9223300971 |
| Lounge | 35.5987055016 |
| Miscellaneous Shop | 35.4368932039 |
| Salon / Barbershop | 34.9514563107 |
| Performing Arts Venue | 34.7896440129 |
| Supermarket | 34.142394822 |
| Sushi Restaurant | 33.6569579288 |
| City | 33.6569579288 |
| Nightclub | 33.0097087379 |
| Cocktail Bar | 33.0097087379 |
| Ice Cream Shop | 33.0097087379 |
| Japanese Restaurant | 32.6860841424 |
| Church | 31.8770226537 |
| Dessert Shop | 31.5533980583 |
| Gastropub | 31.3915857605 |
| Brewery | 30.9061488673 |
| School | 30.4207119741 |
| Taco Place | 29.7734627832 |
| Gas Station / Garage | 28.640776699 |
| Automotive Shop | 28.4789644013 |
| Resort | 27.9935275081 |
| Museum | 27.5080906149 |
| Drugstore / Pharmacy | 27.5080906149 |
| Deli / Bodega | 27.0226537217 |
| Electronics Store | 26.213592233 |
(py2.7)[hmaria@cab-e81-36 master-thesis]$ python find_venue_heuristics.py full_data.pkl 
| Food | 95.7928802589 |
| Shop & Service | 91.5857605178 |
| Professional & Other Places | 90.4530744337 |
| Arts & Entertainment | 89.1585760518 |
| Nightlife Spot | 85.5987055016 |
| Outdoors & Recreation | 84.6278317152 |
| Travel & Transport | 83.4951456311 |
| American Restaurant | 76.0517799353 |
| Bar | 74.2718446602 |
| Coffee Shop | 69.5792880259 |
| Café | 67.4757281553 |
| Food & Drink Shop | 64.0776699029 |
| Hotel | 62.783171521 |
| Burger Joint | 60.0323624595 |
| Restaurant | 59.8705501618 |
| Pizza Place | 56.4724919094 |
| Movie Theater | 54.6925566343 |
| Breakfast Spot | 53.3980582524 |
| Italian Restaurant | 53.2362459547 |
| States & Municipalities | 52.5889967638 |
| Mall | 51.2944983819 |
| Airport | 51.2944983819 |
| Mexican Restaurant | 51.1326860841 |
| Gym / Fitness Center | 50.4854368932 |
| Office | 50.4854368932 |
| Music Venue | 48.8673139159 |
| Residence | 48.7055016181 |
| College & University | 48.2200647249 |
| General Entertainment | 48.0582524272 |
| Building | 48.0582524272 |
| Sandwich Place | 47.4110032362 |
| Department Store | 46.1165048544 |
| Fast Food Restaurant | 45.6310679612 |
| Asian Restaurant | 45.6310679612 |
| Clothing Store | 45.4692556634 |
| Park | 45.3074433657 |
| Medical Center | 44.6601941748 |
| Bakery | 44.498381877 |
| Pub | 43.8511326861 |
| Event Space | 43.8511326861 |
| Grocery Store | 43.6893203883 |
| Multiplex | 43.2038834951 |
| Athletics & Sports | 42.5566343042 |
| Seafood Restaurant | 42.2330097087 |
| Steakhouse | 41.4239482201 |
| Stadium | 40.6148867314 |
| Government Building | 39.644012945 |
| BBQ Joint | 39.1585760518 |
| Diner | 38.996763754 |
| Chinese Restaurant | 37.3786407767 |
| Spiritual Center | 36.7313915858 |
| Home (private) | 36.569579288 |
| Other Great Outdoors | 36.569579288 |
| Gym | 36.0841423948 |
| Neighborhood | 36.0841423948 |
| Sports Bar | 35.9223300971 |
| Lounge | 35.5987055016 |
| Miscellaneous Shop | 35.4368932039 |
| Salon / Barbershop | 34.9514563107 |
| Performing Arts Venue | 34.7896440129 |
| Supermarket | 34.142394822 |
| Sushi Restaurant | 33.6569579288 |
| City | 33.6569579288 |
| Nightclub | 33.0097087379 |
| Cocktail Bar | 33.0097087379 |
| Ice Cream Shop | 33.0097087379 |
| Japanese Restaurant | 32.6860841424 |
| Church | 31.8770226537 |
| Dessert Shop | 31.5533980583 |
| Gastropub | 31.3915857605 |
| Brewery | 30.9061488673 |
| School | 30.4207119741 |
| Taco Place | 29.7734627832 |
| Gas Station / Garage | 28.640776699 |
| Automotive Shop | 28.4789644013 |
| Resort | 27.9935275081 |
| Museum | 27.5080906149 |
| Drugstore / Pharmacy | 27.5080906149 |
| Deli / Bodega | 27.0226537217 |
| Electronics Store | 26.213592233 |
| Concert Hall | 26.213592233 |
| Train Station | 26.0517799353 |
| Wine Bar | 26.0517799353 |
| Doctor's Office | 25.8899676375 |
| Furniture / Home Store | 25.7281553398 |
| New American Restaurant | 25.5663430421 |
| Beach | 25.4045307443 |
| Plaza | 25.0809061489 |
| Residential Building (Apartment / Condo) | 24.9190938511 |
| Beer Garden | 24.5954692557 |
| Wings Joint | 24.5954692557 |
| Theater | 23.9482200647 |
| Donut Shop | 23.9482200647 |
| General Travel | 23.4627831715 |
| Convention Center | 23.3009708738 |
| Convenience Store | 22.9773462783 |
| Scenic Lookout | 22.3300970874 |
| Burrito Place | 22.1682847896 |
| Event | 21.8446601942 |
| Historic Site | 21.8446601942 |
