# Assignment
A tennis club manager is in need for a system to manage his/her tennis club. By using the system, the manager can add information about the courts available, their location and type _(e.g. crass, clay, ...)_. Each court has an associated schedule that comprises three different types of events:
1) bookings by the tennis users of the club,
2) tennis lessons given by some tennis teacher,
3) occasionally some tournaments.

The manager can CRUD events of type 2 and 3, while for type 1 users of the club need to login to reserve a place in the schedule. Each user can only reserve maximum 2 hours per day, and at the moment of booking they need to define the names of other participants to the reserved time _(only other users of the club are allowed)_. The manager can search through the list of all users to see their profile information. He can also get for each user the statistics about the total number of hours reserved per week, per month, and yearly.

## Use Case diagram
![Use Case diagram](https://github.com/Fuyunori/pa165-project/blob/main/diagrams/Use%20Case%20diagram.png?raw=true)

##__ Class diagram _(analytical)_
![Class diagram (analytical)](https://github.com/Fuyunori/pa165-project/blob/main/diagrams/Class%20diagram.png?raw=true)