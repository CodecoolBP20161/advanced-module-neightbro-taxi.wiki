#Micro-services
* Email
* RouteMatcher
* CostSharingCalculator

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
##Role
*String name
*UUID id
*Set<User> users
##Car
##Route
