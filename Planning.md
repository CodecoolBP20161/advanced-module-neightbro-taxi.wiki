#Micro-services
* Email
* RouteMatcher
Given 2 routes and check if matches

* CostSharingCalculator
Given a route and the number of passangers and calculates the cost/person.

#Application
NeighBroTaxi
* Registration
* LogIn
* LogOut
* RouteManagement
* Messaging system

#Database tables
##User
* String name
* UUID id
* String email
* String password
* String passwordConfirm
* Set<Roles> roles
* ------ @ edit profile user story. ------
* Car car (FK)

##Role
* String name
* UUID id
* Set<User> users

##Car (@ edit profile user story.)
* String brand
* String type
* UUID id
* ------ @ fee calculator ------
* Float consumption

##Route
