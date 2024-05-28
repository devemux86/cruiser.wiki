Whether you're going from A to B or riding a multi-stop tour, it's important to know the basics of planning an efficient route.

Your route may just consist of Start+End points, or include a number of _Shaping Points_ and _Via Points_.

**Routing Settings**: On the [Routing settings](https://github.com/devemux86/cruiser/wiki/Routing-settings) page, you can set a number of "avoidances" and other preferences for your route.

### Waypoints types

* A _**Shaping Point**_ is a route-shaping marker to tell Cruiser (and the routing engine) to take us through this point. An example use would be a long journey that starts with some motorway miles but you wish to ride the last part on some specific roads: by placing a number of Shaping Points you can override the default routing profile.
* A _**Shaping Point**_ does not necessarily have to be passed. If you have not passed a Shaping Point (e.g. because of a detour) and continue to follow the route, Cruiser will route you to the next Shaping Point (or Via Point) ahead.

_Top tip:_ Placing a Shaping Point just after each junction/turn is the best practice to follow an alternative route that is near a faster road.

* A _**Via Point**_ performs the same function as a Shaping Point in the first place but includes the ability for Cruiser to calculate and show distance+time to this point as it's treated like a "stop", eg: fuel, photo, rest.
* A _**Via Point**_ has to be passed in any case. If you have not passed a Via Point (e.g. because of a detour), Cruiser will try to navigate you back to that Via Point as long as you don't skip it. Only after skipping Cruiser will route you to the next Shaping Point (or Via Point) ahead.

_Top tip:_ A Via Point makes a good marker on a long journey that signals the exit of the motorway, eg: a useful countdown until you get on a more fun road. You can give it a custom name (details further down this page).

### Waypoints list

This is the route in list form showing each point along the route. The list can be re-ordered by dragging an item up/down, swiped left to remove or toggled between a _Shaping Point_ or _Via Point_.

In this example, we have a simple route with a _Shaping Point_ - designed to take us along a particular road against what the automatic routing may have decided:

![cruiser-shaping-point](https://github.com/devemux86/cruiser/assets/125696109/ff4feb63-6f2c-41b0-a6f7-705bc2bcccb0)

We can tap the Shaping Point and it becomes a _Via Point_:

![cruiser-via-point](https://github.com/devemux86/cruiser/assets/125696109/c2166213-89a0-42e8-ba98-bf8fb9f3edee)

Further information about the Via Point's position in the route is also offered: It's 11.2mi (11min) into the route with 7.4mi and 9min remaining. During navigation, Cruiser can display the distance+time to the next Via Point.

Tapping the 3 dots on the item will open the menu allowing you to perform a number of actions, including the ability to rename the point to a memorable name:

![cruiser-shaping-point-menu](https://github.com/devemux86/cruiser/assets/125696109/96eff071-a894-40ab-870a-92be26864cda)

Both Shaping+Via Points, when imported from an external GPX file, retain the names - here's an example from Garmin's BaseCamp software:

![cruiser-waypoint-list](https://github.com/devemux86/cruiser/assets/125696109/1b61f6bd-c9d2-472b-9a86-e7729f6b4a05)

From this list, we have a few Via Points with a name/title that makes sense, plus we can see that our 1st fuel-stop is approx 50mi 1hr26 into the journey.