# Literature Review
## Beyond action valuation: A deep reinforcement learning framework for optimizing player decisions in soccer
MIT SLOAN Sports analytics conference 2022

https://global-uploads.webflow.com/5f1af76ed86d6771ad48324b/6228f9a5ee15fc553c2452f6_Beyond%20Action%20Valuation%203.pdf

### Data
Stats Perform: 330 games of the 2020-21 season, and 100 games of 2021-22 season of Belgian Pro League
The tracking data include the (x,y) coordinates of all 22 players and the ball on the pitch at 25 observations per second

### Methodology
Represent team behavior using two pitch surfaces
1. selection probability surface : likelihood of passing the ball to each pitch location from the current game state
2. success probability surface : likelihood of a pass to each pitch location being successful

+ MDP RL

### Result
Analyze the momentary optimal and behavioral decisions on the full surface of the pitch
Distinguish the teams in terms of their behavioral and optimal policies and the improvement in their EPO and expected goal difference
Analyze the action propensities in different possession phases (build-up, established possession, attack), where we show how often teams should perform short passes, long balls and shots to maximize their chances of winning

## Player Chemistry: Striving for a Perfectly Balanced Soccer Team
MIT SLOAN Sports analytics conference 2020

https://global-uploads.webflow.com/5f1af76ed86d6771ad48324b/5f6a65bbdcaade78f1585c97_Bransen_paper_player_chemistry.pdf

### Data
Wyscout match: 106 domestic and international competitions since the start of the 2015/2016 season(on-the-ball action)

SciSports: playing style indicators for each player

### Methodology
Observation setting: between players who have actually played together

Predictive setting: between players who have never played together before

### Result
Highest chemistry player pairs(ex. Mohamed Salah-Roberto Firmino)

Recommend player for each team

Recommend team for each player

## Risk of Collusion: Will Groups of 3 Ruin the FIFA World Cup?
MIT SLOAN Sports analytics conference 2021

https://global-uploads.webflow.com/5f1af76ed86d6771ad48324b/606e51a178c5517440a676f1_JulienGuyon-FIFACollusion-RPpaper.pdf

### Data
### Methodology
Simulation

### Result
In order to minimize this risk, the team that plays the first two group games should be the a priori strongest team in the group(Match Day 3 of the World Cup would feature none of the seeded teams)

3-2-1-0 point system does not do a better job at decreasing the risk of collusion than the 3-0 point system

Introduction of groups of three is a terrible step back in the history of the World Cup

## Decomposing the Immeasurable Sport: A deep learning expected possession value framework for soccer
MIT SLOAN Sports analytics conference 2019

https://global-uploads.webflow.com/5f1af76ed86d6771ad48324b/5f6d3918b19ea5c5745d34bf_Decomposing-the-Immeasurable-Sport.pdf

### Data
STATS LLC optical tracking data: 2012-2013 Premier League season

Footovision optical tracking data: FC Barcelona matches in the 2017-2018 and 2018-2019 La Liga season

### Methodology
EPV is a real number in the [-1, 1] range, expressing the likelihood of a possession ending in a goal for the attacking team (1) or a goal by the defending team (-1) 

EPV = pass + goal + destination

logistic regression, convolutional neural network, deep neural network(machine learning algorithm)

### Result
Possible set of actions: best pass location for every teammate, the location of the player in the next second according to his velocity for the ball-drive component, and the event of shooting from the current location

Model is trained to obtain the expected result for every action on an average player of the Premier League and Spanish League (the data used for training), but does not have individual player information

Addressing a key feature of this sport: understanding player interaction in space.

This EPV framework for soccer opens the door for a wide set of applications in soccer analytics, covering player-level and team-level performance evaluation, detailed decision-making analysis, effective querying of value actions, evaluation of off-ball contribution, and many others.

## Wide Open Spaces: A statistical technique for measuring space creation in professional soccer
MIT SLOAN Sports analytics conference 2018

https://global-uploads.webflow.com/5f1af76ed86d6771ad48324b/5ff4ae0f047e8ed5f14dd294_A%20statistical%20technique%20for%20measuring%20space%20creation%20in%20professional%20soccer.pdf

### Data
Metrica Sports optical tracking data

### Methodology
Player influence: binormal distribution(location, velocity, angle)

Team pitch control: logistic function with 2 teams' players

Value of location: location, location of ball

### Result
Evaluate ability of each player to control space

Active occupation vs passive occupation

## Data-Driven Ghosting using Deep Imitation Learning
MIT SLOAN Sports analytics conference 2017

https://global-uploads.webflow.com/5f1af76ed86d6771ad48324b/5fee0a8b9838792227ec7fa5_Data-Driven%20Ghosting%20using%20Deep%20Imitation%20Learning.pdf

### Data
### Methodology
### Result

## A pubic data set of spatio-temporal match events in soccer competitions
www.nature.com/scientificdata

https://www.nature.com/articles/s41597-019-0247-7

### Data
### Methodology
### Result
Several examples to use football data

## The Pressing Game: Optimal Defensive Disruption in Soccer
MIT SLOAN Sports analytics conference 2016

https://global-uploads.webflow.com/5f1af76ed86d6771ad48324b/5ff4b100047e8e5ff54dde7a_The%20Pressing%20Game%20Optimal%20Defensive%20Disruption%20in%20Soccer.pdf

### Data
Prozone EPL season 2012/13, 2013/14 and 2014/15 events data

### Methodology
Season average disruption surface: generalized linear spatial regression

### Result
The disruption and control coefficients can be viewed as a team metric that quantifies team attributes in a unique way

Using the cartography to improve teams

## “Quality vs Quantity”: Improved Shot Prediction in Soccer using Strategic Features from Spatiotemporal Data
MIT SLOAN Sports analytics conference 2015

https://global-uploads.webflow.com/5f1af76ed86d6771ad48324b/5fee09c092fcdb0989d51ecf_1034_rppaper_SoccerPaper5.pdf

### Data
### Methodology
### Result

## “Win at Home and Draw Away”: Automatic Formation Analysis Highlighting the Differences in Home and Away Team Behaviors
MIT SLOAN Sports analytics conference 2014

https://global-uploads.webflow.com/5f1af76ed86d6771ad48324b/5fee0764983879a261ec7703_2014_SSAC_Win-at-Home-Draw-Away.pdf

### Data
Prozone data, Opta

### Methodology
EM method

### Result
Automatically detect and visualize formations

Same formations, but home teams played significantly higher up the field compared to when they played away