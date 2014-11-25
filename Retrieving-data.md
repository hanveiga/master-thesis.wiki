2014-11-18 11:13

# Questions:

- Which way to store data?
- Asking for: likes, location, hometown, name (could ask for statuses, education and workplace and sort of avoid scraping linkedin)?
- How to incentive user to participate in task?

# Data

## Apis
### Twitter:   

1. Can download up to 3200 most recent tweets, access followers / friends. Tweepy is the python support for the API. 

1. A lot of tweets are not geo-tagged. :(

1. Can specify a stream to find tweets near location.

###Instagram:

1. Have not played with it much yet but it appears to be pretty open too. Quick play using: url(http://instagram.com/developer/api-console/)[api-console]. Can retrieve posts, followers, following.
  
###Facebook:
1. Through the API, can only get Public-profile []. For further information, requires user permission. 

###LinkedIn:
1. If not a connection, can only get First, Last name and Headline. If user is a connection, can get their current position.

##Scraping

###Twitter:

###Facebook:
1. If profile is publicly accessible (i.e. can view profile without being logged), can get (a partial list of) facebook likes and name.

###LinkedIn:
1.If profile is publicly accessible in principle can get Name, headline and work experience that shows on the website.

## Other observations

1. Pictures from Fb, instagram and twitter have their metadate stripped.
2. Entity resolution


Twitter, Instagram, Linkedin? Facebook adds the likes only...