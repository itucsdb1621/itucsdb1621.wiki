Profile page skeleton design

![Screenshot of Profile Page](http://image.prntscr.com/image/02418d4e00c94c49a50fd25089616e44.png)

# Milestone 4
## Insertion operation 
![Insertion operation](http://oi67.tinypic.com/2hchnjp.jpg)
Every image display on timeline there is comment box below. Which is used to get comment input. The input is sent to comment() function in comment_app blueprint via POST method then inserted into the database.

## Selection operation
![Selection operation](http://oi65.tinypic.com/19axdt.jpg)
Between photo's text and comment box we have comments section. Which is accomplished by iterating through output of a select query on comments table. 
### Notes here:
* I have yet to arrange the output so that only comments that are related to respective images are shown.
* Also Minimizing when there are a large number of comments would be a good feature.

## Update operation
![Update operation](http://oi64.tinypic.com/312xq48.jpg)
A button on the right side of each comment makes user to be able to edit comments. I have implemented a Facebook-like edit feature by using some Javascript functionality. The target function is comment_update() funtion in comment_app which takes a photo id as single parameter.

## Deletion operation
![Deletion operation](http://oi64.tinypic.com/2s16cso.jpg)
Delete operation works as the same fashion as update does.

