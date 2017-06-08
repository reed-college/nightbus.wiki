Throw yer ideas about what's in the app! 

# list of possible functions 

Riders:
- alert people when nightbus is coming (live updated schedule or notifications)
- Exceptional cases (delays, cancels, etc)
- Some way of riders to send info to the app (destination, reservation, etc). 
- send quick messages to the driver (let them know you are running 5 minutes late) 
- Create a profile that stores Rider habits if they frequently ride the bus. 

Drivers:
- let Drivers know when they are working (scheduling)
- Map for drivers (order riders by destination and suggest a route) 

Administrators:
- Maybe build a scheduling service for vans for non-night bus people.
- Keep track of vans and drivers that are available (maybe need a database?) 
- Allow administrators to keep track of Drivers -- add new ones to the system and remove old ones

# Technical specs and questions  

Riders and Drivers (while driving): Mobile first -- bootstrap?

Administrators and Drivers (while scheduling): Web first

How can we let riders and drivers communicate?

Flask App

What does the home page look like? Login with reed credentials? 

# Minimum Viable Product 

- Allowing Riders to see some status about the bus (is it coming? how long?). Would be sweet to track the drivers in real time to give more accurate estimates. 


# App components 

**Goal 1:** The app will give reliable information on when the Night Bus will arrive. Potential riders can ask to be notified via e-mail or text when the bus will arrive. 

_Basic version:_ Potential riders can sign up to be alerted via text or e-mail when the next night bus will arrive. The driver can hit a button when they are 15 minutes away from campus, and the app will send out a 15 minute warning.

_Medium version:_ The app will track the movement of the night bus in real time, and allow users to see where the night bus is in the world at any given moment. 

_Hard version:_ Allow riders to sign up for the next bus by entering the address of their destination. Will then compile the destination addresses of everyone signed up for that trip, and give the driver a suggested route. Will then be able to give individual riders estimates of when they will be dropped off. 

**Goal 2:** The app will allow Reedies to coordinate non-night bus ride shares to get off campus. 

_Basic version:_ Reedies can post in a forum when/where they need rides, and other Reedies can respond and take them up on it. 

_Medium version:_ Reedies can fill out an html form with details about their trip, and drivers can register their availability with the app. The app will then try and suggest matches between Reedies and drivers. 

_Hard version:_ straight up Uber type interface // operation ?? 

**Goal 3:** App will allow students to check out Reed vans for school activities

_Basic version:_ Reedies can look at a schedule and see when vans are available to check out, and can send an email to reserve them. 




chickencombosds
reedcollegesds2017
