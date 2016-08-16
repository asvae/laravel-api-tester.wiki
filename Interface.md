### Left side

![Left side](http://i.imgur.com/7Pb7ee5.png)

#### Search panel

It searches through all lists in app, be it routes, requests or history. Search takes in route, controller, request, and method name. Search is case insensitive by the way.

#### Routes list

Surely the main thing in app. Displays every unfiltered route in your application. It also hightlights with red "bad" routes who miss method or controller. By clicking on method name (like [GET]) you can instantly send request, clicking on name makes route awailable for editing. If request you're working with has appropriate route — it will be highlighted in the routes list.

#### Requests list

As you can save routes they require a place to reside. In this list you can similarly to routes list send requests, set request for editing but also delete requests.

#### History

History just saves all your sent requests. You can clear it in case there's too many.

### Right side

![Right side](http://i.imgur.com/SuurrjY.png)

#### Action panel

Here you can edit some of request's parameters, namely: method and route. You also have an assortment of buttons, which send, save and copy current request. If you worked with Postman, that part might look familiar for you because we ~~stole design~~ took inspiration from that piece of software.

#### Request editor

We have three subpanels here: **Data**, **Headers** and **Info**. **Data** contains json editor. "Headers" block, sure enough, manages headers. And **Info** shows route related information, like middlewares, controller etc.

#### Response viewer

After you've sent request you may easilly glance over response presented, as well, in three panels: **Data** shows raw response, **Headers** are self-explainatory, and **Preview** displays result in either JSONViever or iframe, depending on response format.