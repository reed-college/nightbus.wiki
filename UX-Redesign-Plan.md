Inspired by  
[Darren Head's Medium post on redesigning Google Drive's _Move to ..._ feature](https://uxdesign.cc/rethinking-google-drives-move-to-feature-ux-challenge-bcc2d738c20e)

This is a work in progress.

**Note**: to avoid confusion, _the NightBus_ refers to the app, while _the night bus_ refers to the actual transportation system.

- [Making a case](#making-a-case)

- [A look closer](#a-look-closer)

- [Analysis & Hypotheses](#analysis--hypotheses)

- [Assumptions & Questions](#assumptions--questions)

- [Research & Inspiration](#research--inspiration)

- [Conclusions](#conclusions)

- [User Research](#user-research)

- [Low-fi design](#low-fidelity-design)

- [High-fi design](#high-fidelity-design)

- [Prototyping](#prototyping)

# Making a case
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

Based on the number of features we have right now, we can say our app is pretty _complete!_ It's working, it lets users know what they want to know, and it has an animated night bus icon on the homepage. _What's not to love?_

But that's _only_ from the developer's standpoint. What about our users? Have we thought about how they will interact with the app at all? Will they find the features useful/ easy to use? Will they love the NightBus just as much as we do? What can we do to prevent negative user scenarios?

_Bingo!_ The answer is **UX design**.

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

The bus status is displayed on the left, with the weekly schedule on the right. Riders have the option to request the driver to wait for them if they are going to be late. Riders can also let the admin know if the night bus does not show up.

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

- Simple layout allows for instant access to information. 

- 

## Misses

- **Poor organization of information**: We are throwing a lot of information to users at once, and information may not be relevant in every case (e.g. a rider who wants to know the bus status is distracted by other elements on the page - not helpful). 

- **Content overflow**:

![](https://media.giphy.com/media/l0Iy2mqi8piY7hO7u/giphy.gif)

_On rider page, scrolling is required to access more information_

- **Inconsistency in styling**: elements (e.g. forms, buttons) have inconsistent sizes across pages. Elements are sometimes awkwardly placed (e.g. _go back_ button at the end of driver schedule form is hard to reach). Action elements (e.g. buttons) don't stand out enough.

- **Animation**: Showing an _animated_ bus icon in every scenario (here, left, coming, cancelled) can be confusing to users. Bus icon appears to be floating in mid-air without a contextual background. This, while not a huge deal, is a little awkward. 

- **Information is vaguely presented**: Since bus statuses are not all obvious on Rider page, it can be confusing to first time users who don't expect to check back or refresh the page to fetch the latest update.

- **Lack of interaction between pages** (e.g. A driver clicks a button to update the bus status but is not informed of _how exactly_ the newly updated status reaches riders)

- **Static or dynamic?** Having a static display of instructions is great, but instructions are packed for every user case. Thankfully, we are blessed with only a few things to tell the world, but imagine we can do _so much better!_

- **Biggest miss: We are still in the dark about how our users actually interact with our app!**

## Assumptions & Questions

Before we actually get our hands dirty, let's think about our approach for a moment. Right now we have a working web app that looks good on the desktop screen, but if we think about our users, _how often do they use the computer to use our app_? That's right, aside from admins, who sit in front of the desktop all day hitting buttons, our riders and drivers seem to be _on the go_ most of the time (think about Lyft/Uber users). That means we should spare some thoughts for those users and in which case they use the app. 

This makes an excellent case for designing a mobile version for our app. But more importantly, the point I'm trying to make is that, before we start fine-tuning things on our desktop site, we should dive into making _the mobile version first_. 

_Why?_

If the term **Mobile-first Design** even sounds remotely familiar to you, it should be our best friend now. **Mobile-first Design** means that you think about Web applications as mobile Web apps first and as sites in a desktop browser second. We are, in fact, adopting a desktop-first approach in developing the NightBus app, and we did a _pretty dang good_ job at it. It just happens that some of our users might appreciate a little mobility here (as discussed above), so why not give it to them? If we opt to redesign our website, doesn't it make more sense to make it look good on the phone first, then expand it to the broader screen of the computer, adding features as more space becomes available? **A user-centric approach** is a foolproof design method, plus it makes our job as developers easier.

_Alrighty!_

If you are now convinced that we should **a) redesign our app**, **b) redesign our app starting with the mobile version first**, then it's time to get started with some questions about how we should go about this whole business.

> End user goal

# Research & Inspiration

[Womanhood](http://www.womanhood-egyptian-kaleidoscope.com/kaleidoscope): Excellent use of color and animation. Information is presented effectively but not excessively. Smart display of navigation. _Everything about this website is beautiful_. Plus it uses a night themed color palette.

# Conclusions

# User Research

## User surveys

## User Personas, Stories, Use Cases & Scenarios

# Low-fidelity Design

## User Flow

## Visual Design

# High-fidelity Design

# Prototyping


