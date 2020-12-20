# Data

In order to do any modeling, we need good data and we need an outcome to predict. 

The [dataset](https://teaching.mrsharky.com/data/baseball.sql.tar.gz) I use includes very detailed data on baseball games from 2007-2012, and the variable I am trying to predict is a dummy variable equal to 1 if the home team wins the game, and 0 if the home team loses.

The data is loaded into a SQL database and then manipulated in two ways in order to perform analyses: <br>

1: Specific features must be picked out or combined in a meaningful way to create plausibly predictive features <br>
2: Because the variable to be predicted is at the team-game level, all created features must also be accumulated at the team-game level. Many baseball statistics describe individual player performance. These statistics will need to be re-scaled to apply to the team. <br>

Additionally, data for each game must only include **past** performance. The goal is to use past performance in order to predict the outcome of an upcoming game. Because there may be variation in what past timeframe is important in prediction, I use two different measures for each feature. First, I take the player or team's total past performance and second, I look only at the performance of the last 100 days. This can capture both all-time average performance and recent form.

Because every game includes two teams, features for both the home and away teams are included for each game. Additionally, each game will include a feature that differences the statistic between the two teams. For example, each game will include the home team's average slugging percentage, the away team's average slugging percentage, and the difference between the two. It may be the case that having a better slugging percentage than the opposing team is more relevant than the actual slugging percentage of either team. 

## Created Features

I separate the features I created into three main categories: <br>

1. Offensive Performance (Batting)<br>
2. Defensive Performance (Pitching) <br>
3. Team Performance <br>

### Offensive Performance

In baseball, the offensive performance is divided almost equally between all batters in a lineup (each player can bat, at most, one out of every nine at bats). Therefore, each of offensive statistic I create is averaged across all batters in the lineup. These statistics include raw measures of performance such as the total number of hits and walks, and rates such as batting average and slugging percentage. 

Additionally, for offensive performance I wanted to create some contextual variables. Long-time averages may be good at predicting how well a player or team may perform over a season, but there may be peculiarities to the match-up that have a lot of prediction power as well. It may be the case that a normally good batting team performs quite badly against the opposing starting pitcher or vice-versa.

To account for this context, I averaged together a team's historic offensive performance against the opposing pitcher. Due to the fact that often batters are facing a pitcher for the very first time there are many nulls in this feature. For this reason, I decided to replace the nulls with the team's averaged total previous performance against all pitchers. The added specificity may add to my model's predictive ability.

### Defensive Performance

In opposition to offense, defense in baseball is greatly weighted toward one player, the pitcher. If a pitcher has a great game, then fielders may have little chance to be involved; while if a pitcher has a terrible game then great fielders can't do much to prevent a loss. For this reason, the defensive statistics I use are exclusively based on the performance of the pitchers. 

I include all time and recent performance of the starting pitcher, and all time and recent average performance of the bull-pen pitchers. These stats include total strikeouts, on-base percentage against, and how many batters were hit by the pitcher.

### Team performance

Lastly, I include features that describe overall team performance such as the team’s recent win percentage and the avg amount of runs a team scores against the opposing team.


A full list of the features I created is available [here.](https://github.com/colinanderson10/ColinPythonProject/wiki/All-Features-Used)
