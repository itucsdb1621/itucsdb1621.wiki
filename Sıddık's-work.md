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

# Milestone 5

A "Content Reporting" system had to be implemented.

![Report Table](https://s14.postimg.org/pwk4dpuql/table.png)

## CREATE REPORT 

Users may report the images if they want to from the "Report" link in the image dropdown(top-right).

![Image Report Initiation](https://s14.postimg.org/8vwmrasbh/01_initiate_report.png)

Which redirects them to a form for creating reports.

![Report Create Form](https://s14.postimg.org/6sm7jmsil/02_entering_report_comment.png)

## READ REPORTS

Upon creation reports can be viewed in "Issues" page.

![Issues Page](https://s14.postimg.org/p9gmag8gt/03_read_reports.png)

## DELETE REPORTS

Administrators may now approve or reject this content.

![Initiate Delete](https://s14.postimg.org/wqptpnxzx/04_delete_image_on_issue_page.png)

When approved image gets removed from the timeline.

![Image Removed](https://s14.postimg.org/dmwi9bl5p/05_home_page_image_removed.png)

## REFERENTIAL INTEGRITY

When an image(or user who issued a report on the image) is deleted, report is also deleted.

![An Existing Issue](https://s14.postimg.org/wt9pci1nh/06_an_issue_exists.png) 

![Delete Image](https://s14.postimg.org/k35gzetp9/07_if_we_remove_image.png)

![Issue automatically gets removed](https://s14.postimg.org/fijakh9zx/08_issue_is_gone.png)

## UPDATE REPORT

Upon rejection a report remains issued on the "Issues" page,but it can not be deleted until it gets reported again.

![Before Rejection](https://s14.postimg.org/iqnrxiw9p/09_report_rejection.png)

![After Rejection](https://s14.postimg.org/teriwd68t/10_after_rejection.png)






