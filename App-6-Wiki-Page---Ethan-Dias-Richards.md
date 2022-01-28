# App 6 Wiki Page - Ethan Dias-Richards

## Description

In this game the player is a delivery driver who must successfully deliver packages to customers and make it back to the warehouse which stores all of the packages. However they must ensure that they do not run out of fuel. How much the fuel will been decreased by will be generated randomly and will be within a certain range and they must ensure that not only they have enough fuel but also have enough funds to pay for a refill. They can only check their fuel capacity after they have successfully delivered packages to 3 customers or they can continue. They will need to successfully deliver packages to 8 customers. They will win if they manage to deliver packages to all customers they have been required to and make it back to the warehouse. They will lose if they run out of fuel or out of the funds to pay for fuel.

## User Requirements
* Add a player object with an attribute for the amount of fuel and the amount of money they have available
* Import the appropriate java libraries to generate random numbers for the amount of customers, how much the fuel will be decreased by, and the funds available to pay for a refill
* Create a method which decreases the amount of fuel 
* Add an option which allows the player to refill the delivery van after 3 customers have had their packages delivered
* Add an option to back to the warehouse
* Create a method which increases the amount of fuel and one which doesn't allow you to increase your fuel if your funds are below a certain number
* Add the option to go to the warehouse to the menu options

## Blackbox Testing
![](https://github.com/BNU-CO452/bluej-apps21-EthanDR25/blob/fc5615e4fba1c311a41095f020856c6f1eacd6c1/app216-zuul/Blackbox%20Tests.jpg)
## Map Diagram

![](https://github.com/BNU-CO452/bluej-apps21-EthanDR25/blob/fc5615e4fba1c311a41095f020856c6f1eacd6c1/app216-zuul/Map%20Diagram.jpg)
## Class Diagram

## Use Case Diagram

![](https://github.com/BNU-CO452/bluej-apps21-EthanDR25/blob/fc5615e4fba1c311a41095f020856c6f1eacd6c1/app216-zuul/Use%20Case%20Diagram.jpg)

## Screenshot
![](https://github.com/BNU-CO452/bluej-apps21-EthanDR25/blob/fc5615e4fba1c311a41095f020856c6f1eacd6c1/app216-zuul/App%206%20Screenshot.jpg)
## Application Evaluation
This game was a package delivery where users have to deliver packages.
However, there are ways in which the game could have been improved such as the following:
* One improvement which could have been made to this app could have been to create an arraylist full of items which are available to pick up
* the game could have had an arraylist full of addresses instead of specific addresses
* the concept of the game could have been improved by adding more locations
* one way in which the game could have been improved is if an arraylist for the location class was made for every address where a package has been delivered, and every time a package was delivered, the arraylist would add the instance of the location class (the address) to the arraylist
* one way in which this game could have been improved is if a hashmap was made, where the key represented the product someone has purchased, and the value representing the address which a specific product needs to be delivered to.
