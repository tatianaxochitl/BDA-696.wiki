# Introduction

For this final I am trying to predict that the Home Team Wins. 

# The Data 

I am looking at the [Baseball SQL](https://teaching.mrsharky.com/data/baseball.sql.tar.gz) Dataset. 

Some of issues that I came across with the dataset were:
* that the inning table game_id had to be changed to unsigned int, 
* pitcher_stat incomplete table so I had to use pitcher_counts 
* pitcher_counts did not have an Earned Run stat so for my ERA I had to use (atBat - outs_played)/2 to get a number close to Earned Runs 

# Features 

## Continuous

<details>
<summary>Batting</summary>
<br>

**BA** - **B**atting **A**verage
* H/AB

**BABIP** - **B**atting **A**verage on **B**alls in **P**lay
* (H - HR) / (AB - K - HR + SF)

**OBP** - **O**n-**B**ase **P**ercentage
* (H + BB +HBP) / (AB + BB + HBP + SF)

**Notes**

For the Batting stats I used the average for the team from the previous 6 games that they were in. I did this so it could encompass two 3-game series. 

</details>

<details>
<summary>Pitching</summary>
<br>

**BB/9** - **B**ases on **B**alls per **9** innings pitched
* 9 * BB/IP

**K/9** - Stri**k**eouts per **9** innings pitches
* 9 * K/IP

**ERA** - **E**arned **R**un **A**verage
* 9 * ER / IP

**FIP** - **F**ield **I**ndependent **P**itching
* ((13HR + 3BB - 2K) / IP ) + C
* C = lgERA - ((13lgHR + 3lgBB - 2lgK) / lgIP)

**xFIP** - E**x**pected **F**ield **I**ndependent **P**itching
* ((13xHR + 3BB -3K) / IP ) + C
* xHR = FB * lgHR/ lgFB

**WHIP** - **W**alks plus **H**its per **I**nning **P**itched
* (BB + H) / IP

**Notes** 

For the pitching stats I looked at the previous 50 games which is about a third of the season. For these stats I also took the average of the pitching staff for each game proportionally by using the multiplying each pitchers stats by Innings Pitched divided by the number of total innings and then summing the results from all the pitchers on a given team in a given game. 
</details>

## Categorical 
* league_name
* division_name
* team_id

## More Notes 

For all variables I got it for the Home, Away, and Home-Away for continuous and Home, Away, and Home vs Away for categorical. 

All the stats for Home and Away were taken using SQL and the combined stats I got using Python. 

# Reducing Predictors
## Round 1 

By running the predictor Analysis and using the Random Forest Importance I looked at which ranked highest (Home, Away, Diff) and then reduced the features to the top for each. 

This brought me to my new predictor list

* diff_xFIP 
* diff_WHIP
* diff_K9
* diff_FIP 
* diff_ERA
* diff_BB9 
* away_OBP
* home_BA
* away_BABIP 
* combo_league
* combo_division
* combo_team_id

Here is a look at how well the predictor list performs:

----------------------------------------------------------------------------------------------------
Starting Model Scores:
----------------------------------------------------------------------------------------------------
Precision Score:                                                 0.5787781350482315
Accuracy Score:                                                  0.5734072022160664
F1 Score:                                                        0.7003891050583658

## Round 2 

Then in order to reduce the predictors I then began to look at those predictors that had high correlation with one another in the Predictor Analysis. 

All the output for all the test I perform from now on are printed to the regression_testing.txt file produced by running the code so check there if u wanna look at the numbers :-) 

I then I did some Regression Analysis which of the predictors to keep among those that.

diff_WHIP vs diff_ERA
* get rid of WHIP, keep ERA

away_OBP vs away_BABIP
* get rid of BABIP, keep OBP

diff_xFIP vs diff_K9
* get rid of xFIP, keep K9

diff_xFIP vs diff_FIP
* get rid of FIP, keep xFIP

Well model did best when I removed FIP, so I will re do which to kick without FIP

## Round 3 

Ok! So we kicking xFIP since model performance went up slightly, and now... I'm brute forcing with all predictors :-) 

## Round 4 

Removing combo_league

## Round 5

OK! YAY! None of these were an improvement god bless... time to move on to working on the train test split... 

# TRAIN TEST SPLIT TIME 

In my testing above I use .33 as the test size since that was in the sklearn documentation.

BUT! I read some where that 80/20 is the best one to do. So I will try 70/30, 75/25 and 80/20 and see if any of those give me improvements. 

Ok, it looks like the 70/30 performed the best so I will use that! Now! Time to look at different models :-) 

# TYPES OF MODELS

Well well well... Although I put many a classifier to the TEST, it seems that Logistic Regression performed better looking at scores and at ROC curves. Time to do Hyperparameter tuning!

# Hyperparameter Tuning

## Solvers
No solvers saw an improvement in scores. 

## Penalties
Default is still best...

## Cs 

Default wins again


# THE END? 

Welp... in the end I only really got my model to do like a percent better than just betting on home. That is alright tho I sure learned a heck of a lot over the course of getting to my final model. If I could do it all over again I would maybe mess around more with the timing for stats to see what the sweet spot is for the stats. 
