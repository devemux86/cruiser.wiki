The routing settings of Cruiser can be accessed via **[ Main ] > "Settings" > "Routing"**.

<a href="https://github.com/user-attachments/assets/6b625f97-c867-4a0d-b98d-25a309905ac0"><img src="https://github.com/user-attachments/assets/6b625f97-c867-4a0d-b98d-25a309905ac0" width="23%"></a>
<a href="https://github.com/user-attachments/assets/9f429a56-3bf5-45a8-9803-59eba0959705"><img src="https://github.com/user-attachments/assets/9f429a56-3bf5-45a8-9803-59eba0959705" width="23%"></a>
<a href="https://github.com/user-attachments/assets/b7be510a-e41c-44e3-b5a6-aea67fad9f76"><img src="https://github.com/user-attachments/assets/b7be510a-e41c-44e3-b5a6-aea67fad9f76" width="23%"></a>

The routing settings contain all of the "rules" Cruiser uses to calculate a route. To do so, a bunch of different routing engines are supported:
* **BRouter (offline)**
* **CycleStreets**
* **GraphHopper**
* **OpenRouteService**
* **OSRM**
* **Valhalla**

With the **BRouter (offline)** routing engine, a powerful set of options is available to tailor your routing preferences. For now, only the options for this routing engine are explained here (the others may follow).

> [!NOTE]
> To see all of the routing settings explained here, you might need to enable Cruiser's "Extended settings" in **[ Main ] > "Settings" > "Application"**!

<br />

### Routing > BRouter (offline)

<a href="https://github.com/user-attachments/assets/4a1de215-5800-4430-bf2b-98fb320b126a"><img src="https://github.com/user-attachments/assets/4a1de215-5800-4430-bf2b-98fb320b126a" width="23%"></a>
<a href="https://github.com/user-attachments/assets/befb8dca-e191-4ccd-af8e-7566caba019f"><img src="https://github.com/user-attachments/assets/befb8dca-e191-4ccd-af8e-7566caba019f" width="23%"></a>

The BRouter (offline) routing engine offers several routing profiles for different riding preferences:
* **Fastest** route
* **Fast and curvy** route
* **Curvy** route
* **Extra curvy** route

> [!IMPORTANT]
> The profile defined in "Route profile" is the default profile which is used by BRouter (offline)!

The notion of "curvy" vs. "fast" can be explained by a simple A-to-B route that might be taken on a motorway under normal circumstances but happens to have a selection of primary/secondary roads running almost parallel to it. These roads may not be as straight (or "boring") as the motorway and offer a more thrilling ride.

Here is an example of a route calculated with different profiles. The 1st, shown in green, has a motorway/toll avoidance and thus routes via the slower roads. The 2nd, shown in orange, takes motorways into account. As a result, the same route has a different length and requires a different time to ride.

<a href="https://github.com/user-attachments/assets/ce3de60a-2309-4d8f-9498-0fa9608ee1e0"><img src="https://github.com/user-attachments/assets/ce3de60a-2309-4d8f-9498-0fa9608ee1e0" width="23%"></a>
<a href="https://github.com/user-attachments/assets/5c798881-70f8-43ed-a11d-68dfc55f97ac"><img src="https://github.com/user-attachments/assets/5c798881-70f8-43ed-a11d-68dfc55f97ac" width="23%"></a>

The default routing options for each profile may work for you right out of the box - but if not, you can easily change them. For example, if you want to avoid motorways, tolls, ferries or even cities, you can do so. The type of roads allowed (or avoided) will determine how Cruiser calculates your route, so a little experimentation with the values may be required.

All routing profiles can be renamed, so if you wanted to change "fastest" to "no motorways/tolls", you can do so (and set the avoidances accordingly).

It is furthermore possible to configure separate routing profiles for each type of riding, e.g. commuting, weekend twisty roads, toll-free touring etc. Each routing profile may also have its own route colour, e.g. blue for "fastest" (motorways), purple for curvy/twisty and perhaps brown (dirt) for a routing profile that favors off-road/tracks.

During navigation, you'll see the information panels depending on the used routing profile. So if you prefer a different layout/scheme for each type of travel, you can configure a profile adapted precisely for each environment.

<br />

### Routing > BRouter (offline) > Profiles (e.g. "Curvy route")

<a href="https://github.com/user-attachments/assets/bcaeb403-0bbf-4ae5-b0e1-9a322df15f5c"><img src="https://github.com/user-attachments/assets/bcaeb403-0bbf-4ae5-b0e1-9a322df15f5c" width="23%"></a>
<a href="https://github.com/user-attachments/assets/66bf7bdd-32a7-475a-bd88-6a8e17c4455c"><img src="https://github.com/user-attachments/assets/66bf7bdd-32a7-475a-bd88-6a8e17c4455c" width="23%"></a>
<a href="https://github.com/user-attachments/assets/6569c4a5-4cc2-48ab-8d93-6f166d10d87b"><img src="https://github.com/user-attachments/assets/6569c4a5-4cc2-48ab-8d93-6f166d10d87b" width="23%"></a>

Here in this Wiki we're dealing with the "Curvy route" profile as an example, which was - as you can see in the screenshots above - setup with a strong avoidance of motorways and trunk roads, with other roads having varying degrees of "avoid" level.

Depending on the type of avoidance they can
* either be _"**Off**"_, or set to a value from _**1-100 %**_ (bigger percentage == stronger avoidance)
* just be toggled _"**Off**_" / _"**On**"_ 

Setting a lot of avoidances at the same time means that BRouter is quite restricted when calculating your route. You should therefore set as few avoidances as possible, as otherwise strange routes or long detours may be calculated!

The following settings can be applied for each profile:
* _**"Avoid toll roads"** - possible range: **Off; 1-100 %**_
* _**"Avoid ferries"** - possible range: **Off; 1-100 %**_
* _**"Avoid motorways"** - possible range: **Off; 1-100 %**_
* _**"Avoid trunk roads"** - possible range: **Off; 1-100 %**_
* _**"Avoid primary roads"** - possible range: **Off; 1-100 %**_
* _**"Avoid secondary roads"** - possible range: **Off; 1-100 %**_
* _**"Avoid tertiary roads"** - possible range: **Off; 1-100 %**_
* _**"Avoid unclassified roads"** - possible range: **Off; 1-100 %**_
* _**"Avoid residential roads"** - possible range: **Off; 1-100 %**_
* _**"Avoid unpaved roads"** - possible range: **Off; On**_
* _**"Off-road tracks"** - possible range: **Off; On**_
* _**"Ignore closed roads"**_ - Allows to route also via roads which are closed. This can be useful, for example, if you want to plan routes over closed mountain passes in winter that you would like to ride in the warmer season; _possible range: **Off; On**_
* _**"Avoid cities"** - possible range: **Off; On**_
* _**"Prefer forests and green areas"** - possible range: **Off; On**_
* _**"Avoid high speed roads"** - possible range: **10-250 km/h**_
* _**"Edit"**_ - Allows to rename the profile.
* _**"Reset"**_ - Resets the profile to its defaults.

> [!WARNING]
> Of course, no avoidances that interfere with each other should be activated at the same time, e.g. having “Avoid unpaved roads” and “Off-road tracks” activated together might be a bad idea ;-).

<br />

### Routing > BRouter (offline) > Advanced

<a href="https://github.com/user-attachments/assets/02690652-d9e6-499a-8a21-783fa434d2a4"><img src="https://github.com/user-attachments/assets/02690652-d9e6-499a-8a21-783fa434d2a4" width="23%"></a>
<a href="https://github.com/user-attachments/assets/243bb3d5-f20d-4993-acff-682a5fab2e92"><img src="https://github.com/user-attachments/assets/243bb3d5-f20d-4993-acff-682a5fab2e92" width="23%"></a>

The advanced settings for BRouter (offline) allow to fine-tune the routing behaviour of the routing engine.

#### Avoid u-turns

* _**Activated**_ - BRouter (offline) avoids unnecessary u-turns when generating a route. This can prevent having to drive a route section to a waypoint and then immediately back again, resulting in a more straightforward routing.
* _**Deactivated**_ - U-turns might occur during route generation.

#### Correct misplaced waypoints

With this setting you can advise BRouter (offline) to correct (or "ignore") misplaced waypoints of a route.

* _**Activated**_ - Inaccurately placed waypoints are corrected by "ignoring" and routing around them [1]. The route diagram in the screenshot below shows just the direct route without the short detour [2]; _possible range: **0 m - 1 km**_
* _**Deactivated**_ - BRouter (offline) includes all waypoints exactly as set [3]. In this case, the route diagram clearly shows the short detour, including the different ascents and descents [4].

<a href="https://github.com/user-attachments/assets/a7285a70-610a-4ced-a922-f28ed93f198f"><img src="https://github.com/user-attachments/assets/a7285a70-610a-4ced-a922-f28ed93f198f" width="23%"></a>
<a href="https://github.com/user-attachments/assets/8cb4a63e-595e-4207-9402-eab75c62a19c"><img src="https://github.com/user-attachments/assets/8cb4a63e-595e-4207-9402-eab75c62a19c" width="23%"></a>

#### Use straight line at distant waypoints

This setting allows to include waypoints in a route where routing via streets or paths would usually not be possible.

* _**Activated**_ - The routing profile is automatically switched to "straight line routing" from/to these distant waypoints.
* _**Deactivated**_ - Distant waypoints might cause an error while trying to calculate a route.

#### Alternative routes

With this setting you can ask the routing engine to calculate _**different routes**_ to your destination. This might come in handy when there are more than one nice route options and you can't decide which one you want to take.

> [!IMPORTANT]
> Please be aware that setting more than one alternative route might have a huge impact on route calculation duration!

#### BRouter profile

Here you can define the BRouter (offline) profile which should be used by the routing engine to calculate the routes. You can either

* _**use the predefined "internal driving profile"**_ or
* _**open an external profile**_, which can be adopted to your personal routing preferences; _see [How to use BRouter profiles and website](https://github.com/devemux86/cruiser/discussions/272) for reference_

> [!NOTE]
> When an external profile is defined, it can be directly edited within the app via **[ Main ] > "Settings" > "Routing" > "BRouter (offline)" > "_[Name of your profile]_"**.

<br />

#### Route diagram

* _**Activated**_ - A diagram of the currently loaded route is displayed on the map. In addition to the route's elevation chart, the start and end points are displayed, as well as all potentially set via points. The route's details are displayed below the chart.
* _**Deactivated**_ - There is no route diagram displayed, the map is shown over the whole screen of your device.

<a href="https://github.com/user-attachments/assets/01602b8f-c098-4409-8125-fed8e386966e"><img src="https://github.com/user-attachments/assets/01602b8f-c098-4409-8125-fed8e386966e" width="23%"></a>
<a href="https://github.com/user-attachments/assets/3f358d46-6917-4da3-91f9-66a3a2106f95"><img src="https://github.com/user-attachments/assets/3f358d46-6917-4da3-91f9-66a3a2106f95" width="23%"></a>
<a href="https://github.com/user-attachments/assets/16f63f97-0552-4ca8-9189-412889ce1996"><img src="https://github.com/user-attachments/assets/16f63f97-0552-4ca8-9189-412889ce1996" width="23%"></a>

When you **tap a point on the route**, the very same point is indicated in the route diagram showing its details (distance from start/to end, elevation etc.) - see the vertical line in the diagram in [1].

This also works in the opposite direction - which means if you **tap on any point in the route diagram**, the map is centered on that very point on the route. When you swipe left or right in the diagram, the map is moved accordingly.

With the route diagram disabled, the map is shown over the full height of the display [2].

If you want to see the details of a certain point of the route with the route diagram disabled, **long-press the point on the route**. Its details are then displayed in the on-screen-menu [3].

> [!IMPORTANT]
> This setting here applies only to route planning/browsing the map! If you want to have the diagram also displayed during navigation, this needs to be activated separately in **[ Main ] > "Settings" > "Navigation" > "Panels"**.

<br />

### Routing > Appearance

<a href="https://github.com/user-attachments/assets/3625934f-9a58-48b9-b9b3-9a061fa8c481"><img src="https://github.com/user-attachments/assets/3625934f-9a58-48b9-b9b3-9a061fa8c481" width="23%"></a>
<a href="https://github.com/user-attachments/assets/91d9539c-d869-4d77-85c5-b804da42e34d"><img src="https://github.com/user-attachments/assets/91d9539c-d869-4d77-85c5-b804da42e34d" width="23%"></a>
<a href="https://github.com/user-attachments/assets/5124f602-9437-40e7-abcb-16697ee64c15"><img src="https://github.com/user-attachments/assets/5124f602-9437-40e7-abcb-16697ee64c15" width="23%"></a>

> [!NOTE]
> Work in progress...

<br />

### Routing > Appearance > Colors

<a href="https://github.com/user-attachments/assets/cc15e603-7a0c-4ead-a383-2d197616f24b"><img src="https://github.com/user-attachments/assets/cc15e603-7a0c-4ead-a383-2d197616f24b" width="23%"></a>
<a href="https://github.com/user-attachments/assets/e7cb62bc-bbed-43f6-8c15-8b327fb1391f"><img src="https://github.com/user-attachments/assets/e7cb62bc-bbed-43f6-8c15-8b327fb1391f" width="23%"></a>

With these settings you can fully customize the colors of your routes and/or route sections. In addition to predefined colors from a dropdown, you can freely define your own custom colors in RGB style.

You can set separate colors for:
* _**"Route color"**_ - This color is used to display the route _during navigation_.
* _**"Off road tracks"**_ - Used for paths, hiking trails or non-paved sections of a route.
* _**"Straight line"**_ - The color for straight line or beeline route sections.
* _**"Fastest route"**_
* _**"Fast and curvy route"**_
* _**"Curvy route"**_
* _**"Extra curvy route"**_

<br />

### Routing > Advanced

<a href="https://github.com/user-attachments/assets/f80dc1b5-1b55-4ed5-bcbe-b0a29b1a280c"><img src="https://github.com/user-attachments/assets/f80dc1b5-1b55-4ed5-bcbe-b0a29b1a280c" width="23%"></a>
<a href="https://github.com/user-attachments/assets/c4a60905-aa62-4f62-b04f-fc4ab0cfe13c"><img src="https://github.com/user-attachments/assets/c4a60905-aa62-4f62-b04f-fc4ab0cfe13c" width="23%"></a>

> [!NOTE]
> Work in progress...
