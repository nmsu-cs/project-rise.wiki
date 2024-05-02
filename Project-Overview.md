# Overview
This page outlines the _problem statement_ which covers the problem that our app solves. The _End User Profile_ which describes what our primary end user "looks like"; their capabilities and needs. Finally we cover the _Quantified Value Proposition_ which will show how our product brings value to the customer.

## Problem Statement

It’s post pandemic by about a couple of years. People are back to their busy modern lives. Although everything is normal it seems as though people have become busier. Perhaps the rising cost of things due to inflation, causing people to work more. The psychological effects of covid and the social norms it created. Maybe the transitioning of college life and growing into modern adulthood. Whatever the case it seems that people always struggle to find time in their day-to-day lives for recreation with others. People are socially inclined, which means having a good social circle is crucial for mental health. The process of making connections that can lead to big events like personal relationships to the collaboration of professional projects. With this in mind the idea was presented by our team members to create a web app that would help improve a person’s time management when it came to recreational planning.
Let’s Hang Out was originally thought out to be a multi-user messaging app to help social groups to effectively communicate their schedules and to allow for recreational activities. It still has this purpose and goal in mind. With User creation, polls, events, discussions, and event picking. All passing information to a server and SQL database. The fleshed-out project has most of the things that were originally intended.
 
Functionally in the front end the user would have to first create an account that would then store username, first name, password, and email address to a database model of a User. There of course would be some preconditions that get checked and allow for proper user creation. For example, the server would check against the database to make sure that no other user has the same email address or username. Once the User has been created or logged in, they would then gain access to a home page containing a calendar. A group creation features are also located on the home page.  A discussions page to chat with others in their group, polls page, and a recommendation feature. 

All of the users’ decisions and events would be shared across the platform with others in his/her group. This means there would have to be models stored for events, discussion comments, each vote for polls, along with the poll created and the groups themselves. This means there is a decent amount of back-end work to be done and implemented. 

The style should look simple and intuitive to allow for an organized feel yet there would be animations or drawings to help the app feel fun and not so rigid. There would be plenty of color but not too much, so it felt like there was no theme. Everything would be accessible by different screen sizes, which bootstrap takes care of most of this.  There would be familiar placing of buttons and tabs to allow the user feel like the web application was easy to use and navigate.


## End User Profile
The User will be allowed to create as many profiles as they like as long as they do not have the same username or email address. The user model will be composed of an email, username, first name, password, and linked or association with their group and other information created by them.  The user will have the ability to modify everything that belongs to their profile/profiles.  The user will need to login to access any of the other interactive tabs that contain information pertaining to their profile.

## Quantified Value Proposition

The ability to allow the user to gain efficient planning and communication with their friends to allow more organized and time for recreational events is our _**product core**_.

With this in mind the user will have the demand of needing organization of their work schedules, chores, and daily needs to be input into the application to allow for such communication with others. The application will bring value if the app allows more time for recreation for the user. If more friends show up to the event while using the application compared to without it.  If the user finds that the application makes it easier to maintain friendships.

