# Milestone 2
Notification Page link: http://itucsdb1621.mybluemix.net/notification
![](http://image.prntscr.com/image/db851414f176493689f1ab7f726b9620.png)

# Milestone 4

## INSERT

Insert is called during the picture upload process. Since the notification should come during a change another user makes, I put the insert call inside another teammates app.

Notification page before upload:

![](http://image.prntscr.com/image/b06ed39b86634b2bac51022dba5ce41d.png)

The upload page: (from Alim's work)

![](https://raw.githubusercontent.com/itucsdb1621/itucsdb1621/master/images/alim/m4/first.png)

Result:

![](http://image.prntscr.com/image/4a7ec30edc414451b1d070bc2d0ed56f.png)

## SELECT

Select is used during the wiev call of notification page.

![](http://image.prntscr.com/image/b06ed39b86634b2bac51022dba5ce41d.png)

## UPDATE 

Used when pressed the Mark As Read or Mark as Read buttons as shown below.

![](http://image.prntscr.com/image/59e89fce53b74a1eae041f7eefca1d05.png)

Result page and after change.

![](http://image.prntscr.com/image/2a3fb06bde2d46f393f5fc7f1ad7d7f3.png)

![](http://image.prntscr.com/image/a1273bed220f499a861e81b39c7e2770.png)

## DELETE

Used when pressed unfollow button. It removes the respective notification.

![](http://image.prntscr.com/image/c97ac0efbc434163a578c18f618df4b6.png)

Result:

![](http://image.prntscr.com/image/8c611fe306be42218410921f80339680.png)

# Milestone 5

All of the links you may need to access during checks:

Home page: http://itucsdb1621.mybluemix.net/
Bid page: http://itucsdb1621.mybluemix.net/bidPage
Bid Form: http://itucsdb1621.mybluemix.net/bidForm

## INSERT

Insert operation is done when a new bid is added to website by a user. New bid form page can be accessed through the 'New Bid' button on main Bid Page.

![](http://image.prntscr.com/image/01e079f7194f4b3e96a05786fe020fd8.png)

Then the user is required to complete a form.

![](http://image.prntscr.com/image/683223f26e7d4ab6b001592ff5b8d187.png)

After the operation an image and a bid is inserted to database. Which can be seen in both home page and the bidding page.

At home page:
![](http://image.prntscr.com/image/ac97876671504263ade8bcb9f9d7ec55.png)

At bid page:

![](http://image.prntscr.com/image/ef4979dca8d14b00a258d4c89a4e4e7a.png)

## Select

Select is used during the wiev call of bidding page.

![](http://image.prntscr.com/image/f796a628064a4447be6a4b62863a1633.png)

## Update

When a user applies a new bid price to a picture. Database is updated. Of course, the new bid has to be larger then the old one.

Before the update:

![](http://image.prntscr.com/image/25237d961fa04e43a8c707b213fb22af.png)

After the update:

![](http://image.prntscr.com/image/782291a5911840dba8f6b5f92dd188dc.png)

## DELETE

There are two ways a bid can be deleted from the database. First one is when a user removes the respective image from the images tab. And since the picture is no longer avaliable, the bid will get closed and no one will lose anything. All bids are connected to their images with FOREIGN KEY. Second way to remove a bid is to remove it directly from bidding page. The picture will stay for others to view but a bidding is no longer avaliable.

On home page:

![](http://image.prntscr.com/image/1a19b943812040fbb962359dc6cdf567.png)

On bidding page:

![](http://image.prntscr.com/image/414099b12a6048f49a9150604281d44e.png)