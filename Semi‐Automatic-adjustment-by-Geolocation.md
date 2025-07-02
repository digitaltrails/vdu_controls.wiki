### Semi-Automatic Brightness Adjustment by Geolocation

In versions 2.4, the _ambient-light-level_ slider has been combined with an estimate of local solar-illumination to achieve **semi-automatic brightness control** throughout the day. Adjusting the slider sets the ratio between indoor-illumination and outdoor solar-illumination. Should circumstances change, adjusting the slider updates the ratio.   (Solar-illumination is estimated for a  location by using the local date-time to determine sun-angle, and from that, estimates for illumination, and air-mass.)  

Each display's brightness is periodically updated by matching the estimated indoor-illumination against each display's custom _lux-brightness-response profile_.    

### How to enable it
1. **Settings Dialog**: set your geographic **location** ➀.
![Screenshot_Ambient_Location-small](https://github.com/user-attachments/assets/f17ffb9b-5754-4d06-ae8b-dd95f49e85dd)
2. **Light Metering Dialog**: check that the light-meter ➁ is set to **Semi-automatic geolocated** (it's normally the default). If you haven't already done so, setup **Lux Brightness Response Profiles** for each display ➂.  Older displays, with weak back lights, can be given relatively flat profiles, perhaps varying from 80% to 100% ④.  Newer displays, with HDR capable back lights, can be given stepper profiles, possibly varying from 10% to 100% ⑤.
![Screenshot_Ambient_Meter_and_Profile-small](https://github.com/user-attachments/assets/fe18826d-64f2-4252-8d2f-3c83f8444fed) 

### How to use it:
![Screenshot_Ambient_Meter_Use_Main-small](https://github.com/user-attachments/assets/2b69ee85-a6f6-4ff5-b6f6-31edf8d87ef2)![Screenshot_Ambient_Meter_Use_Meter-small](https://github.com/user-attachments/assets/bb920cc0-bc83-4531-a15c-7ee157bea665)

1. Set the prevailing indoor light level using the _ambient-light-level_ slider ➀.
2. If not already enabled, click the sun icon to enable automatic adjustments ➁.
3. Starting from your chosen level; the application will periodically updates _ambient-light-level_ ➀ in proportion to the expected outdoor sunlight (the adjustment period is set in the _Light Metering Dialog_). 
4. If conditions change, adjust the _ambient-light-level_ slider ➀ to establish a new ratio of indoor to outdoor illumination.

The indoor and outdoor illumination-curves and current-estimates are shown in the _Light Metering Dialog_ ➂, along with the estimate of outdoor lux (Eo) and the Daylight-Factor (DF), the ratio of indoor to outdoor lux.

The daylight-factor, the ratio of indoor/outdoor light, can optionally be saved as part of a Preset.  For example, a "rainy-day" Preset might pre-can might restore a low daylight-factor, where as, a "sunny-day" preset might restore a high one.
