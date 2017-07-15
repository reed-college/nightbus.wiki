Inspired by  
[Darren Head's Medium post on redesigning Google Drive's _Move to ..._ feature](https://uxdesign.cc/rethinking-google-drives-move-to-feature-ux-challenge-bcc2d738c20e)

This is a work in progress.

**Note**: to avoid confusion, _the NightBus_ refers to the app, while _the night bus_ refers to the actual transportation system.

- [Situation](#situation)

- [A look closer](#a-look-closer)

- [Analysis & Hypothesis](#analysis-&-hypothesis)

- [Proposals](#proposals)

- [Research & Inspiration](#research-&-inspiration)

- [Conclusions](#conclusions)

- [User Research](#user-research)

- [Low-fi design](#low-fidelity-design)

- [High-fi design](#high\-fidelity-design)

- [Prototyping](#prototyping)

# Situation
From the NightBus's statement: 
> The NightBus app aims to improve accessibility to Reed’s student run late night transportation group by the same name. It will allow students to see the general status of the Night Bus to make planning their rides a little easier. It also aims to streamline the organization of the Night Bus group by allowing administrators to assign drivers to shifts and to see who is working on any given night.

The NightBus targets 3 types of users: Rider, Driver and Administrator. Right now we have 3 primary pages to cater to the needs of each user type:

### Rider Page 

1. View bus status

2. View bus schedule 

3. Interact with the night bus through sending requests and reports

### Driver Page 

1. Update bus status through clicking buttons

2. View shift schedule

3. Find optimal route through Google Maps API

### Admin Page

1. Cancel the night bus

2. Manage drivers, which include:

- Update shift schedule

- Add or remove a driver

Based on the number of features we have right now, we can say our app is pretty _complete_! It's working, it lets users know what they want to know, and it has an animated night bus icon on the homepage. _What's not to love?_

But that's _only_ from the developer's standpoint. What about our users? Have we thought about how they will interact with the app at all? Will they find the features useful/ easy to use? Will they love the NightBus just as much as we do? What can we do to prevent negative user scenarios?

Ding ding! The answer is **UX design**.

**What even?**

> User experience design (UX, UXD, UED or XD) is the process of enhancing user satisfaction with a product by improving the usability, accessibility, and pleasure provided in the interaction with the product. (_Source: Wikipedia_)

**Introducing UX Workflow**

![UX Process](https://user-images.githubusercontent.com/25276722/28228563-e74ff49e-6893-11e7-86c7-01ac34e77bbb.png)
UX Process.  _Credit: Darren Head_


# A look closer

UX design is all about promoting user interaction with a product and improving their experience. Let's take a tour through our website to see how a user would interact with our app.

## Desktop View

### Rider Page

![](https://media.giphy.com/media/xUOrw0bhPx2hUXQoGA/giphy.gif)

The bus status is displayed on the left, with the weekly schedule on the right. Riders have the option to request the driver to wait for them (for 5 more minutes) in case they are going to be late. Riders can also let the admin know if the night bus does not show up.

### Driver Page
![](https://media.giphy.com/media/26gR0VsHFWoDJOTfy/giphy.gif)

A series of buttons that let the driver update the bus status (which will then be displayed on the rider page) on the left. Instructions for the driver is presented in the right side box. Drivers can see the shift schedule by clicking on the _View Driver Schedule_ button at the bottom of the box, which will then toggle the view between the instructions and the schedule form.

![](https://media.giphy.com/media/xUOrvU8vFdZ4bINPoc/giphy.gif)

The NightBus app uses Google Maps API to determine the optimal route for a trip. Drivers can access this feature by clicking on the _Tracking_ tab on the navigation bar, which will redirect them to an address form where they can enter passengers' destinations. After completing and submitting the form, drivers will be redirected to a map that visualizes the suggested route, with more detailed instructions for directions showing on the right. 

### Admin Page
![](https://media.giphy.com/media/xUOrwqG2JItqTww7YY/giphy.gif)

If an admin wishes to cancel the night bus, they can do so by hitting the _Cancel NightBus_ button. The _Manage Drivers_ dropdown button gives admins options to schedule, add or remove drivers. 

# Analysis & Hypotheses

## Overview 

- **Layout**: a simple, two-column layout that displays primary and secondary contents side by side. When there are fewer contents (e.g. forms, etc.), contents take the center of the page. Pages are single-layer.

- **Navigation**: Pages are linked and can only accessed through tabs on the navigation bar. 

- **Elements**: Buttons and forms are the main ways for user interaction.

## Scores

- Simple layout allows for easy access to information. Effective use of screen space and organization of contents in terms of relevance (scanning contents from left to right in two-column layout view).

- 

## Misses

- Elements: inconsistent sizes (forms and buttons can take on different sizes on different pages). Elements are sometimes hard to reach (like _go back_ buttons at the end of forms).

- Animation: Given that animation is used to visualize actions, showing an animated bus icon in all situations (here, left, coming, cancelled) could be confusing to users. 

- Bus statuses are not all obvious on Rider page. This can cause confusion for first time users who don't expect to check back or refresh the page to fetch the latest update.

- Bus statuses are dynamically, but perhaps silently, updated. Drivers and admins don't know how exactly bus statuses are updated unless they go directly to the homepage.

- **Biggest miss**: We are still in the dark as for how our users will actually interact with our app!

# Research & Inspiration


# Conclusions

**Go out there and do some user research!** Jump to [User Research](#user-research)

> End user goal

# User Research

## User surveys

## User Personas, Stories, Use Cases & Scenarios

# Low-fidelity Design

## User Flow

## Visual Design

# High-fidelity Design

# Prototyping


