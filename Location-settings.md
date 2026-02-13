The location settings of Cruiser can be accessed via **[ Main ] > "Settings" > "Location"**.

<a href="https://github.com/user-attachments/assets/ead6ea18-a289-4218-9c32-b05b22705cdc"><img src="https://github.com/user-attachments/assets/ead6ea18-a289-4218-9c32-b05b22705cdc" width="23%"></a>
<a href="https://github.com/user-attachments/assets/f9bbe873-aaba-48c4-a32c-36d5af979861"><img src="https://github.com/user-attachments/assets/f9bbe873-aaba-48c4-a32c-36d5af979861" width="23%"></a>
<a href="https://github.com/user-attachments/assets/3d63da8b-d1ec-4bee-991f-910ffea3f95d"><img src="https://github.com/user-attachments/assets/3d63da8b-d1ec-4bee-991f-910ffea3f95d" width="23%"></a>

#### Animated location 

The GPS signal is updated only once a second. As a result, the map display may stutter while driving.

* _**Activated**_ - Cruiser tries to animate the map display between two GPS signals during navigation. This could result in a smoother map display.
* _**Deactivated**_ - The location is shown without intermediate (calculated) positions.

#### Kalman filter

A Kalman filter is an algorithm to calculate a stable, continuous position and motion estimate from noisy sensor data (GPS, acceleration, gyroscope, compass, wheel speed, etc.).

* _**Activated**_ - A Kalman filter is applied.
* _**Deactivated**_ - The GPS position is displayed as received from the GPS sensor.

> [!NOTE]
> Unfortunately, a reliable position calculation in (long) tunnels or underground routes is not yet possible, even with the Kalman filter activated.

#### Location at arrow tip 

* _**Activated**_ - Your current location is set to be at the arrow tip in the location indiator [1] during navigation. This allows to have a bit more visibility in front of the arrow, especially at very high zoom levels.
* _**Deactivated**_ - The current location is set to be in the center of the arrow in the location indicator [2].

<a href="https://github.com/user-attachments/assets/5d72731b-efe3-46ce-b7ff-3558c3a30371"><img src="https://github.com/user-attachments/assets/5d72731b-efe3-46ce-b7ff-3558c3a30371" width="23%"></a>
<a href="https://github.com/user-attachments/assets/c8cdc828-39c7-45aa-ac1a-d791e35a147a"><img src="https://github.com/user-attachments/assets/c8cdc828-39c7-45aa-ac1a-d791e35a147a" width="23%"></a>

#### Location orientation

* _"**Movement direction**"_ - The location arrow gets its orientation by the movement direction.
* _"**Compass direction**"_ - The orientation is determined from the compass direction.

#### Location service

You can switch between different location service providers and see which one works better on your device.
* _"**Android**"_ - Directly uses the GPS sensor.
* _"**Google**"_ - Is advertised to combine signals, maximize accuracy and reduce battery usage.

<br />

### Location > Appearance

<a href="https://github.com/user-attachments/assets/70ed39ad-2f5e-461a-b7fd-a7a04535170c"><img src="https://github.com/user-attachments/assets/70ed39ad-2f5e-461a-b7fd-a7a04535170c" width="23%"></a>
<a href="https://github.com/user-attachments/assets/71760123-9f96-4818-bf38-fc456f282973"><img src="https://github.com/user-attachments/assets/71760123-9f96-4818-bf38-fc456f282973" width="23%"></a>

#### Location color

Changes the color of the location indicator. In addition to predefined colors from a dropdown, you can freely define your own custom color in RGB style.

#### Location size

Changes the size of the location indicator.
* _Possible range: **50-200 %**_

#### Location circle

Defines the look of the location indicator. Available options are:
* _"**Default**"_ - fixed circle diameter
* _"**Accuracy**"_ - variable circle diameter depending on GPS signal accuracy
* _"**Off**"_ - no circle at all

<br />

### Location > Advanced

<a href="https://github.com/user-attachments/assets/1ddbf9bd-4249-4aa0-8f4b-277986f9c3d7"><img src="https://github.com/user-attachments/assets/1ddbf9bd-4249-4aa0-8f4b-277986f9c3d7" width="23%"></a>
<a href="https://github.com/user-attachments/assets/94898bc2-288c-4310-a488-ea99a395ac8a"><img src="https://github.com/user-attachments/assets/94898bc2-288c-4310-a488-ea99a395ac8a" width="23%"></a>

#### Auto center map view

Defines after how many seconds the map is again centered at the current location after it has been moved manually.
* _Possible range: **5-90 s**_

#### Orientation threshold

Defines at what speed the map is again centered when moving.
* _Possible range: **0-30 km/h**_