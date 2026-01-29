The routing settings of Cruiser can be accessed via **[ Main ] > [ “Settings” ] > [ “Routing” ]**.

<a href="https://github.com/user-attachments/assets/6b625f97-c867-4a0d-b98d-25a309905ac0"><img src="https://github.com/user-attachments/assets/6b625f97-c867-4a0d-b98d-25a309905ac0" width="24%"></a>
<a href="https://github.com/user-attachments/assets/9f429a56-3bf5-45a8-9803-59eba0959705"><img src="https://github.com/user-attachments/assets/9f429a56-3bf5-45a8-9803-59eba0959705" width="24%"></a>
<a href="https://github.com/user-attachments/assets/b7be510a-e41c-44e3-b5a6-aea67fad9f76"><img src="https://github.com/user-attachments/assets/b7be510a-e41c-44e3-b5a6-aea67fad9f76" width="24%"></a>

The routing settings contain all of the "rules" Cruiser uses to calculate a route. To do so, a bunch of different routing engines are supported:
* **BRouter (offline)**
* **CycleStreets**
* **GraphHopper**
* **OpenRouteService**
* **OSRM**
* **Valhalla**

With the **BRouter (offline)** routing engine, a powerful set of options is available to tailor your routing preferences. For now, only the options for this routing engine are explained here (the others may follow).

<img align="left" src="https://github.com/user-attachments/assets/9c853fe6-d114-4351-9dda-b64b1bb0518e" width="20">

_**Note:** In order to see all of the routing settings explained here, you might need to enable Cruiser's "Extended settings" in the **[ Main ] > [ “Settings” ] > [ “Application” ]** menu!_

## 1. BRouter (offline) - Routing engine

<a href="https://github.com/user-attachments/assets/4a1de215-5800-4430-bf2b-98fb320b126a"><img src="https://github.com/user-attachments/assets/4a1de215-5800-4430-bf2b-98fb320b126a" width="24%"></a>
<a href="https://github.com/user-attachments/assets/befb8dca-e191-4ccd-af8e-7566caba019f"><img src="https://github.com/user-attachments/assets/befb8dca-e191-4ccd-af8e-7566caba019f" width="24%"></a>

BRouter (offline) offers several routing profiles for different riding preferences:
* **Fastest** route
* **Fast and curvy** route
* **Curvy** route
* **Extra curvy** route

The notion of "curvy" vs. "fast" can be explained by a simple A-to-B route that might be taken on a motorway under normal circumstances but happens to have a selection of primary/secondary roads running almost parallel to it. These roads may not be as straight (or "boring") as the motorway and offer a more thrilling ride.

Here is an example of a route calculated with different profiles. The 1st, shown in green, has a motorway/toll avoidance and thus routes via the slower roads. The 2nd, shown in orange, takes motorways into account. As a result, the same route has a different length and requires a different time to ride.

<a href="https://github.com/user-attachments/assets/ce3de60a-2309-4d8f-9498-0fa9608ee1e0"><img src="https://github.com/user-attachments/assets/ce3de60a-2309-4d8f-9498-0fa9608ee1e0" width="24%"></a>
<a href="https://github.com/user-attachments/assets/5c798881-70f8-43ed-a11d-68dfc55f97ac"><img src="https://github.com/user-attachments/assets/5c798881-70f8-43ed-a11d-68dfc55f97ac" width="24%"></a>

<!-- <img src="https://github.com/user-attachments/assets/c4ef5416-6bdd-426f-9ab9-410664fa1d8c" width="50%"> -->

The default routing options for each profile may work for you right out of the box - but if not, you can easily change them. For example, if you want to avoid motorways, tolls, ferries or even cities, you can do so. The type of roads allowed (or avoided) will determine how Cruiser calculates your route, so a little experimentation with the values may be required.

All routing profiles can be renamed, so if you wanted to change "Fastest" to "No motorways/tolls", you can do so (and set the avoidances accordingly).

It is furthermore possible to configure separate routing profiles for each type of riding, e.g. commuting, weekend twisty roads, toll-free touring etc. Each routing profile may also have its own route colour, e.g. blue for "fastest" (motorways), purple for curvy/twisty and perhaps brown (dirt) for a routing profile that favors off-road/tracks.

<img align="left" src="https://github.com/user-attachments/assets/9c853fe6-d114-4351-9dda-b64b1bb0518e" width="20">

_**Note:** The profile defined in "Route profile" is the default profile which is used by BRouter (offline)!_

During navigation, you'll see the information panels depending on the used routing profile. So if you prefer a different layout/scheme for each type of travel, you can configure a profile adapted precisely for each environment.

### BRouter (offline) - Curvy route profile

<a href="https://github.com/user-attachments/assets/bcaeb403-0bbf-4ae5-b0e1-9a322df15f5c"><img src="https://github.com/user-attachments/assets/bcaeb403-0bbf-4ae5-b0e1-9a322df15f5c" width="24%"></a>
<a href="https://github.com/user-attachments/assets/0b051fba-827d-4bc8-9ecd-82898bbd47c6"><img src="https://github.com/user-attachments/assets/0b051fba-827d-4bc8-9ecd-82898bbd47c6" width="24%"></a>
<a href="https://github.com/user-attachments/assets/2d2ac68b-f8e4-4fa0-a483-ca1e9d0d183e"><img src="https://github.com/user-attachments/assets/2d2ac68b-f8e4-4fa0-a483-ca1e9d0d183e" width="24%"></a>

Here in this Wiki we're dealing with the "Curvy route" profile as an example, which was - as you can see in the screenshots above - setup with a strong avoidance of motorways and trunk roads, with other roads having varying degrees of "avoid" level.

Depending on the type of avoidance they can
* either be "**Off**", or set to a value from **1-100 %** (bigger percentage == stronger avoidance)
* or just be toggled "**Off**" / "**On**" 

Setting a lot of avoidances at the same time means that BRouter is quite restricted when calculating your route. You should therefore set as few avoidances as possible, as otherwise strange routes or long detours may be calculated!

The following settings can be applied for each profile:
* **Avoid toll roads** - _possible range off/1-100 %_
* **Avoid ferries** - _possible range off/1-100 %_
* **Avoid motorways** - _possible range off/1-100 %_
* **Avoid trunk roads** - _possible range off/1-100 %_
* **Avoid primary roads** - _possible range off/1-100 %_
* **Avoid secondary roads** - _possible range off/1-100 %_
* **Avoid tertiary roads** - _possible range off/1-100 %_
* **Avoid unclassified roads** - _possible range off/1-100 %_
* **Avoid residential roads** - _possible range off/1-100 %_
* **Avoid unpaved roads** - _possible range off; on_
* **Off-road tracks** - _possible range off; on_
* **Ignore closed roads** - allows to route also via roads which are closed; this can be useful, for example, if you want to plan routes over closed mountain passes in winter that you would like to ride later in the warmer season; _possible range off; on_
* **Avoid cities** - _possible range off; on_
* **Prefer forests and green areas** - _possible range off; on_
* **Avoid high speed roads** - _possible range 10-250 km/h_
* **Edit** - allows to rename the profile
* **Reset** - resets the profile to its defaults

<img align="left" src="https://github.com/user-attachments/assets/9c853fe6-d114-4351-9dda-b64b1bb0518e" width="20">

_**Note:** Of course, no avoidances that interfere with each other should be activated at the same time, e.g. having “Avoid unpaved roads” and “Off-road tracks” activated together might be a bad idea ;-)._

### BRouter (offline) - Advanced

<a href="https://github.com/user-attachments/assets/02690652-d9e6-499a-8a21-783fa434d2a4"><img src="https://github.com/user-attachments/assets/02690652-d9e6-499a-8a21-783fa434d2a4" width="24%"></a>
<a href="https://github.com/user-attachments/assets/243bb3d5-f20d-4993-acff-682a5fab2e92"><img src="https://github.com/user-attachments/assets/243bb3d5-f20d-4993-acff-682a5fab2e92" width="24%"></a>

<img align="left" src="https://github.com/user-attachments/assets/9c853fe6-d114-4351-9dda-b64b1bb0518e" width="20">

_**Note:** Work in progress..._

## 2. Route diagram

<a href="https://github.com/user-attachments/assets/c8b0a3cf-0f74-440a-a567-685d596bf4f3"><img src="https://github.com/user-attachments/assets/c8b0a3cf-0f74-440a-a567-685d596bf4f3" width="24%"></a>
<a href="https://github.com/user-attachments/assets/bb4f07da-0556-4f53-bec7-7edac3eb8981"><img src="https://github.com/user-attachments/assets/bb4f07da-0556-4f53-bec7-7edac3eb8981" width="24%"></a>
<a href="https://github.com/user-attachments/assets/6b1040af-3caa-427a-913a-fe7753f0cb05"><img src="https://github.com/user-attachments/assets/6b1040af-3caa-427a-913a-fe7753f0cb05" width="24%"></a>
<a href="https://github.com/user-attachments/assets/cb465f12-c62d-4891-bb2e-54e3eadcb678"><img src="https://github.com/user-attachments/assets/cb465f12-c62d-4891-bb2e-54e3eadcb678" width="24%"></a>

When activated, a diagram of the currently loaded route is displayed on the map [1].

In addition to the route's elevation chart, the start and end points are displayed, as well as all potentially set via points. The route's details are displayed below the chart.

When you **tap a point on the route**, the very same point is indicated in the route diagram showing its details (distance from start/to end, elevation etc.) - see the vertical line in the diagram in [1].

This also works in the opposite direction - which means if you **tap on any point in the route diagram**, the map is centered on that very point on the route. When you swipe left or right in the diagram, the map is moved accordingly.

When the route diagram is switched off, the map is shown over the full height of the display [2].

If you want to see the details of a certain point of the route with the route diagram disabled, **long-press the point on the route**. Its details (distance from start/to end, elevation etc.) are then displayed in the on-screen-menu [3].

<img align="left" src="https://github.com/user-attachments/assets/9c853fe6-d114-4351-9dda-b64b1bb0518e" width="20">

_**Note:** This setting here applies only to route planning/browsing the map! If you want to have the diagram also displayed during navigation, this needs to be activated separately in **[ Main ] > [ “Settings” ] > [ “Navigation” ] > [ “Panels” ]**._

## 3. Appearance

<a href="https://github.com/user-attachments/assets/3625934f-9a58-48b9-b9b3-9a061fa8c481"><img src="https://github.com/user-attachments/assets/3625934f-9a58-48b9-b9b3-9a061fa8c481" width="24%"></a>
<a href="https://github.com/user-attachments/assets/63299a51-b58d-4617-9b2f-3445006d7382"><img src="https://github.com/user-attachments/assets/63299a51-b58d-4617-9b2f-3445006d7382" width="24%"></a>
<a href="https://github.com/user-attachments/assets/becc11b3-fc45-462c-9b33-168e5deef06d"><img src="https://github.com/user-attachments/assets/becc11b3-fc45-462c-9b33-168e5deef06d" width="24%"></a>

<img align="left" src="https://github.com/user-attachments/assets/9c853fe6-d114-4351-9dda-b64b1bb0518e" width="20">

_**Note:** Work in progress..._

### Appearance - Colors

<a href="https://github.com/user-attachments/assets/cc15e603-7a0c-4ead-a383-2d197616f24b"><img src="https://github.com/user-attachments/assets/cc15e603-7a0c-4ead-a383-2d197616f24b" width="24%"></a>
<a href="https://github.com/user-attachments/assets/e7cb62bc-bbed-43f6-8c15-8b327fb1391f"><img src="https://github.com/user-attachments/assets/e7cb62bc-bbed-43f6-8c15-8b327fb1391f" width="24%"></a>

<img align="left" src="https://github.com/user-attachments/assets/9c853fe6-d114-4351-9dda-b64b1bb0518e" width="20">

_**Note:** Work in progress..._

## 4. Advanced

<a href="https://github.com/user-attachments/assets/f80dc1b5-1b55-4ed5-bcbe-b0a29b1a280c"><img src="https://github.com/user-attachments/assets/f80dc1b5-1b55-4ed5-bcbe-b0a29b1a280c" width="24%"></a>
<a href="https://github.com/user-attachments/assets/c4a60905-aa62-4f62-b04f-fc4ab0cfe13c"><img src="https://github.com/user-attachments/assets/c4a60905-aa62-4f62-b04f-fc4ab0cfe13c" width="24%"></a>

<img align="left" src="https://github.com/user-attachments/assets/9c853fe6-d114-4351-9dda-b64b1bb0518e" width="20">

_**Note:** Work in progress..._
