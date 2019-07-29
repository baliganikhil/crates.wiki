## Welcome to the crates wiki!
This wiki contains the implementation details of Crates v2.0.

## Level Metadata design:

### The following data components are part of Level Metadata:
1. game is a string which represents the name of the game.

1. levelMatrix is a 2D integer matrix which represents the map of the game level.

1. difficulty is an integer which can take values 1,2 or 3 and represents the difficulty level of the game.

1. levelName is a string which represents the level name.

1. createdBy is a string which represents the creater name.

1. createdAt is an long which represents the timestamp(in milli seconds) of the level creation.

1. updatedAt is an long which represents the timestamp(in milli seconds) when the metadata was 
 last updated.

1. favouriteForUsers is an array of strings which represents the list of users who marked the game as favourite.

**Please refer the [link](https://www.pastiebin.com/5d3f3249a6c9c) for the sample Level Metadata JSON.**

## User Metadata Design

### The following data components are part of User Metadata:

1. userId is a string which represents the login user name.

1. game is a string which represents the name of the game.

1. createdLevelFiles is an array of strings which represents the list of the file names of all published 
 levels.

1. createdLevelNames is an array of strings which represents the list of the names of all published levels.

1. favouriteLevels is an array of strings which represents the list of levels marked as favourite by user.
 
**Please refer the [link](https://www.pastiebin.com/5d3f32a181d22) for the sample User Metadata JSON.**

## Event Metadata
### The following are the data components of Event metadata:

1. playedBy is a string which represents the userId of the user who played the level.

1. game is a string which represents the name of the game.

1. levelId is a string which represents the name of the level.(key of the S3 level metadata object)

1. attempt is a long which represents the number of attempt of the level played by the user.

1. playedAt is a long which represents the timestamp when the level is played(after the end of game) by the user in this attempt.

1. numberOfMoves is a long which represents the number of moves taken by the user in this attempt of the level.

1. timeTaken is a long which represents the time taken(in seconds) by the user to play the level in this attempt.

1. winStatus is an integer which is 1 if user is successful in this attempt, else 0.

1. score is a double which represents the score of the user in this attempt of the level.

**Please refer the [link](https://www.pastiebin.com/5d3f33c11dbe4) for the sample Event Metadata JSON.**

## Bucket Structure and Folder Structure design:
![image](https://i.imgur.com/y4aihB0.png)

### The following types of S3 objects are persisted:
1. User metadata objects which capture different heuristics of user.
1. Level metadata objects which capture different heuristics of level. 
1. Event metadata objects which capture all heuristics of an attempt of the level which can be used for analytics.
1. Two SortHelper metadata objects which help sorting levels by most played and recently added.

### Note:
1. Sorting by difficulty or filtering by difficulty becomes easy when level metadata files are stored in three different folders namely Easy, medium and Hard, because _Search by prefix_ feature of S3 can be used to extract all the files with a particular difficulty.
1. Storing the attribute publishedTimestamp as a <key, value> pair in User-Defined Object Metadata helps in Sorting by recently added. Please refer the [link](https://lukewaite.ca/posts/2017/08/03/s3-find-files.html) to search s3 objects on their metadata.


