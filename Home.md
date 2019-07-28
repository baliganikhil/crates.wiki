## Welcome to the crates wiki!
This wiki contains the implementation details of Crates v2.0.

## Level Metadata design:

### The following data components are part of Level Metadata:

1. game is a string which represents the name of the game.

1. levelMatrix is a 2D integer matrix which represents the map of the game level.

1. difficulty is an integer which can take values 1,2 or 3 and represents the difficulty level of the game.

1. levelName is a string which represents the level name.

1. createrName is a string which represents the creater name.

1. publishedTimestamp is an integer which represents the timestamp(in milli seconds) of the level creation.

1. lastUpdatedTimestamp is an integer which represents the timestamp(in milli seconds) when the metadata was 
   last updated.

1. numberOfWinningAttempts is an integer which represents the number of winning attempts on the level.

1. totalNumberOfAttempts is an integer which represents the total number of attempts on the level.

1. successRate is a double which represents the percentage of winning attempts out of all attempts made.
   successRate is dependent attribute on numberOfWinningAttempts and totalNumberOfAttempts.

1. playedUsers is an array of strings which represents the list of the users who played the level.

1. favouriteForUsers is an array of strings which represents the list of users who marked the game as favourite.

1. numberOfMoves is a JSON object whose keys are the userIds and values are arrays of number of moves taken by 
   respective users in all their attempts. To elaborate consider the <key,value> pair <"userId1","[14, 15, 38]">
   userId1 has taken 14, 15, 38 number of moves in first, second and third attempts 
   respectively.

1. timeTaken is a JSON object whose keys are the userIds and values are arrays of time taken(in seconds) by 
   respective users in all their attempts. 

1. winStatus is a JSON object whose keys are the userIds and values are arrays of winStatus of respective 
   users in all their attempts. If the game is won the element of the array is 1, else 0.

1. scores is a JSON object whose keys are the userIds and values are arrays of scores by respective users
   in all their attempts. scores is a dependent attribute on numberOfMoves, timeTaken, winStatus 
   and difficulty.

1. avgNumberOfMoves is an integer which is the greater integer function of average of number of moves of all 
   the winning attempts of all users. It is a dependent attribute on numberOfMoves.

1. avgTimeTaken is an integer which is the greater integer function of average of time taken by all users 
   in all their winning attempts. It is a dependent attribute on timeTaken.

1. avgScore is a double which is average of scores of all users in all their winning attempts of this level. 
   It is a dependent attribute on scores.

1. highestScore is a double which is the highest of the scores of all the attempts of this level. It is a 
   dependent attribute on scores. 

**Please refer the [link](https://www.pastiebin.com/5d3dfce250288) for the sample Level Metadata JSON.**

## User Metadata Design

### The following data components are part of User Metadata:

1. userId is a string which represents the login user name.

1. game is a string which represents the name of the game.

1. publishedLevelFiles is an array of strings which represents the list of the file names of all published 
 levels.

1. publishedLevelNames is an array of strings which represents the list of the names of all published levels.

1. numberOfWinningAttempts is an integer which represents the number of winning attempts of the user.

1. totalNumberOfAttempts is an integer which represents the total number of attempts of the user.

1. successRate is a double which represents the percentage of winning attempts out of all attempts made 
1. by the user. successRate is dependent attribute on numberOfWinningAttempts and totalNumberOfAttempts.

1. levelsPlayed is an array of strings which represents the list of the levels played by the user.

1. favouriteLevels is an array of strings which represents the list of levels marked as favourite by user.

1. numberOfMoves is a JSON object whose keys are the levelIds and values are arrays of number of moves taken 
 by the user in respective levels in all their attempts. To elaborate consider the <key,value> pair
  <"levelId1","[14, 15, 38]">, In the level "levelId1" the user has taken 14, 15, 38 number of moves in first, 
 second and third attempts respectively.

1. timeTaken is a JSON object whose keys are the levelIds and values are arrays of time taken(in seconds) by 
 the user in respective levels in all their attempts. 

1. winStatus is a JSON object whose keys are the userIds and values are arrays of winStatus of the user 
 in respective levels in all their attempts. 

1. scores is a JSON object whose keys are the userIds and values are arrays of scores of the user
 in respective levels in all their attempts. 

1. avgNumberOfMoves is an integer which is the greater integer function of average of number of moves of all 
 the winning attempts of all levels. It is a dependent attribute on numberOfMoves.

1. avgTimeTaken is an integer which is the greater integer function of average of time taken in all the   winning attempts of levels played by user. It is a dependent attribute on timeTaken.

1. avgScore is a double which is average of scores of the user in all the winning attempts of levels 
   played by user. It is a dependent attribute on scores.

1. highestScore is a double which is the highest of the scores of all the attempts of all the levels 
   played by user. It is a dependent attribute on scores. 

**Please refer the [link](https://www.pastiebin.com/5d3dff6b346a5) for the sample User Metadata JSON.**

## Bucket Structure and Folder Structure design:
![image](https://i.imgur.com/vyHelrl.png)
### The following types of S3 objects are persisted:
1. User metadata objects which capture different heuristics of user.
1. Level metadata objects which capture different heuristics of level. 
1. Two SortHelper metadata objects which help sorting levels by most played and recently added.

### Note:
1. Sorting by difficulty or filtering by difficulty becomes easy when level metadata files are stored in three different folders namely Easy, medium and Hard, because _Search by prefix_ feature of S3 can be used to extract all the files with a particular difficulty.
1. Storing the attribute publishedTimestamp as a <key, value> pair in User-Defined Object Metadata helps in Sorting by recently added. Please refer the [link](https://lukewaite.ca/posts/2017/08/03/s3-find-files.html) to search s3 objects on their metadata.


