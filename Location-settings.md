The location settings of Cruiser can be accessed via **[ Main ] > [ “Settings” ] > [ “Location” ]**.

<a href="https://github.com/user-attachments/assets/8b0f4b4a-075b-41e7-890e-8b2b95a254d0"><img src="https://github.com/user-attachments/assets/8b0f4b4a-075b-41e7-890e-8b2b95a254d0" width="24%"></a>
<a href="https://github.com/user-attachments/assets/fcc8e1e6-6b51-493e-a419-977ff8f3aa2e"><img src="https://github.com/user-attachments/assets/fcc8e1e6-6b51-493e-a419-977ff8f3aa2e" width="24%"></a>
<a href="https://github.com/user-attachments/assets/c2b37c9f-1217-4f51-97fd-3965d42d2f86"><img src="https://github.com/user-attachments/assets/c2b37c9f-1217-4f51-97fd-3965d42d2f86" width="24%"></a>

The following settings can be applied _(current as of Cruiser 5.3.0-b7)_:

## Animated location 

When activated, Cruiser tries to animate the map display between 2 GPS signals during navigation. Background: The GPS signal is updated only once a second. The result is that the map display looks smoother while driving.

## Location at arrow tip 

When activated, your current location is set to be at the arrow tip in the location indiator [1] during navigation. This allows to have a bit more visibility in front of the arrow, especially at very high zoom levels. If deactivated, your location is set to be in the center of the arrow in the location indicator [2].

<a href="https://github.com/user-attachments/assets/495df36f-a2d0-4b46-a44c-f34d9c82cf8a"><img src="https://github.com/user-attachments/assets/495df36f-a2d0-4b46-a44c-f34d9c82cf8a" width="24%"></a>
<a href="https://github.com/user-attachments/assets/120f8035-9d5c-47d8-8fb7-614484a67e50"><img src="https://github.com/user-attachments/assets/120f8035-9d5c-47d8-8fb7-614484a67e50" width="24%"></a>

## Location service

You can switch between different location service providers and see which one works better on your device.
* **Google Play Service** - Is advertised to combine signals, maximize accuracy and reduce battery usage
* **Android API** - Uses directly the GPS sensor

## Appearance

<a href="https://github.com/user-attachments/assets/1851556d-4e99-474d-9081-a5605bb2e427"><img src="https://github.com/user-attachments/assets/1851556d-4e99-474d-9081-a5605bb2e427" width="24%"></a>
<a href="https://github.com/user-attachments/assets/2b097692-eecb-4f23-ba02-7e769562e039"><img src="https://github.com/user-attachments/assets/2b097692-eecb-4f23-ba02-7e769562e039" width="24%"></a>

* **Location color** - _changes the color of the location indicator; in addition to predefined colors from a dropdown, you can define your own custom color in RGB style_
* **Location size** - _changes the size of the location indicator; possible range 50-200%_
* **Location circle** - _defines the look of the location indicator_
  * "Default" - _fixed circle diameter_
  * "Accuracy" - _variable circle diameter depending on GPS signal accuracy_
  * "Off" - _no circle at all_

## Advanced

<a href="https://github.com/user-attachments/assets/f0b69cee-fc8e-4e99-b457-3f107aa2656d"><img src="https://github.com/user-attachments/assets/f0b69cee-fc8e-4e99-b457-3f107aa2656d" width="24%"></a>
<a href="https://github.com/user-attachments/assets/ad9147c5-2f24-47f2-a938-7f6221d02cf3"><img src="https://github.com/user-attachments/assets/ad9147c5-2f24-47f2-a938-7f6221d02cf3" width="24%"></a>

* **Auto center map view** - _defines after how many seconds the map is again centered at the current location after it has been moved manually; possible range 5-90 s_
* **Orientation threshold** - _defines at what speed the map is again centered when moving; possible range 0-30 km/h_