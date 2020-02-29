
This is a complete list of the parameters which can be set via the MAVLink protocol in the EEPROM of your APM to control vehicle behaviour. This list is automatically generated from the latest ardupilot source code, and so may contain parameters which are not yet in the stable released versions of the code. Some parameters may only be available for developers, and are enabled at compile-time.

# Helicopter Parameters

## SYSID_SW_MREV: Eeprom format version number

*Note: This parameter is for advanced users*

This value is incremented when changes are made to the eeprom format

- ReadOnly: True

## SYSID_THISMAV: MAVLink system ID of this vehicle

*Note: This parameter is for advanced users*

Allows setting an individual MAVLink system id for this vehicle to distinguish it from others on the same network

- Range: 1 255

## SYSID_MYGCS: My ground station number

*Note: This parameter is for advanced users*

Allows restricting radio overrides to only come from my ground station

|Value|Meaning|
|:---:|:---:|
|255|Mission Planner and DroidPlanner|
| 252| AP Planner 2|

## PILOT_THR_FILT: Throttle filter cutoff

*Note: This parameter is for advanced users*

Throttle filter cutoff (Hz) - active whenever altitude control is inactive - 0 to disable

- Range: 0 10

- Increment: .5

- Units: Hz

## PILOT_TKOFF_ALT: Pilot takeoff altitude

Altitude that altitude control modes will climb to when a takeoff is triggered with the throttle stick.

- Range: 0.0 1000.0

- Increment: 10

- Units: cm

## PILOT_TKOFF_DZ: Takeoff trigger deadzone

Offset from mid stick at which takeoff is triggered

- Range: 0 500

- Increment: 10

## PILOT_THR_BHV: Throttle stick behavior

Bitmask containing various throttle stick options. Add up the values for options that you want.

- Bitmask: 0:Feedback from mid stick,1:High throttle cancels landing,2:Disarm on land detection

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|Feedback from mid stick|
|2|High throttle cancels landing|
|4|Disarm on land detection|

## TELEM_DELAY: Telemetry startup delay

*Note: This parameter is for advanced users*

The amount of time (in seconds) to delay radio telemetry to prevent an Xbee bricking on power up

- Range: 0 30

- Increment: 1

- Units: s

## GCS_PID_MASK: GCS PID tuning mask

*Note: This parameter is for advanced users*

bitmask of PIDs to send MAVLink PID_TUNING messages for

- Bitmask: 0:Roll,1:Pitch,2:Yaw

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|Roll|
|2|Pitch|
|4|Yaw|

## RTL_ALT: RTL Altitude

The minimum alt above home the vehicle will climb to before returning.  If the vehicle is flying higher than this value it will return at its current altitude.

- Range: 200 8000

- Increment: 1

- Units: cm

## RTL_CONE_SLOPE: RTL cone slope

Defines a cone above home which determines maximum climb

- Range: 0.5 10.0

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Shallow|
|3|Steep|

- Increment: .1

## RTL_SPEED: RTL speed

Defines the speed in cm/s which the aircraft will attempt to maintain horizontally while flying home. If this is set to zero, WPNAV_SPEED will be used instead.

- Range: 0 2000

- Increment: 50

- Units: cm/s

## RTL_ALT_FINAL: RTL Final Altitude

This is the altitude the vehicle will move to as the final stage of Returning to Launch or after completing a mission.  Set to zero to land.

- Range: -1 1000

- Increment: 1

- Units: cm

## RTL_CLIMB_MIN: RTL minimum climb

The vehicle will climb this many cm during the initial climb portion of the RTL

- Range: 0 3000

- Increment: 10

- Units: cm

## RTL_LOIT_TIME: RTL loiter time

Time (in milliseconds) to loiter above home before beginning final descent

- Range: 0 60000

- Increment: 1000

- Units: ms

## RNGFND_GAIN: Rangefinder gain

Used to adjust the speed with which the target altitude is changed when objects are sensed below the copter

- Range: 0.01 2.0

- Increment: 0.01

## FS_GCS_ENABLE: Ground Station Failsafe Enable

Controls whether failsafe will be invoked (and what action to take) when connection with Ground station is lost for at least 5 seconds. NB. The GCS Failsafe is only active when RC_OVERRIDE is being used to control the vehicle.

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled always RTL|
|2|Enabled Continue with Mission in Auto Mode|
|3|Enabled always SmartRTL or RTL|
|4|Enabled always SmartRTL or Land|

## GPS_HDOP_GOOD: GPS Hdop Good

*Note: This parameter is for advanced users*

GPS Hdop value at or below this value represent a good position.  Used for pre-arm checks

- Range: 100 900

## MAG_ENABLE: Compass enable/disable

Setting this to Enabled(1) will enable the compass. Setting this to Disabled(0) will disable the compass

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## SUPER_SIMPLE: Super Simple Mode

Bitmask to enable Super Simple mode for some flight modes. Setting this to Disabled(0) will disable Super Simple Mode

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Mode1|
|2|Mode2|
|3|Mode1+2|
|4|Mode3|
|5|Mode1+3|
|6|Mode2+3|
|7|Mode1+2+3|
|8|Mode4|
|9|Mode1+4|
|10|Mode2+4|
|11|Mode1+2+4|
|12|Mode3+4|
|13|Mode1+3+4|
|14|Mode2+3+4|
|15|Mode1+2+3+4|
|16|Mode5|
|17|Mode1+5|
|18|Mode2+5|
|19|Mode1+2+5|
|20|Mode3+5|
|21|Mode1+3+5|
|22|Mode2+3+5|
|23|Mode1+2+3+5|
|24|Mode4+5|
|25|Mode1+4+5|
|26|Mode2+4+5|
|27|Mode1+2+4+5|
|28|Mode3+4+5|
|29|Mode1+3+4+5|
|30|Mode2+3+4+5|
|31|Mode1+2+3+4+5|
|32|Mode6|
|33|Mode1+6|
|34|Mode2+6|
|35|Mode1+2+6|
|36|Mode3+6|
|37|Mode1+3+6|
|38|Mode2+3+6|
|39|Mode1+2+3+6|
|40|Mode4+6|
|41|Mode1+4+6|
|42|Mode2+4+6|
|43|Mode1+2+4+6|
|44|Mode3+4+6|
|45|Mode1+3+4+6|
|46|Mode2+3+4+6|
|47|Mode1+2+3+4+6|
|48|Mode5+6|
|49|Mode1+5+6|
|50|Mode2+5+6|
|51|Mode1+2+5+6|
|52|Mode3+5+6|
|53|Mode1+3+5+6|
|54|Mode2+3+5+6|
|55|Mode1+2+3+5+6|
|56|Mode4+5+6|
|57|Mode1+4+5+6|
|58|Mode2+4+5+6|
|59|Mode1+2+4+5+6|
|60|Mode3+4+5+6|
|61|Mode1+3+4+5+6|
|62|Mode2+3+4+5+6|
|63|Mode1+2+3+4+5+6|

## WP_YAW_BEHAVIOR: Yaw behaviour during missions

Determines how the autopilot controls the yaw during missions and RTL

|Value|Meaning|
|:---:|:---:|
|0|Never change yaw|
| 1|Face next waypoint|
| 2|Face next waypoint except RTL|
| 3|Face along GPS course|

## LAND_SPEED: Land speed

The descent speed for the final stage of landing in cm/s

- Range: 30 200

- Increment: 10

- Units: cm/s

## LAND_SPEED_HIGH: Land speed high

The descent speed for the first stage of landing in cm/s. If this is zero then WPNAV_SPEED_DN is used

- Range: 0 500

- Increment: 10

- Units: cm/s

## PILOT_SPEED_UP: Pilot maximum vertical speed ascending

The maximum vertical ascending velocity the pilot may request in cm/s

- Range: 50 500

- Increment: 10

- Units: cm/s

## PILOT_ACCEL_Z: Pilot vertical acceleration

The vertical acceleration used when pilot is controlling the altitude

- Range: 50 500

- Increment: 10

- Units: cm/s/s

## FS_THR_ENABLE: Throttle Failsafe Enable

The throttle failsafe allows you to configure a software failsafe activated by a setting on the throttle input channel

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled always RTL|
|2|Enabled Continue with Mission in Auto Mode|
|3|Enabled always Land|
|4|Enabled always SmartRTL or RTL|
|5|Enabled always SmartRTL or Land|

## FS_THR_VALUE: Throttle Failsafe Value

The PWM level in microseconds on channel 3 below which throttle failsafe triggers

- Range: 925 1100

- Increment: 1

- Units: PWM

## THR_DZ: Throttle deadzone

The deadzone above and below mid throttle in PWM microseconds. Used in AltHold, Loiter, PosHold flight modes

- Range: 0 300

- Increment: 1

- Units: PWM

## FLTMODE1: Flight Mode 1

Flight mode when Channel 5 pwm is <= 1230

|Value|Meaning|
|:---:|:---:|
|0|Stabilize|
|1|Acro|
|2|AltHold|
|3|Auto|
|4|Guided|
|5|Loiter|
|6|RTL|
|7|Circle|
|9|Land|
|11|Drift|
|13|Sport|
|14|Flip|
|15|AutoTune|
|16|PosHold|
|17|Brake|
|18|Throw|
|19|Avoid_ADSB|
|20|Guided_NoGPS|
|21|Smart_RTL|
|22|FlowHold|
|23|Follow|

## FLTMODE2: Flight Mode 2

Flight mode when Channel 5 pwm is >1230, <= 1360

|Value|Meaning|
|:---:|:---:|
|0|Stabilize|
|1|Acro|
|2|AltHold|
|3|Auto|
|4|Guided|
|5|Loiter|
|6|RTL|
|7|Circle|
|9|Land|
|11|Drift|
|13|Sport|
|14|Flip|
|15|AutoTune|
|16|PosHold|
|17|Brake|
|18|Throw|
|19|Avoid_ADSB|
|20|Guided_NoGPS|
|21|Smart_RTL|
|22|FlowHold|
|23|Follow|

## FLTMODE3: Flight Mode 3

Flight mode when Channel 5 pwm is >1360, <= 1490

|Value|Meaning|
|:---:|:---:|
|0|Stabilize|
|1|Acro|
|2|AltHold|
|3|Auto|
|4|Guided|
|5|Loiter|
|6|RTL|
|7|Circle|
|9|Land|
|11|Drift|
|13|Sport|
|14|Flip|
|15|AutoTune|
|16|PosHold|
|17|Brake|
|18|Throw|
|19|Avoid_ADSB|
|20|Guided_NoGPS|
|21|Smart_RTL|
|22|FlowHold|
|23|Follow|

## FLTMODE4: Flight Mode 4

Flight mode when Channel 5 pwm is >1490, <= 1620

|Value|Meaning|
|:---:|:---:|
|0|Stabilize|
|1|Acro|
|2|AltHold|
|3|Auto|
|4|Guided|
|5|Loiter|
|6|RTL|
|7|Circle|
|9|Land|
|11|Drift|
|13|Sport|
|14|Flip|
|15|AutoTune|
|16|PosHold|
|17|Brake|
|18|Throw|
|19|Avoid_ADSB|
|20|Guided_NoGPS|
|21|Smart_RTL|
|22|FlowHold|
|23|Follow|

## FLTMODE5: Flight Mode 5

Flight mode when Channel 5 pwm is >1620, <= 1749

|Value|Meaning|
|:---:|:---:|
|0|Stabilize|
|1|Acro|
|2|AltHold|
|3|Auto|
|4|Guided|
|5|Loiter|
|6|RTL|
|7|Circle|
|9|Land|
|11|Drift|
|13|Sport|
|14|Flip|
|15|AutoTune|
|16|PosHold|
|17|Brake|
|18|Throw|
|19|Avoid_ADSB|
|20|Guided_NoGPS|
|21|Smart_RTL|
|22|FlowHold|
|23|Follow|

## FLTMODE6: Flight Mode 6

Flight mode when Channel 5 pwm is >=1750

|Value|Meaning|
|:---:|:---:|
|0|Stabilize|
|1|Acro|
|2|AltHold|
|3|Auto|
|4|Guided|
|5|Loiter|
|6|RTL|
|7|Circle|
|9|Land|
|11|Drift|
|13|Sport|
|14|Flip|
|15|AutoTune|
|16|PosHold|
|17|Brake|
|18|Throw|
|19|Avoid_ADSB|
|20|Guided_NoGPS|
|21|Smart_RTL|
|22|FlowHold|
|23|Follow|

## FLTMODE_CH: Flightmode channel

*Note: This parameter is for advanced users*

RC Channel to use for flight mode control

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|5|Channel5|
|6|Channel6|
|7|Channel7|
|8|Channel8|

## SIMPLE: Simple mode bitmask

*Note: This parameter is for advanced users*

Bitmask which holds which flight modes use simple heading mode (eg bit 0 = 1 means Flight Mode 0 uses simple mode)

## LOG_BITMASK: Log bitmask

4 byte bitmap of log types to enable

- Bitmask: 0:ATTITUDE_FAST,1:ATTITUDE_MED,2:GPS,3:PM,4:CTUN,5:NTUN,6:RCIN,7:IMU,8:CMD,9:CURRENT,10:RCOUT,11:OPTFLOW,12:PID,13:COMPASS,14:INAV,15:CAMERA,17:MOTBATT,18:IMU_FAST,19:IMU_RAW

|Value|Meaning|
|:---:|:---:|
|830|Default|
|894|Default+RCIN|
|958|Default+IMU|
|1854|Default+Motors|
|-6146|NearlyAll-AC315|
|45054|NearlyAll|
|131071|All+FastATT|
|262142|All+MotBatt|
|393214|All+FastIMU|
|397310|All+FastIMU+PID|
|655358|All+FullIMU|
|0|Disabled|

## ESC_CALIBRATION: ESC Calibration

*Note: This parameter is for advanced users*

Controls whether ArduCopter will enter ESC calibration on the next restart.  Do not adjust this parameter manually.

|Value|Meaning|
|:---:|:---:|
|0|Normal Start-up|
| 1|Start-up in ESC Calibration mode if throttle high|
| 2|Start-up in ESC Calibration mode regardless of throttle|
| 3|Start-up and automatically calibrate ESCs|
| 9|Disabled|

## TUNE: Channel 6 Tuning

Controls which parameters (normally PID gains) are being tuned with transmitter's channel 6 knob

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|Stab Roll/Pitch kP|
|4|Rate Roll/Pitch kP|
|5|Rate Roll/Pitch kI|
|21|Rate Roll/Pitch kD|
|3|Stab Yaw kP|
|6|Rate Yaw kP|
|26|Rate Yaw kD|
|56|Rate Yaw Filter|
|55|Motor Yaw Headroom|
|14|AltHold kP|
|7|Throttle Rate kP|
|34|Throttle Accel kP|
|35|Throttle Accel kI|
|36|Throttle Accel kD|
|12|Loiter Pos kP|
|22|Velocity XY kP|
|28|Velocity XY kI|
|10|WP Speed|
|25|Acro RollPitch kP|
|40|Acro Yaw kP|
|45|RC Feel|
|13|Heli Ext Gyro|
|38|Declination|
|39|Circle Rate|
|41|RangeFinder Gain|
|46|Rate Pitch kP|
|47|Rate Pitch kI|
|48|Rate Pitch kD|
|49|Rate Roll kP|
|50|Rate Roll kI|
|51|Rate Roll kD|
|52|Rate Pitch FF|
|53|Rate Roll FF|
|54|Rate Yaw FF|
|57|Winch|

## TUNE_LOW: Tuning minimum

The minimum value that will be applied to the parameter currently being tuned with the transmitter's channel 6 knob

- Range: 0 32767

## TUNE_HIGH: Tuning maximum

The maximum value that will be applied to the parameter currently being tuned with the transmitter's channel 6 knob

- Range: 0 32767

## FRAME_TYPE: Frame Type (+, X, V, etc)

Controls motor mixing for multicopters.  Not used for Tri or Traditional Helicopters.

|Value|Meaning|
|:---:|:---:|
|0|Plus|
| 1|X|
| 2|V|
| 3|H|
| 4|V-Tail|
| 5|A-Tail|
| 10|Y6B|

- RebootRequired: True

## CH7_OPT: Channel 7 option

Select which function is performed when CH7 is above 1800 pwm

|Value|Meaning|
|:---:|:---:|
|0|Do Nothing|
| 2|Flip|
| 3|Simple Mode|
| 4|RTL|
| 5|Save Trim|
| 7|Save WP|
| 9|Camera Trigger|
| 10|RangeFinder|
| 11|Fence|
| 13|Super Simple Mode|
| 14|Acro Trainer|
| 15|Sprayer|
| 16|Auto|
| 17|AutoTune|
| 18|Land|
| 19|Gripper|
| 21|Parachute Enable|
| 22|Parachute Release|
| 23|Parachute 3pos|
| 24|Auto Mission Reset|
| 25|AttCon Feed Forward|
| 26|AttCon Accel Limits|
| 27|Retract Mount|
| 28|Relay On/Off|
| 34|Relay2 On/Off|
| 35|Relay3 On/Off|
| 36|Relay4 On/Off|
| 29|Landing Gear|
| 30|Lost Copter Sound|
| 31|Motor Emergency Stop|
| 32|Motor Interlock|
| 33|Brake|
| 37|Throw|
| 38|ADSB-Avoidance|
| 39|PrecLoiter|
| 40|Object Avoidance|
| 41|ArmDisarm|
| 42|SmartRTL|
| 43|Governor|
| 44|Winch Enable|
| 45|WinchControl|
| 100| KillIMU1|
| 101| KillIMU2|

## CH8_OPT: Channel 8 option

Select which function is performed when CH8 is above 1800 pwm

|Value|Meaning|
|:---:|:---:|
|0|Do Nothing|
| 2|Flip|
| 3|Simple Mode|
| 4|RTL|
| 5|Save Trim|
| 7|Save WP|
| 9|Camera Trigger|
| 10|RangeFinder|
| 11|Fence|
| 13|Super Simple Mode|
| 14|Acro Trainer|
| 15|Sprayer|
| 16|Auto|
| 17|AutoTune|
| 18|Land|
| 19|Gripper|
| 21|Parachute Enable|
| 22|Parachute Release|
| 23|Parachute 3pos|
| 24|Auto Mission Reset|
| 25|AttCon Feed Forward|
| 26|AttCon Accel Limits|
| 27|Retract Mount|
| 28|Relay On/Off|
| 34|Relay2 On/Off|
| 35|Relay3 On/Off|
| 36|Relay4 On/Off|
| 29|Landing Gear|
| 30|Lost Copter Sound|
| 31|Motor Emergency Stop|
| 32|Motor Interlock|
| 33|Brake|
| 37|Throw|
| 38|ADSB-Avoidance|
| 39|PrecLoiter|
| 40|Object Avoidance|
| 41|ArmDisarm|
| 42|SmartRTL|
| 43|Governor|
| 44|Winch Enable|
| 45|WinchControl|
| 100| KillIMU1|
| 101| KillIMU2|

## CH9_OPT: Channel 9 option

Select which function is performed when CH9 is above 1800 pwm

|Value|Meaning|
|:---:|:---:|
|0|Do Nothing|
| 2|Flip|
| 3|Simple Mode|
| 4|RTL|
| 5|Save Trim|
| 7|Save WP|
| 9|Camera Trigger|
| 10|RangeFinder|
| 11|Fence|
| 13|Super Simple Mode|
| 14|Acro Trainer|
| 15|Sprayer|
| 16|Auto|
| 17|AutoTune|
| 18|Land|
| 19|Gripper|
| 21|Parachute Enable|
| 22|Parachute Release|
| 23|Parachute 3pos|
| 24|Auto Mission Reset|
| 25|AttCon Feed Forward|
| 26|AttCon Accel Limits|
| 27|Retract Mount|
| 28|Relay On/Off|
| 34|Relay2 On/Off|
| 35|Relay3 On/Off|
| 36|Relay4 On/Off|
| 29|Landing Gear|
| 30|Lost Copter Sound|
| 31|Motor Emergency Stop|
| 32|Motor Interlock|
| 33|Brake|
| 37|Throw|
| 38|ADSB-Avoidance|
| 39|PrecLoiter|
| 40|Object Avoidance|
| 41|ArmDisarm|
| 42|SmartRTL|
| 43|Governor|
| 44|Winch Enable|
| 45|WinchControl|
| 100| KillIMU1|
| 101| KillIMU2|

## CH10_OPT: Channel 10 option

Select which function is performed when CH10 is above 1800 pwm

|Value|Meaning|
|:---:|:---:|
|0|Do Nothing|
| 2|Flip|
| 3|Simple Mode|
| 4|RTL|
| 5|Save Trim|
| 7|Save WP|
| 9|Camera Trigger|
| 10|RangeFinder|
| 11|Fence|
| 13|Super Simple Mode|
| 14|Acro Trainer|
| 15|Sprayer|
| 16|Auto|
| 17|AutoTune|
| 18|Land|
| 19|Gripper|
| 21|Parachute Enable|
| 22|Parachute Release|
| 23|Parachute 3pos|
| 24|Auto Mission Reset|
| 25|AttCon Feed Forward|
| 26|AttCon Accel Limits|
| 27|Retract Mount|
| 28|Relay On/Off|
| 34|Relay2 On/Off|
| 35|Relay3 On/Off|
| 36|Relay4 On/Off|
| 29|Landing Gear|
| 30|Lost Copter Sound|
| 31|Motor Emergency Stop|
| 32|Motor Interlock|
| 33|Brake|
| 37|Throw|
| 38|ADSB-Avoidance|
| 39|PrecLoiter|
| 40|Object Avoidance|
| 41|ArmDisarm|
| 42|SmartRTL|
| 43|Governor|
| 44|Winch Enable|
| 45|WinchControl|
| 100| KillIMU1|
| 101| KillIMU2|

## CH11_OPT: Channel 11 option

Select which function is performed when CH11 is above 1800 pwm

|Value|Meaning|
|:---:|:---:|
|0|Do Nothing|
| 2|Flip|
| 3|Simple Mode|
| 4|RTL|
| 5|Save Trim|
| 7|Save WP|
| 9|Camera Trigger|
| 10|RangeFinder|
| 11|Fence|
| 13|Super Simple Mode|
| 14|Acro Trainer|
| 15|Sprayer|
| 16|Auto|
| 17|AutoTune|
| 18|Land|
| 19|Gripper|
| 21|Parachute Enable|
| 22|Parachute Release|
| 23|Parachute 3pos|
| 24|Auto Mission Reset|
| 25|AttCon Feed Forward|
| 26|AttCon Accel Limits|
| 27|Retract Mount|
| 28|Relay On/Off|
| 34|Relay2 On/Off|
| 35|Relay3 On/Off|
| 36|Relay4 On/Off|
| 29|Landing Gear|
| 30|Lost Copter Sound|
| 31|Motor Emergency Stop|
| 32|Motor Interlock|
| 33|Brake|
| 37|Throw|
| 38|ADSB-Avoidance|
| 39|PrecLoiter|
| 40|Object Avoidance|
| 41|ArmDisarm|
| 42|SmartRTL|
| 43|Governor|
| 44|Winch Enable|
| 45|WinchControl|
| 100| KillIMU1|
| 101| KillIMU2|

## CH12_OPT: Channel 12 option

Select which function is performed when CH12 is above 1800 pwm

|Value|Meaning|
|:---:|:---:|
|0|Do Nothing|
| 2|Flip|
| 3|Simple Mode|
| 4|RTL|
| 5|Save Trim|
| 7|Save WP|
| 9|Camera Trigger|
| 10|RangeFinder|
| 11|Fence|
| 13|Super Simple Mode|
| 14|Acro Trainer|
| 15|Sprayer|
| 16|Auto|
| 17|AutoTune|
| 18|Land|
| 19|Gripper|
| 21|Parachute Enable|
| 22|Parachute Release|
| 23|Parachute 3pos|
| 24|Auto Mission Reset|
| 25|AttCon Feed Forward|
| 26|AttCon Accel Limits|
| 27|Retract Mount|
| 28|Relay On/Off|
| 34|Relay2 On/Off|
| 35|Relay3 On/Off|
| 36|Relay4 On/Off|
| 29|Landing Gear|
| 30|Lost Copter Sound|
| 31|Motor Emergency Stop|
| 32|Motor Interlock|
| 33|Brake|
| 37|Throw|
| 38|ADSB-Avoidance|
| 39|PrecLoiter|
| 40|Object Avoidance|
| 41|ArmDisarm|
| 42|SmartRTL|
| 43|Governor|
| 44|Winch Enable|
| 45|WinchControl|
| 100| KillIMU1|
| 101| KillIMU2|

## DISARM_DELAY: Disarm delay

*Note: This parameter is for advanced users*

Delay before automatic disarm in seconds. A value of zero disables auto disarm.

- Range: 0 127

- Units: s

## ANGLE_MAX: Angle Max

*Note: This parameter is for advanced users*

Maximum lean angle in all flight modes

- Range: 1000 8000

- Units: cdeg

## PHLD_BRAKE_RATE: PosHold braking rate

*Note: This parameter is for advanced users*

PosHold flight mode's rotation rate during braking in deg/sec

- Range: 4 12

- Units: deg/s

## PHLD_BRAKE_ANGLE: PosHold braking angle max

*Note: This parameter is for advanced users*

PosHold flight mode's max lean angle during braking in centi-degrees

- Range: 2000 4500

- Units: cdeg

## LAND_REPOSITION: Land repositioning

*Note: This parameter is for advanced users*

Enables user input during LAND mode, the landing phase of RTL, and auto mode landings.

|Value|Meaning|
|:---:|:---:|
|0|No repositioning|
| 1|Repositioning|

## FS_EKF_ACTION: EKF Failsafe Action

*Note: This parameter is for advanced users*

Controls the action that will be taken when an EKF failsafe is invoked

|Value|Meaning|
|:---:|:---:|
|1|Land|
| 2|AltHold|
| 3|Land even in Stabilize|

## FS_EKF_THRESH: EKF failsafe variance threshold

*Note: This parameter is for advanced users*

Allows setting the maximum acceptable compass and velocity variance

- Values: 0.6:Strict, 0.8:Default, 1.0:Relaxed

## FS_CRASH_CHECK: Crash check enable

*Note: This parameter is for advanced users*

This enables automatic crash checking. When enabled the motors will disarm if a crash is detected.

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
| 1|Enabled|

## RC_SPEED: ESC Update Speed

*Note: This parameter is for advanced users*

This is the speed in Hertz that your ESCs will receive updates

- Range: 50 490

- Increment: 1

- Units: Hz

## ACRO_RP_P: Acro Roll and Pitch P gain

Converts pilot roll and pitch into a desired rate of rotation in ACRO and SPORT mode.  Higher values mean faster rate of rotation.

- Range: 1 10

## ACRO_YAW_P: Acro Yaw P gain

Converts pilot yaw input into a desired rate of rotation.  Higher values mean faster rate of rotation.

- Range: 1 10

## ACRO_BAL_ROLL: Acro Balance Roll

*Note: This parameter is for advanced users*

rate at which roll angle returns to level in acro and sport mode.  A higher value causes the vehicle to return to level faster.

- Range: 0 3

- Increment: 0.1

## ACRO_BAL_PITCH: Acro Balance Pitch

*Note: This parameter is for advanced users*

rate at which pitch angle returns to level in acro and sport mode.  A higher value causes the vehicle to return to level faster.

- Range: 0 3

- Increment: 0.1

## ACRO_TRAINER: Acro Trainer

*Note: This parameter is for advanced users*

Type of trainer used in acro mode

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Leveling|
|2|Leveling and Limited|

## ACRO_RP_EXPO: Acro Roll/Pitch Expo

*Note: This parameter is for advanced users*

Acro roll/pitch Expo to allow faster rotation when stick at edges

- Range: -0.5 1.0

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|0.1|Very Low|
|0.2|Low|
|0.3|Medium|
|0.4|High|
|0.5|Very High|

## AUTOTUNE_AXES: Autotune axis bitmask

1-byte bitmap of axes to autotune

- Bitmask: 0:Roll,1:Pitch,2:Yaw

|Value|Meaning|
|:---:|:---:|
|7|All|
|1|Roll Only|
|2|Pitch Only|
|4|Yaw Only|
|3|Roll and Pitch|
|5|Roll and Yaw|
|6|Pitch and Yaw|

## AUTOTUNE_AGGR: Autotune aggressiveness

Autotune aggressiveness. Defines the bounce back used to detect size of the D term.

- Range: 0.05 0.10

## AUTOTUNE_MIN_D: AutoTune minimum D

Defines the minimum D gain

- Range: 0.001 0.006

## THROW_MOT_START: Start motors before throwing is detected

Used by THROW mode. Controls whether motors will run at the speed set by THR_MIN or will be stopped when armed and waiting for the throw.

|Value|Meaning|
|:---:|:---:|
|0|Stopped|
|1|Running|

## TERRAIN_FOLLOW: Terrain Following use control

This enables terrain following for RTL and LAND flight modes. To use this option TERRAIN_ENABLE must be 1 and the GCS must  support sending terrain data to the aircraft.  In RTL the RTL_ALT will be considered a height above the terrain.  In LAND mode the vehicle will slow to LAND_SPEED 10m above terrain (instead of 10m above home).  This parameter does not affect AUTO and Guided which use a per-command flag to determine if the height is above-home, absolute or above-terrain.

|Value|Meaning|
|:---:|:---:|
|0|Do Not Use in RTL and Land|
|1|Use in RTL and Land|

## WP_NAVALT_MIN: Minimum navigation altitude

This is the altitude in meters above which for navigation can begin. This applies in auto takeoff and auto landing.

- Range: 0 5

## THROW_NEXTMODE: Throw mode's follow up mode

Vehicle will switch to this mode after the throw is successfully completed.  Default is to stay in throw mode (18)

|Value|Meaning|
|:---:|:---:|
|3|Auto|
|4|Guided|
|5|LOITER|
|6|RTL|
|9|Land|
|17|Brake|
|18|Throw|

## THROW_TYPE: Type of Type

Used by THROW mode. Specifies whether Copter is thrown upward or dropped.

|Value|Meaning|
|:---:|:---:|
|0|Upward Throw|
|1|Drop|

## GND_EFFECT_COMP: Ground Effect Compensation Enable/Disable

*Note: This parameter is for advanced users*

Ground Effect Compensation Enable/Disable

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## DEV_OPTIONS: Development options

*Note: This parameter is for advanced users*

Bitmask of developer options. The meanings of the bit fields in this parameter may vary at any time. Developers should check the source code for current meaning

- Bitmask: 0:ADSBMavlinkProcessing,1:DevOptionVFR_HUDRelativeAlt

## ACRO_Y_EXPO: Acro Yaw Expo

*Note: This parameter is for advanced users*

Acro yaw expo to allow faster rotation when stick at edges

- Range: -0.5 1.0

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|0.1|Very Low|
|0.2|Low|
|0.3|Medium|
|0.4|High|
|0.5|Very High|

## ACRO_THR_MID: Acro Thr Mid

*Note: This parameter is for advanced users*

Acro Throttle Mid

- Range: 0 1

## SYSID_ENFORCE: GCS sysid enforcement

*Note: This parameter is for advanced users*

This controls whether packets from other than the expected GCS system ID will be accepted

|Value|Meaning|
|:---:|:---:|
|0|NotEnforced|
|1|Enforced|

## FRAME_CLASS: Frame Class

Controls major frame class for multicopter component

|Value|Meaning|
|:---:|:---:|
|0|Undefined|
| 1|Quad|
| 2|Hexa|
| 3|Octa|
| 4|OctaQuad|
| 5|Y6|
| 6|Heli|
| 7|Tri|
| 8|SingleCopter|
| 9|CoaxCopter|
| 12|DodecaHexa|
| 13|HeliQuad|

- RebootRequired: True

## PILOT_SPEED_DN: Pilot maximum vertical speed descending

The maximum vertical descending velocity the pilot may request in cm/s

- Range: 50 500

- Increment: 10

- Units: cm/s

## LAND_ALT_LOW: Land alt low

*Note: This parameter is for advanced users*

Altitude during Landing at which vehicle slows to LAND_SPEED

- Range: 100 10000

- Increment: 10

- Units: cm

# ADSB Parameters

## ADSB_ENABLE: Enable ADSB

Enable ADS-B

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## ADSB_LIST_MAX: ADSB vehicle list size

*Note: This parameter is for advanced users*

ADSB list size of nearest vehicles. Longer lists take longer to refresh with lower SRx_ADSB values.

- Range: 1 100

## ADSB_LIST_RADIUS: ADSB vehicle list radius filter

*Note: This parameter is for advanced users*

ADSB vehicle list radius filter. Vehicles detected outside this radius will be completely ignored. They will not show up in the SRx_ADSB stream to the GCS and will not be considered in any avoidance calculations.

- Range: 1 100000

## ADSB_ICAO_ID: ICAO_ID vehicle identification number

*Note: This parameter is for advanced users*

ICAO_ID unique vehicle identification number of this aircraft. This is a integer limited to 24bits. If set to 0 then one will be randomly generated. If set to -1 then static information is not sent, transceiver is assumed pre-programmed.

- Range: -1 16777215

## ADSB_EMIT_TYPE: Emitter type

*Note: This parameter is for advanced users*

ADSB classification for the type of vehicle emitting the transponder signal. Default value is 14 (UAV).

|Value|Meaning|
|:---:|:---:|
|0|NoInfo|
|1|Light|
|2|Small|
|3|Large|
|4|HighVortexlarge|
|5|Heavy|
|6|HighlyManuv|
|7|Rotocraft|
|8|RESERVED|
|9|Glider|
|10|LightAir|
|11|Parachute|
|12|UltraLight|
|13|RESERVED|
|14|UAV|
|15|Space|
|16|RESERVED|
|17|EmergencySurface|
|18|ServiceSurface|
|19|PointObstacle|

## ADSB_LEN_WIDTH: Aircraft length and width

*Note: This parameter is for advanced users*

Aircraft length and width dimension options in Length and Width in meters. In most cases, use a value of 1 for smallest size.

|Value|Meaning|
|:---:|:---:|
|0|NO_DATA|
|1|L15W23|
|2|L25W28P5|
|3|L25W34|
|4|L35W33|
|5|L35W38|
|6|L45W39P5|
|7|L45W45|
|8|L55W45|
|9|L55W52|
|10|L65W59P5|
|11|L65W67|
|12|L75W72P5|
|13|L75W80|
|14|L85W80|
|15|L85W90|

## ADSB_OFFSET_LAT: GPS antenna lateral offset

*Note: This parameter is for advanced users*

GPS antenna lateral offset. This describes the physical location offest from center of the GPS antenna on the aircraft.

|Value|Meaning|
|:---:|:---:|
|0|NoData|
|1|Left2m|
|2|Left4m|
|3|Left6m|
|4|Center|
|5|Right2m|
|6|Right4m|
|7|Right6m|

## ADSB_OFFSET_LON: GPS antenna longitudinal offset

*Note: This parameter is for advanced users*

GPS antenna longitudinal offset. This is usually set to 1, Applied By Sensor

|Value|Meaning|
|:---:|:---:|
|0|NO_DATA|
|1|AppliedBySensor|

## ADSB_RF_SELECT: Transceiver RF selection

*Note: This parameter is for advanced users*

Transceiver RF selection for Rx enable and/or Tx enable. This only effects devices that can Tx and Rx. Rx-only devices override this to always be Rx-only.

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Rx-Only|
|2|Tx-Only|
|3|Rx and Tx Enabled|

## ADSB_SQUAWK: Squawk code

*Note: This parameter is for advanced users*

VFR squawk (Mode 3/A) code is a pre-programmed default code when the pilot is flying VFR and not in contact with ATC. In the USA, the VFR squawk code is octal 1200 (hex 0x280, decimal 640) and in most parts of Europe the VFR squawk code is octal 7000. If an invalid octal number is set then it will be reset to 1200.

- Units: octal

## ADSB_RF_CAPABLE: RF capabilities

*Note: This parameter is for advanced users*

Describes your hardware RF In/Out capabilities.

- Bitmask: 0:UAT_in,1:1090ES_in,2:UAT_out,3:1090ES_out

|Value|Meaning|
|:---:|:---:|
|0|Unknown|
|1|Rx UAT only|
|3|Rx UAT and 1090ES|
|7|Rx&Tx UAT and 1090ES|

# AFS Parameters

## AFS_ENABLE: Enable Advanced Failsafe

*Note: This parameter is for advanced users*

This enables the advanced failsafe system. If this is set to zero (disable) then all the other AFS options have no effect

## AFS_MAN_PIN: Manual Pin

*Note: This parameter is for advanced users*

This sets a digital output pin to set high when in manual mode

## AFS_HB_PIN: Heartbeat Pin

*Note: This parameter is for advanced users*

This sets a digital output pin which is cycled at 10Hz when termination is not activated. Note that if a FS_TERM_PIN is set then the heartbeat pin will continue to cycle at 10Hz when termination is activated, to allow the termination board to distinguish between autopilot crash and termination.

## AFS_WP_COMMS: Comms Waypoint

*Note: This parameter is for advanced users*

Waypoint number to navigate to on comms loss

## AFS_GPS_LOSS: GPS Loss Waypoint

*Note: This parameter is for advanced users*

Waypoint number to navigate to on GPS lock loss

## AFS_TERMINATE: Force Terminate

*Note: This parameter is for advanced users*

Can be set in flight to force termination of the heartbeat signal

## AFS_TERM_ACTION: Terminate action

*Note: This parameter is for advanced users*

This can be used to force an action on flight termination. Normally this is handled by an external failsafe board, but you can setup APM to handle it here. Please consult the wiki for more information on the possible values of the parameter

## AFS_TERM_PIN: Terminate Pin

*Note: This parameter is for advanced users*

This sets a digital output pin to set high on flight termination

## AFS_AMSL_LIMIT: AMSL limit

*Note: This parameter is for advanced users*

This sets the AMSL (above mean sea level) altitude limit. If the pressure altitude determined by QNH exceeds this limit then flight termination will be forced. Note that this limit is in meters, whereas pressure altitude limits are often quoted in feet. A value of zero disables the pressure altitude limit.

- Units: m

## AFS_AMSL_ERR_GPS: Error margin for GPS based AMSL limit

*Note: This parameter is for advanced users*

This sets margin for error in GPS derived altitude limit. This error margin is only used if the barometer has failed. If the barometer fails then the GPS will be used to enforce the AMSL_LIMIT, but this margin will be subtracted from the AMSL_LIMIT first, to ensure that even with the given amount of GPS altitude error the pressure altitude is not breached. OBC users should set this to comply with their D2 safety case. A value of -1 will mean that barometer failure will lead to immediate termination.

- Units: m

## AFS_QNH_PRESSURE: QNH pressure

*Note: This parameter is for advanced users*

This sets the QNH pressure in millibars to be used for pressure altitude in the altitude limit. A value of zero disables the altitude limit.

- Units: mbar

## AFS_MAX_GPS_LOSS: Maximum number of GPS loss events

*Note: This parameter is for advanced users*

Maximum number of GPS loss events before the aircraft stops returning to mission on GPS recovery. Use zero to allow for any number of GPS loss events.

## AFS_MAX_COM_LOSS: Maximum number of comms loss events

*Note: This parameter is for advanced users*

Maximum number of comms loss events before the aircraft stops returning to mission on comms recovery. Use zero to allow for any number of comms loss events.

## AFS_GEOFENCE: Enable geofence Advanced Failsafe

*Note: This parameter is for advanced users*

This enables the geofence part of the AFS. Will only be in effect if AFS_ENABLE is also 1

## AFS_RC: Enable RC Advanced Failsafe

*Note: This parameter is for advanced users*

This enables the RC part of the AFS. Will only be in effect if AFS_ENABLE is also 1

## AFS_RC_MAN_ONLY: Enable RC Termination only in manual control modes

*Note: This parameter is for advanced users*

If this parameter is set to 1, then an RC loss will only cause the plane to terminate in manual control modes. If it is 0, then the plane will terminate in any flight mode.

## AFS_DUAL_LOSS: Enable dual loss terminate due to failure of both GCS and GPS simultaneously

*Note: This parameter is for advanced users*

This enables the dual loss termination part of the AFS system. If this parameter is 1 and both GPS and the ground control station fail simultaneously, this will be considered a "dual loss" and cause termination.

## AFS_RC_FAIL_TIME: RC failure time

*Note: This parameter is for advanced users*

This is the time in seconds in manual mode that failsafe termination will activate if RC input is lost. For the OBC rules this should be (1.5). Use 0 to disable.

- Units: s

# AHRS Parameters

## AHRS_GPS_GAIN: AHRS GPS gain

*Note: This parameter is for advanced users*

This controls how much to use the GPS to correct the attitude. This should never be set to zero for a plane as it would result in the plane losing control in turns. For a plane please use the default value of 1.0.

- Range: 0.0 1.0

- Increment: .01

## AHRS_GPS_USE: AHRS use GPS for navigation

*Note: This parameter is for advanced users*

This controls whether to use dead-reckoning or GPS based navigation. If set to 0 then the GPS won't be used for navigation, and only dead reckoning will be used. A value of zero should never be used for normal flight. Currently this affects only the DCM-based AHRS: the EKF uses GPS whenever it is available.

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## AHRS_YAW_P: Yaw P

*Note: This parameter is for advanced users*

This controls the weight the compass or GPS has on the heading. A higher value means the heading will track the yaw source (GPS or compass) more rapidly.

- Range: 0.1 0.4

- Increment: .01

## AHRS_RP_P: AHRS RP_P

*Note: This parameter is for advanced users*

This controls how fast the accelerometers correct the attitude

- Range: 0.1 0.4

- Increment: .01

## AHRS_WIND_MAX: Maximum wind

*Note: This parameter is for advanced users*

This sets the maximum allowable difference between ground speed and airspeed. This allows the plane to cope with a failing airspeed sensor. A value of zero means to use the airspeed as is.

- Range: 0 127

- Increment: 1

- Units: m/s

## AHRS_TRIM_X: AHRS Trim Roll

Compensates for the roll angle difference between the control board and the frame. Positive values make the vehicle roll right.

- Range: -0.1745 +0.1745

- Increment: 0.01

- Units: rad

## AHRS_TRIM_Y: AHRS Trim Pitch

Compensates for the pitch angle difference between the control board and the frame. Positive values make the vehicle pitch up/back.

- Range: -0.1745 +0.1745

- Increment: 0.01

- Units: rad

## AHRS_TRIM_Z: AHRS Trim Yaw

*Note: This parameter is for advanced users*

Not Used

- Range: -0.1745 +0.1745

- Increment: 0.01

- Units: rad

## AHRS_ORIENTATION: Board Orientation

*Note: This parameter is for advanced users*

Overall board orientation relative to the standard orientation for the board type. This rotates the IMU and compass readings to allow the board to be oriented in your vehicle at any 90 or 45 degree angle. This option takes affect on next boot. After changing you will need to re-level your vehicle.

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|Yaw45|
|2|Yaw90|
|3|Yaw135|
|4|Yaw180|
|5|Yaw225|
|6|Yaw270|
|7|Yaw315|
|8|Roll180|
|9|Roll180Yaw45|
|10|Roll180Yaw90|
|11|Roll180Yaw135|
|12|Pitch180|
|13|Roll180Yaw225|
|14|Roll180Yaw270|
|15|Roll180Yaw315|
|16|Roll90|
|17|Roll90Yaw45|
|18|Roll90Yaw90|
|19|Roll90Yaw135|
|20|Roll270|
|21|Roll270Yaw45|
|22|Roll270Yaw90|
|23|Roll270Yaw135|
|24|Pitch90|
|25|Pitch270|
|26|Pitch180Yaw90|
|27|Pitch180Yaw270|
|28|Roll90Pitch90|
|29|Roll180Pitch90|
|30|Roll270Pitch90|
|31|Roll90Pitch180|
|32|Roll270Pitch180|
|33|Roll90Pitch270|
|34|Roll180Pitch270|
|35|Roll270Pitch270|
|36|Roll90Pitch180Yaw90|
|37|Roll90Yaw270|
|38|Yaw293Pitch68Roll180|
|39|Pitch315|
|40|Roll90Pitch315|
|100|Custom|

## AHRS_COMP_BETA: AHRS Velocity Complementary Filter Beta Coefficient

*Note: This parameter is for advanced users*

This controls the time constant for the cross-over frequency used to fuse AHRS (airspeed and heading) and GPS data to estimate ground velocity. Time constant is 0.1/beta. A larger time constant will use GPS data less and a small time constant will use air data less.

- Range: 0.001 0.5

- Increment: .01

## AHRS_GPS_MINSATS: AHRS GPS Minimum satellites

*Note: This parameter is for advanced users*

Minimum number of satellites visible to use GPS for velocity based corrections attitude correction. This defaults to 6, which is about the point at which the velocity numbers from a GPS become too unreliable for accurate correction of the accelerometers.

- Range: 0 10

- Increment: 1

## AHRS_EKF_TYPE: Use NavEKF Kalman filter for attitude and position estimation

*Note: This parameter is for advanced users*

This controls which NavEKF Kalman filter version is used for attitude and position estimation

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|2|Enable EKF2|
|3|Enable EKF3|

## AHRS_CUSTOM_ROLL: Board orientation roll offset

*Note: This parameter is for advanced users*

Autopilot mounting position roll offset. Positive values = roll right, negative values = roll left. This parameter is only used when AHRS_ORIENTATION is set to CUSTOM.

- Range: -180 180

- Increment: 1

- Units: deg

## AHRS_CUSTOM_PIT: Board orientation pitch offset

*Note: This parameter is for advanced users*

Autopilot mounting position pitch offset. Positive values = pitch up, negative values = pitch down. This parameter is only used when AHRS_ORIENTATION is set to CUSTOM.

- Range: -180 180

- Increment: 1

- Units: deg

## AHRS_CUSTOM_YAW: Board orientation yaw offset

*Note: This parameter is for advanced users*

Autopilot mounting position yaw offset. Positive values = yaw right, negative values = yaw left. This parameter is only used when AHRS_ORIENTATION is set to CUSTOM.

- Range: -180 180

- Increment: 1

- Units: deg

# ARMING Parameters

## ARMING_REQUIRE: Require Arming Motors 

*Note: This parameter is for advanced users*

Arming disabled until some requirements are met. If 0, there are no requirements (arm immediately).  If 1, require rudder stick or GCS arming before arming motors and sends the minimum throttle PWM value to the throttle channel when disarmed.  If 2, require rudder stick or GCS arming and send 0 PWM to throttle channel when disarmed. See the ARMING_CHECK_* parameters to see what checks are done before arming. Note, if setting this parameter to 0 a reboot is required to arm the plane.  Also note, even with this parameter at 0, if ARMING_CHECK parameter is not also zero the plane may fail to arm throttle at boot due to a pre-arm check failure.

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|THR_MIN PWM when disarmed|
|2|0 PWM when disarmed|

## ARMING_CHECK: Arm Checks to Peform (bitmask)

Checks prior to arming motor. This is a bitmask of checks that will be performed before allowing arming. The default is no checks, allowing arming at any time. You can select whatever checks you prefer by adding together the values of each check type to set this parameter. For example, to only allow arming when you have GPS lock and no RC failsafe you would set ARMING_CHECK to 72. For most users it is recommended that you set this to 1 to enable all checks.

- Bitmask: 0:All,1:Barometer,2:Compass,3:GPS lock,4:INS,5:Parameters,6:RC Channels,7:Board voltage,8:Battery Level,10:Logging Available,11:Hardware safety switch,12:GPS Configuration

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|All|
|2|Barometer|
|4|Compass|
|8|GPS Lock|
|16|INS(INertial Sensors - accels & gyros)|
|32|Parameters(unused)|
|64|RC Channels|
|128|Board voltage|
|256|Battery Level|
|1024|LoggingAvailable|
|2048|Hardware safety switch|
|4096|GPS configuration|

## ARMING_ACCTHRESH: Accelerometer error threshold

*Note: This parameter is for advanced users*

Accelerometer error threshold used to determine inconsistent accelerometers. Compares this error range to other accelerometers to detect a hardware or calibration error. Lower value means tighter check and harder to pass arming check. Not all accelerometers are created equal.

- Range: 0.25 3.0

- Units: m/s/s

## ARMING_VOLT_MIN: Arming voltage minimum on the first battery

The minimum voltage of the first battery required to arm, 0 disables the check

- Increment: 0.1 

- Units: V

## ARMING_VOLT2_MIN: Arming voltage minimum on the second battery

The minimum voltage of the second battery required to arm, 0 disables the check

- Increment: 0.1 

- Units: V

## ARMING_RUDDER: Arming with Rudder enable/disable

*Note: This parameter is for advanced users*

Allow arm/disarm by rudder input. When enabled arming can be done with right rudder, disarming with left rudder. Rudder arming only works in manual throttle modes with throttle at zero +- deadzone (RCx_DZ)

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|ArmingOnly|
|2|ArmOrDisarm|

# ATC Parameters

## ATC_SLEW_YAW: Yaw target slew rate

*Note: This parameter is for advanced users*

Maximum rate the yaw target can be updated in Loiter, RTL, Auto flight modes

- Range: 500 18000

- Increment: 100

- Units: cdeg/s

## ATC_ACCEL_Y_MAX: Acceleration Max for Yaw

*Note: This parameter is for advanced users*

Maximum acceleration in yaw axis

- Range: 0 72000

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
| 9000|VerySlow|
| 18000|Slow|
| 36000|Medium|
| 54000|Fast|

- Increment: 1000

- Units: cdeg/s/s

## ATC_RATE_FF_ENAB: Rate Feedforward Enable

*Note: This parameter is for advanced users*

Controls whether body-frame rate feedfoward is enabled or disabled

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
| 1|Enabled|

## ATC_ACCEL_R_MAX: Acceleration Max for Roll

*Note: This parameter is for advanced users*

Maximum acceleration in roll axis

- Range: 0 180000

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
| 30000|VerySlow|
| 72000|Slow|
| 108000|Medium|
| 162000|Fast|

- Increment: 1000

- Units: cdeg/s/s

## ATC_ACCEL_P_MAX: Acceleration Max for Pitch

*Note: This parameter is for advanced users*

Maximum acceleration in pitch axis

- Range: 0 180000

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
| 30000|VerySlow|
| 72000|Slow|
| 108000|Medium|
| 162000|Fast|

- Increment: 1000

- Units: cdeg/s/s

## ATC_ANGLE_BOOST: Angle Boost

*Note: This parameter is for advanced users*

Angle Boost increases output throttle as the vehicle leans to reduce loss of altitude

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
| 1|Enabled|

## ATC_ANG_RLL_P: Roll axis angle controller P gain

Roll axis angle controller P gain.  Converts the error between the desired roll angle and actual angle to a desired roll rate

- Range: 3.000 12.000

## ATC_ANG_PIT_P: Pitch axis angle controller P gain

Pitch axis angle controller P gain.  Converts the error between the desired pitch angle and actual angle to a desired pitch rate

- Range: 3.000 12.000

## ATC_ANG_YAW_P: Yaw axis angle controller P gain

Yaw axis angle controller P gain.  Converts the error between the desired yaw angle and actual angle to a desired yaw rate

- Range: 3.000 6.000

## ATC_ANG_LIM_TC: Angle Limit (to maintain altitude) Time Constant

*Note: This parameter is for advanced users*

Angle Limit (to maintain altitude) Time Constant

- Range: 0.5 10.0

## ATC_RATE_R_MAX: Angular Velocity Max for Roll

*Note: This parameter is for advanced users*

Maximum angular velocity in roll axis

- Range: 0 1080

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
| 360|Slow|
| 720|Medium|
| 1080|Fast|

- Increment: 1

- Units: deg/s

## ATC_RATE_P_MAX: Angular Velocity Max for Pitch

*Note: This parameter is for advanced users*

Maximum angular velocity in pitch axis

- Range: 0 1080

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
| 360|Slow|
| 720|Medium|
| 1080|Fast|

- Increment: 1

- Units: deg/s

## ATC_RATE_Y_MAX: Angular Velocity Max for Pitch

*Note: This parameter is for advanced users*

Maximum angular velocity in pitch axis

- Range: 0 1080

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
| 360|Slow|
| 720|Medium|
| 1080|Fast|

- Increment: 1

- Units: deg/s

## ATC_INPUT_TC: Attitude control input time constant (aka smoothing)

Attitude control input time constant.  Low numbers lead to sharper response, higher numbers to softer response

- Range: 0 1

- Values: 0.5:Very Soft, 0.2:Soft, 0.15:Medium, 0.1:Crisp, 0.05:Very Crisp

- Increment: 0.01

- Units: s

## ATC_RAT_RLL_P: Roll axis rate controller P gain

Roll axis rate controller P gain.  Converts the difference between desired roll rate and actual roll rate into a motor speed output

- Range: 0.05 0.5

- Increment: 0.005

## ATC_RAT_RLL_I: Roll axis rate controller I gain

Roll axis rate controller I gain.  Corrects long-term difference in desired roll rate vs actual roll rate

- Range: 0.01 2.0

- Increment: 0.01

## ATC_RAT_RLL_IMAX: Roll axis rate controller I gain maximum

Roll axis rate controller I gain maximum.  Constrains the maximum motor output that the I gain will output

- Range: 0 1

- Increment: 0.01

- Units: %

## ATC_RAT_RLL_D: Roll axis rate controller D gain

Roll axis rate controller D gain.  Compensates for short-term change in desired roll rate vs actual roll rate

- Range: 0.0 0.02

- Increment: 0.001

## ATC_RAT_RLL_FF: Roll axis rate controller feed forward

Roll axis rate controller feed forward

- Range: 0 0.5

- Increment: 0.001

## ATC_RAT_RLL_FILT: Roll axis rate controller input frequency in Hz

Roll axis rate controller input frequency in Hz

- Range: 1 100

- Increment: 1

- Units: Hz

## ATC_RAT_PIT_P: Pitch axis rate controller P gain

Pitch axis rate controller P gain.  Converts the difference between desired pitch rate and actual pitch rate into a motor speed output

- Range: 0.05 0.50

- Increment: 0.005

## ATC_RAT_PIT_I: Pitch axis rate controller I gain

Pitch axis rate controller I gain.  Corrects long-term difference in desired pitch rate vs actual pitch rate

- Range: 0.01 2.0

- Increment: 0.01

## ATC_RAT_PIT_IMAX: Pitch axis rate controller I gain maximum

Pitch axis rate controller I gain maximum.  Constrains the maximum motor output that the I gain will output

- Range: 0 1

- Increment: 0.01

- Units: %

## ATC_RAT_PIT_D: Pitch axis rate controller D gain

Pitch axis rate controller D gain.  Compensates for short-term change in desired pitch rate vs actual pitch rate

- Range: 0.0 0.02

- Increment: 0.001

## ATC_RAT_PIT_FF: Pitch axis rate controller feed forward

Pitch axis rate controller feed forward

- Range: 0 0.5

- Increment: 0.001

## ATC_RAT_PIT_FILT: Pitch axis rate controller input frequency in Hz

Pitch axis rate controller input frequency in Hz

- Range: 1 100

- Increment: 1

- Units: Hz

## ATC_RAT_YAW_P: Yaw axis rate controller P gain

Yaw axis rate controller P gain.  Converts the difference between desired yaw rate and actual yaw rate into a motor speed output

- Range: 0.10 2.50

- Increment: 0.005

## ATC_RAT_YAW_I: Yaw axis rate controller I gain

Yaw axis rate controller I gain.  Corrects long-term difference in desired yaw rate vs actual yaw rate

- Range: 0.010 1.0

- Increment: 0.01

## ATC_RAT_YAW_IMAX: Yaw axis rate controller I gain maximum

Yaw axis rate controller I gain maximum.  Constrains the maximum motor output that the I gain will output

- Range: 0 1

- Increment: 0.01

- Units: %

## ATC_RAT_YAW_D: Yaw axis rate controller D gain

Yaw axis rate controller D gain.  Compensates for short-term change in desired yaw rate vs actual yaw rate

- Range: 0.000 0.02

- Increment: 0.001

## ATC_RAT_YAW_FF: Yaw axis rate controller feed forward

Yaw axis rate controller feed forward

- Range: 0 0.5

- Increment: 0.001

## ATC_RAT_YAW_FILT: Yaw axis rate controller input frequency in Hz

Yaw axis rate controller input frequency in Hz

- Range: 1 10

- Increment: 1

- Units: Hz

## ATC_THR_MIX_MIN: Throttle Mix Minimum

*Note: This parameter is for advanced users*

Throttle vs attitude control prioritisation used when landing (higher values mean we prioritise attitude control over throttle)

- Range: 0.1 0.25

## ATC_THR_MIX_MAX: Throttle Mix Maximum

*Note: This parameter is for advanced users*

Throttle vs attitude control prioritisation used during active flight (higher values mean we prioritise attitude control over throttle)

- Range: 0.5 0.9

## ATC_THR_MIX_MAN: Throttle Mix Manual

*Note: This parameter is for advanced users*

Throttle vs attitude control prioritisation used during manual flight (higher values mean we prioritise attitude control over throttle)

- Range: 0.1 0.9

## ATC_HOVR_ROL_TRM: Hover Roll Trim

*Note: This parameter is for advanced users*

Trim the hover roll angle to counter tail rotor thrust in a hover

- Range: 0 1000

- Units: cdeg

## ATC_RAT_RLL_P: Roll axis rate controller P gain

Roll axis rate controller P gain.  Converts the difference between desired roll rate and actual roll rate into a motor speed output

- Range: 0.08 0.35

- Increment: 0.005

## ATC_RAT_RLL_I: Roll axis rate controller I gain

Roll axis rate controller I gain.  Corrects long-term difference in desired roll rate vs actual roll rate

- Range: 0.01 0.6

- Increment: 0.01

## ATC_RAT_RLL_IMAX: Roll axis rate controller I gain maximum

Roll axis rate controller I gain maximum.  Constrains the maximum motor output that the I gain will output

- Range: 0 1

- Increment: 0.01

## ATC_RAT_RLL_D: Roll axis rate controller D gain

Roll axis rate controller D gain.  Compensates for short-term change in desired roll rate vs actual roll rate

- Range: 0.001 0.03

- Increment: 0.001

## ATC_RAT_RLL_FF: Roll axis rate controller feed forward

Roll axis rate controller feed forward

- Range: 0 0.5

- Increment: 0.001

## ATC_RAT_RLL_FILT: Roll axis rate controller input frequency in Hz

Roll axis rate controller input frequency in Hz

- Range: 1 20

- Increment: 1

- Units: Hz

## ATC_RAT_PIT_P: Pitch axis rate controller P gain

Pitch axis rate controller P gain.  Converts the difference between desired pitch rate and actual pitch rate into a motor speed output

- Range: 0.08 0.35

- Increment: 0.005

## ATC_RAT_PIT_I: Pitch axis rate controller I gain

Pitch axis rate controller I gain.  Corrects long-term difference in desired pitch rate vs actual pitch rate

- Range: 0.01 0.6

- Increment: 0.01

## ATC_RAT_PIT_IMAX: Pitch axis rate controller I gain maximum

Pitch axis rate controller I gain maximum.  Constrains the maximum motor output that the I gain will output

- Range: 0 1

- Increment: 0.01

## ATC_RAT_PIT_D: Pitch axis rate controller D gain

Pitch axis rate controller D gain.  Compensates for short-term change in desired pitch rate vs actual pitch rate

- Range: 0.001 0.03

- Increment: 0.001

## ATC_RAT_PIT_FF: Pitch axis rate controller feed forward

Pitch axis rate controller feed forward

- Range: 0 0.5

- Increment: 0.001

## ATC_RAT_PIT_FILT: Pitch axis rate controller input frequency in Hz

Pitch axis rate controller input frequency in Hz

- Range: 1 20

- Increment: 1

- Units: Hz

## ATC_RAT_YAW_P: Yaw axis rate controller P gain

Yaw axis rate controller P gain.  Converts the difference between desired yaw rate and actual yaw rate into a motor speed output

- Range: 0.180 0.60

- Increment: 0.005

## ATC_RAT_YAW_I: Yaw axis rate controller I gain

Yaw axis rate controller I gain.  Corrects long-term difference in desired yaw rate vs actual yaw rate

- Range: 0.01 0.06

- Increment: 0.01

## ATC_RAT_YAW_IMAX: Yaw axis rate controller I gain maximum

Yaw axis rate controller I gain maximum.  Constrains the maximum motor output that the I gain will output

- Range: 0 1

- Increment: 0.01

## ATC_RAT_YAW_D: Yaw axis rate controller D gain

Yaw axis rate controller D gain.  Compensates for short-term change in desired yaw rate vs actual yaw rate

- Range: 0.000 0.02

- Increment: 0.001

## ATC_RAT_YAW_FF: Yaw axis rate controller feed forward

Yaw axis rate controller feed forward

- Range: 0 0.5

- Increment: 0.001

## ATC_RAT_YAW_FILT: Yaw axis rate controller input frequency in Hz

Yaw axis rate controller input frequency in Hz

- Range: 1 20

- Increment: 1

- Units: Hz

## ATC_PIRO_COMP: Piro Comp Enable

*Note: This parameter is for advanced users*

Pirouette compensation enabled

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

# AVD Parameters

## AVD_ENABLE: Enable Avoidance using ADSB

*Note: This parameter is for advanced users*

Enable Avoidance using ADSB

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## AVD_F_RCVRY: Recovery behaviour after a fail event

*Note: This parameter is for advanced users*

Determines what the aircraft will do after a fail event is resolved

|Value|Meaning|
|:---:|:---:|
|0|Remain in AVOID_ADSB|
|1|Resume previous flight mode|
|2|RTL|
|3|Resume if AUTO else Loiter|

## AVD_OBS_MAX: Maximum number of obstacles to track

*Note: This parameter is for advanced users*

Maximum number of obstacles to track

## AVD_W_TIME: Time Horizon Warn

*Note: This parameter is for advanced users*

Aircraft velocity vectors are multiplied by this time to determine closest approach.  If this results in an approach closer than W_DIST_XY or W_DIST_Z then W_ACTION is undertaken (assuming F_ACTION is not undertaken)

- Units: s

## AVD_F_TIME: Time Horizon Fail

*Note: This parameter is for advanced users*

Aircraft velocity vectors are multiplied by this time to determine closest approach.  If this results in an approach closer than F_DIST_XY or F_DIST_Z then F_ACTION is undertaken

- Units: s

## AVD_W_DIST_XY: Distance Warn XY

*Note: This parameter is for advanced users*

Closest allowed projected distance before W_ACTION is undertaken

- Units: m

## AVD_F_DIST_XY: Distance Fail XY

*Note: This parameter is for advanced users*

Closest allowed projected distance before F_ACTION is undertaken

- Units: m

## AVD_W_DIST_Z: Distance Warn Z

*Note: This parameter is for advanced users*

Closest allowed projected distance before BEHAVIOUR_W is undertaken

- Units: m

## AVD_F_DIST_Z: Distance Fail Z

*Note: This parameter is for advanced users*

Closest allowed projected distance before BEHAVIOUR_F is undertaken

- Units: m

## AVD_F_ALT_MIN: ADS-B avoidance minimum altitude

*Note: This parameter is for advanced users*

Minimum altitude for ADS-B avoidance. If the vehicle is below this altitude, no avoidance action will take place. Useful to prevent ADS-B avoidance from activating while below the tree line or around structures. Default of 0 is no minimum.

- Units: m

# AVOID Parameters

## AVOID_ENABLE: Avoidance control enable/disable

Enabled/disable stopping at fence

- Bitmask: 0:StopAtFence,1:UseProximitySensor,2:StopAtBeaconFence

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|StopAtFence|
|2|UseProximitySensor|
|3|StopAtFence and UseProximitySensor|
|4|StopAtBeaconFence|
|7|All|

## AVOID_ANGLE_MAX: Avoidance max lean angle in non-GPS flight modes

Max lean angle used to avoid obstacles while in non-GPS modes

- Range: 0 4500

- Units: cdeg

## AVOID_DIST_MAX: Avoidance distance maximum in non-GPS flight modes

Distance from object at which obstacle avoidance will begin in non-GPS modes

- Range: 1 30

- Units: m

## AVOID_MARGIN: Avoidance distance margin in GPS modes

Vehicle will attempt to stay at least this distance (in meters) from objects while in GPS modes

- Range: 1 10

- Units: m

## AVOID_BEHAVE: Avoidance behaviour

Avoidance behaviour (slide or stop)

|Value|Meaning|
|:---:|:---:|
|0|Slide|
|1|Stop|

# BATT2 Parameters

## BATT2_MONITOR: Battery monitoring

Controls enabling monitoring of the battery's voltage and current

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|3|Analog Voltage Only|
|4|Analog Voltage and Current|
|5|Solo|
|6|Bebop|
|7|SMBus-Maxell|
|8|UAVCAN-BatteryInfo|
|9|BLHeli ESC|

- RebootRequired: True

## BATT2_VOLT_PIN: Battery Voltage sensing pin

Setting this to 0 ~ 13 will enable battery voltage sensing on pins A0 ~ A13. On the PX4-v1 it should be set to 100. On the Pixhawk, Pixracer and NAVIO boards it should be set to 2, Pixhawk2 Power2 is 13.

|Value|Meaning|
|:---:|:---:|
|-1|Disabled|
| 0|A0|
| 1|A1|
| 2|Pixhawk/Pixracer/Navio2/Pixhawk2_PM1|
| 13|Pixhawk2_PM2|
| 100|PX4-v1|

- RebootRequired: True

## BATT2_CURR_PIN: Battery Current sensing pin

Setting this to 0 ~ 13 will enable battery current sensing on pins A0 ~ A13. On the PX4-v1 it should be set to 101. On the Pixhawk, Pixracer and NAVIO boards it should be set to 3, Pixhawk2 Power2 is 14.

|Value|Meaning|
|:---:|:---:|
|-1|Disabled|
| 1|A1|
| 2|A2|
| 3|Pixhawk/Pixracer/Navio2/Pixhawk2_PM1|
| 14|Pixhawk2_PM2|
| 101|PX4-v1|

- RebootRequired: True

## BATT2_VOLT_MULT: Voltage Multiplier

*Note: This parameter is for advanced users*

Used to convert the voltage of the voltage sensing pin (BATT2_VOLT_PIN) to the actual battery's voltage (pin_voltage * VOLT_MULT). For the 3DR Power brick on APM2 or Pixhawk, this should be set to 10.1. For the Pixhawk with the 3DR 4in1 ESC this should be 12.02. For the PX using the PX4IO power supply this should be set to 1.

## BATT2_AMP_PERVLT: Amps per volt

Number of amps that a 1V reading on the current sensor corresponds to. On the APM2 or Pixhawk using the 3DR Power brick this should be set to 17. For the Pixhawk with the 3DR 4in1 ESC this should be 17.

- Units: A/V

## BATT2_AMP_OFFSET: AMP offset

Voltage offset at zero current on current sensor

- Units: V

## BATT2_CAPACITY: Battery capacity

Capacity of the battery in mAh when full

- Increment: 50

- Units: mAh

## BATT2_WATT_MAX: Maximum allowed power (Watts)

*Note: This parameter is for advanced users*

If battery wattage (voltage * current) exceeds this value then the system will reduce max throttle (THR_MAX, TKOFF_THR_MAX and THR_MIN for reverse thrust) to satisfy this limit. This helps limit high current to low C rated batteries regardless of battery voltage. The max throttle will slowly grow back to THR_MAX (or TKOFF_THR_MAX ) and THR_MIN if demanding the current max and under the watt max. Use 0 to disable.

- Increment: 1

- Units: W

## BATT2_SERIAL_NUM: Battery serial number

*Note: This parameter is for advanced users*

Battery serial number, automatically filled in for SMBus batteries, otherwise will be -1. With UAVCAN it is the battery_id.

## BATT2_LOW_TIMER: Low voltage timeout

*Note: This parameter is for advanced users*

This is the timeout in seconds before a low voltage event will be triggered. For aircraft with low C batteries it may be necessary to raise this in order to cope with low voltage on long takeoffs. A value of zero disables low voltage errors.

- Range: 0 120

- Increment: 1

- Units: s

## BATT2_FS_VOLTSRC: Failsafe voltage source

*Note: This parameter is for advanced users*

Voltage type used for detection of low voltage event

|Value|Meaning|
|:---:|:---:|
|0|Raw Voltage|
| 1|Sag Compensated Voltage|

## BATT2_LOW_VOLT: Low battery voltage

Battery voltage that triggers a low battery failsafe. Set to 0 to disable. If the battery voltage drops below this voltage continuously for more then the period specified by the BATT2_LOW_TIMER parameter then the vehicle will perform the failsafe specified by the BATT2_FS_LOW_ACT parameter.

- Increment: 0.1

- Units: V

## BATT2_LOW_MAH: Low battery capacity

Battery capacity at which the low battery failsafe is triggered. Set to 0 to disable battery remaining failsafe. If the battery capacity drops below this level the vehicle will perform the failsafe specified by the BATT2_FS_LOW_ACT parameter.

- Increment: 50

- Units: mAh

## BATT2_CRT_VOLT: Critical battery voltage

Battery voltage that triggers a critical battery failsafe. Set to 0 to disable. If the battery voltage drops below this voltage continuously for more then the period specified by the BATT2_LOW_TIMER parameter then the vehicle will perform the failsafe specified by the BATT2_FS_CRT_ACT parameter.

- Increment: 0.1

- Units: V

## BATT2_CRT_MAH: Battery critical capacity

Battery capacity at which the critical battery failsafe is triggered. Set to 0 to disable battery remaining failsafe. If the battery capacity drops below this level the vehicle will perform the failsafe specified by the BATT2__FS_CRT_ACT parameter.

- Increment: 50

- Units: mAh

## BATT2_FS_LOW_ACT: Low battery failsafe action

What action the vehicle should perform if it hits a low battery failsafe

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|Land|
|2|RTL|
|3|SmartRTL|
|4|SmartRTL or Land|
|5|Terminate|

## BATT2_FS_CRT_ACT: Critical battery failsafe action

What action the vehicle should perform if it hits a critical battery failsafe

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|Land|
|2|RTL|
|3|SmartRTL|
|4|SmartRTL or Land|
|5|Terminate|

# BATT Parameters

## BATT_MONITOR: Battery monitoring

Controls enabling monitoring of the battery's voltage and current

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|3|Analog Voltage Only|
|4|Analog Voltage and Current|
|5|Solo|
|6|Bebop|
|7|SMBus-Maxell|
|8|UAVCAN-BatteryInfo|
|9|BLHeli ESC|

- RebootRequired: True

## BATT_VOLT_PIN: Battery Voltage sensing pin

Setting this to 0 ~ 13 will enable battery voltage sensing on pins A0 ~ A13. On the PX4-v1 it should be set to 100. On the Pixhawk, Pixracer and NAVIO boards it should be set to 2, Pixhawk2 Power2 is 13.

|Value|Meaning|
|:---:|:---:|
|-1|Disabled|
| 0|A0|
| 1|A1|
| 2|Pixhawk/Pixracer/Navio2/Pixhawk2_PM1|
| 13|Pixhawk2_PM2|
| 100|PX4-v1|

- RebootRequired: True

## BATT_CURR_PIN: Battery Current sensing pin

Setting this to 0 ~ 13 will enable battery current sensing on pins A0 ~ A13. On the PX4-v1 it should be set to 101. On the Pixhawk, Pixracer and NAVIO boards it should be set to 3, Pixhawk2 Power2 is 14.

|Value|Meaning|
|:---:|:---:|
|-1|Disabled|
| 1|A1|
| 2|A2|
| 3|Pixhawk/Pixracer/Navio2/Pixhawk2_PM1|
| 14|Pixhawk2_PM2|
| 101|PX4-v1|

- RebootRequired: True

## BATT_VOLT_MULT: Voltage Multiplier

*Note: This parameter is for advanced users*

Used to convert the voltage of the voltage sensing pin (BATT_VOLT_PIN) to the actual battery's voltage (pin_voltage * VOLT_MULT). For the 3DR Power brick on APM2 or Pixhawk, this should be set to 10.1. For the Pixhawk with the 3DR 4in1 ESC this should be 12.02. For the PX using the PX4IO power supply this should be set to 1.

## BATT_AMP_PERVLT: Amps per volt

Number of amps that a 1V reading on the current sensor corresponds to. On the APM2 or Pixhawk using the 3DR Power brick this should be set to 17. For the Pixhawk with the 3DR 4in1 ESC this should be 17.

- Units: A/V

## BATT_AMP_OFFSET: AMP offset

Voltage offset at zero current on current sensor

- Units: V

## BATT_CAPACITY: Battery capacity

Capacity of the battery in mAh when full

- Increment: 50

- Units: mAh

## BATT_WATT_MAX: Maximum allowed power (Watts)

*Note: This parameter is for advanced users*

If battery wattage (voltage * current) exceeds this value then the system will reduce max throttle (THR_MAX, TKOFF_THR_MAX and THR_MIN for reverse thrust) to satisfy this limit. This helps limit high current to low C rated batteries regardless of battery voltage. The max throttle will slowly grow back to THR_MAX (or TKOFF_THR_MAX ) and THR_MIN if demanding the current max and under the watt max. Use 0 to disable.

- Increment: 1

- Units: W

## BATT_SERIAL_NUM: Battery serial number

*Note: This parameter is for advanced users*

Battery serial number, automatically filled in for SMBus batteries, otherwise will be -1. With UAVCAN it is the battery_id.

## BATT_LOW_TIMER: Low voltage timeout

*Note: This parameter is for advanced users*

This is the timeout in seconds before a low voltage event will be triggered. For aircraft with low C batteries it may be necessary to raise this in order to cope with low voltage on long takeoffs. A value of zero disables low voltage errors.

- Range: 0 120

- Increment: 1

- Units: s

## BATT_FS_VOLTSRC: Failsafe voltage source

*Note: This parameter is for advanced users*

Voltage type used for detection of low voltage event

|Value|Meaning|
|:---:|:---:|
|0|Raw Voltage|
| 1|Sag Compensated Voltage|

## BATT_LOW_VOLT: Low battery voltage

Battery voltage that triggers a low battery failsafe. Set to 0 to disable. If the battery voltage drops below this voltage continuously for more then the period specified by the BATT_LOW_TIMER parameter then the vehicle will perform the failsafe specified by the BATT_FS_LOW_ACT parameter.

- Increment: 0.1

- Units: V

## BATT_LOW_MAH: Low battery capacity

Battery capacity at which the low battery failsafe is triggered. Set to 0 to disable battery remaining failsafe. If the battery capacity drops below this level the vehicle will perform the failsafe specified by the BATT_FS_LOW_ACT parameter.

- Increment: 50

- Units: mAh

## BATT_CRT_VOLT: Critical battery voltage

Battery voltage that triggers a critical battery failsafe. Set to 0 to disable. If the battery voltage drops below this voltage continuously for more then the period specified by the BATT_LOW_TIMER parameter then the vehicle will perform the failsafe specified by the BATT_FS_CRT_ACT parameter.

- Increment: 0.1

- Units: V

## BATT_CRT_MAH: Battery critical capacity

Battery capacity at which the critical battery failsafe is triggered. Set to 0 to disable battery remaining failsafe. If the battery capacity drops below this level the vehicle will perform the failsafe specified by the BATT__FS_CRT_ACT parameter.

- Increment: 50

- Units: mAh

## BATT_FS_LOW_ACT: Low battery failsafe action

What action the vehicle should perform if it hits a low battery failsafe

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|Land|
|2|RTL|
|3|SmartRTL|
|4|SmartRTL or Land|
|5|Terminate|

## BATT_FS_CRT_ACT: Critical battery failsafe action

What action the vehicle should perform if it hits a critical battery failsafe

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|Land|
|2|RTL|
|3|SmartRTL|
|4|SmartRTL or Land|
|5|Terminate|

# BCN Parameters

## BCN_TYPE: Beacon based position estimation device type

*Note: This parameter is for advanced users*

What type of beacon based position estimation device is connected

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|Pozyx|
|2|Marvelmind|

## BCN_LATITUDE: Beacon origin's latitude

*Note: This parameter is for advanced users*

Beacon origin's latitude

- Range: -90 90

- Increment: 0.000001

- Units: deg

## BCN_LONGITUDE: Beacon origin's longitude

*Note: This parameter is for advanced users*

Beacon origin's longitude

- Range: -180 180

- Increment: 0.000001

- Units: deg

## BCN_ALT: Beacon origin's altitude above sealevel in meters

*Note: This parameter is for advanced users*

Beacon origin's altitude above sealevel in meters

- Range: 0 10000

- Increment: 1

- Units: m

## BCN_ORIENT_YAW: Beacon systems rotation from north in degrees

*Note: This parameter is for advanced users*

Beacon systems rotation from north in degrees

- Range: -180 +180

- Increment: 1

- Units: deg

# BRD Parameters

## BRD_PWM_COUNT: Auxiliary pin config

*Note: This parameter is for advanced users*

Control assigning of FMU pins to PWM output, timer capture and GPIO. All unassigned pins can be used for GPIO

|Value|Meaning|
|:---:|:---:|
|0|No PWMs|
|2|Two PWMs|
|4|Four PWMs|
|6|Six PWMs|
|7|Three PWMs and One Capture|

- RebootRequired: True

## BRD_SER1_RTSCTS: Serial 1 flow control

*Note: This parameter is for advanced users*

Enable flow control on serial 1 (telemetry 1) on Pixhawk. You must have the RTS and CTS pins connected to your radio. The standard DF13 6 pin connector for a 3DR radio does have those pins connected. If this is set to 2 then flow control will be auto-detected by checking for the output buffer filling on startup. Note that the PX4v1 does not have hardware flow control pins on this port, so you should leave this disabled.

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|
|2|Auto|

- RebootRequired: True

## BRD_SER2_RTSCTS: Serial 2 flow control

*Note: This parameter is for advanced users*

Enable flow control on serial 2 (telemetry 2) on Pixhawk and STATE. You must have the RTS and CTS pins connected to your radio. The standard DF13 6 pin connector for a 3DR radio does have those pins connected. If this is set to 2 then flow control will be auto-detected by checking for the output buffer filling on startup.

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|
|2|Auto|

- RebootRequired: True

## BRD_SAFETYENABLE: Enable use of safety arming switch

This controls the default state of the safety switch at startup. When set to 1 the safety switch will start in the safe state (flashing) at boot. When set to zero the safety switch will start in the unsafe state (solid) at startup. Note that if a safety switch is fitted the user can still control the safety state after startup using the switch. The safety state can also be controlled in software using a MAVLink message.

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

- RebootRequired: True

## BRD_SBUS_OUT:  SBUS output rate

*Note: This parameter is for advanced users*

This sets the SBUS output frame rate in Hz

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|50Hz|
|2|75Hz|
|3|100Hz|
|4|150Hz|
|5|200Hz|
|6|250Hz|
|7|300Hz|

- RebootRequired: True

## BRD_SERIAL_NUM: User-defined serial number

User-defined serial number of this vehicle, it can be any arbitrary number you want and has no effect on the autopilot

- Range: -32768 32767

## BRD_SAFETY_MASK: Channels to which ignore the safety switch state

*Note: This parameter is for advanced users*

A bitmask which controls what channels can move while the safety switch has not been pressed

- Bitmask: 0:Ch1,1:Ch2,2:Ch3,3:Ch4,4:Ch5,5:Ch6,6:Ch7,7:Ch8,8:Ch9,9:Ch10,10:Ch11,11:Ch12,12:Ch13,13:Ch14

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

- RebootRequired: True

## BRD_IMU_TARGTEMP: Target IMU temperature

*Note: This parameter is for advanced users*

This sets the target IMU temperature for boards with controllable IMU heating units. DO NOT SET -1 on The Cube. A value of -1 sets PH1 behaviour 

- Range: -1 80

- Units: degC

## BRD_TYPE: Board type

*Note: This parameter is for advanced users*

This allows selection of a PX4 or VRBRAIN board type. If set to zero then the board type is auto-detected (PX4)

|Value|Meaning|
|:---:|:---:|
|0|AUTO|
|1|PX4V1|
|2|Pixhawk|
|3|Cube/Pixhawk2|
|4|Pixracer|
|5|PixhawkMini|
|6|Pixhawk2Slim|
|7|VRBrain 5.1|
|8|VRBrain 5.2|
|9|VR Micro Brain 5.1|
|10|VR Micro Brain 5.2|
|11|VRBrain Core 1.0|
|12|VRBrain 5.4|
|13|Intel Aero FC|
|20|AUAV2.1|

- RebootRequired: True

## BRD_IO_ENABLE: Enable IO co-processor

*Note: This parameter is for advanced users*

This allows for the IO co-processor on FMUv1 and FMUv2 to be disabled

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

- RebootRequired: True

## BRD_SAFETYOPTION: Options for safety button behavior

This controls the activation of the safety button. It allows you to control if the safety button can be used for safety enable and/or disable, and whether the button is only active when disarmed

- Bitmask: 0:ActiveForSafetyEnable,1:ActiveForSafetyDisable,2:ActiveWhenArmed

## BRD_SD_SLOWDOWN: microSD slowdown

*Note: This parameter is for advanced users*

This is a scaling factor to slow down microSD operation. It can be used on flight board and microSD card combinations where full speed is not reliable. For normal full speed operation a value of 0 should be used.

- Range: 0 32

- Increment: 1

## BRD_OPTIONS: Board options

*Note: This parameter is for advanced users*

Board specific option flags

- Bitmask: 0:Enable hardware watchdog

# BRDRADIO Parameters

## BRD_RADIO_TYPE: Set type of direct attached radio

*Note: This parameter is for advanced users*

This enables support for direct attached radio receivers

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|CYRF6936|

## BRD_RADIO_PROT: protocol

*Note: This parameter is for advanced users*

Select air protocol

|Value|Meaning|
|:---:|:---:|
|0|Auto|
|1|DSM2|
|2|DSMX|

## BRD_RADIO_DEBUG: debug level

*Note: This parameter is for advanced users*

radio debug level

- Range: 0 4

## BRD_RADIO_DISCRC: disable receive CRC

*Note: This parameter is for advanced users*

disable receive CRC (for debug)

|Value|Meaning|
|:---:|:---:|
|0|NotDisabled|
|1|Disabled|

## BRD_RADIO_SIGCH: RSSI signal strength

*Note: This parameter is for advanced users*

Channel to show receive RSSI signal strength, or zero for disabled

- Range: 0 16

## BRD_RADIO_PPSCH: Packet rate channel

*Note: This parameter is for advanced users*

Channel to show received packet-per-second rate, or zero for disabled

- Range: 0 16

## BRD_RADIO_TELEM: Enable telemetry

*Note: This parameter is for advanced users*

If this is non-zero then telemetry packets will be sent over DSM

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## BRD_RADIO_TXPOW: Telemetry Transmit power

*Note: This parameter is for advanced users*

Set telemetry transmit power. This is the power level (from 1 to 8) for telemetry packets sent from the RX to the TX

- Range: 1 8

## BRD_RADIO_FCCTST: Put radio into FCC test mode

*Note: This parameter is for advanced users*

If this is enabled then the radio will continuously transmit as required for FCC testing. The transmit channel is set by the value of the parameter. The radio will not work for RC input while this is enabled

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|MinChannel|
|2|MidChannel|
|3|MaxChannel|
|4|MinChannelCW|
|5|MidChannelCW|
|6|MaxChannelCW|

## BRD_RADIO_STKMD: Stick input mode

*Note: This parameter is for advanced users*

This selects between different stick input modes. The default is mode2, which has throttle on the left stick and pitch on the right stick. You can instead set mode1, which has throttle on the right stick and pitch on the left stick.

|Value|Meaning|
|:---:|:---:|
|1|Mode1|
|2|Mode2|

## BRD_RADIO_TESTCH: Set radio to factory test channel

*Note: This parameter is for advanced users*

This sets the radio to a fixed test channel for factory testing. Using a fixed channel avoids the need for binding in factory testing.

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|TestChan1|
|2|TestChan2|
|3|TestChan3|
|4|TestChan4|
|5|TestChan5|
|6|TestChan6|
|7|TestChan7|
|8|TestChan8|

## BRD_RADIO_TSIGCH: RSSI value channel for telemetry data on transmitter

*Note: This parameter is for advanced users*

Channel to show telemetry RSSI value as received by TX

- Range: 0 16

## BRD_RADIO_TPPSCH: Telemetry PPS channel

*Note: This parameter is for advanced users*

Channel to show telemetry packets-per-second value, as received at TX

- Range: 0 16

## BRD_RADIO_TXMAX: Transmitter transmit power

*Note: This parameter is for advanced users*

Set transmitter maximum transmit power (from 1 to 8)

- Range: 1 8

## BRD_RADIO_BZOFS: Transmitter buzzer adjustment

*Note: This parameter is for advanced users*

Set transmitter buzzer note adjustment (adjust frequency up)

- Range: 0 40

## BRD_RADIO_ABTIME: Auto-bind time

*Note: This parameter is for advanced users*

When non-zero this sets the time with no transmitter packets before we start looking for auto-bind packets.

- Range: 0 120

## BRD_RADIO_ABLVL: Auto-bind level

*Note: This parameter is for advanced users*

This sets the minimum RSSI of an auto-bind packet for it to be accepted. This should be set so that auto-bind will only happen at short range to minimise the change of an auto-bind happening accidentially

- Range: 0 31

# BRDRTC Parameters

## BRD_RTC_TYPES: Allowed sources of RTC time

*Note: This parameter is for advanced users*

Specifies which sources of UTC time will be accepted

- Bitmask: 0:GPS,1:MAVLINK_SYSTEM_TIME,2:HW

# BTN Parameters

## BTN_ENABLE: Enable button reporting

*Note: This parameter is for advanced users*

This enables the button checking module. When this is disabled the parameters for setting button inputs are not visible

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
| 1|Enabled|

## BTN_PIN1: First button Pin

Digital pin number for first button input. 

|Value|Meaning|
|:---:|:---:|
|-1|Disabled|
|50|Pixhawk AUXOUT1|
|51|Pixhawk AUXOUT2|
|52|Pixhawk AUXOUT3|
|53|Pixhawk AUXOUT4|
|54|Pixhawk AUXOUT5|
|55|Pixhawk AUXOUT6|
|111|PX4 FMU Relay1|
|112|PX4 FMU Relay2|
|113|PX4IO Relay1|
|114|PX4IO Relay2|
|115|PX4IO ACC1|
|116|PX4IO ACC2|

## BTN_PIN2: Second button Pin

Digital pin number for second button input. 

|Value|Meaning|
|:---:|:---:|
|-1|Disabled|
|50|Pixhawk AUXOUT1|
|51|Pixhawk AUXOUT2|
|52|Pixhawk AUXOUT3|
|53|Pixhawk AUXOUT4|
|54|Pixhawk AUXOUT5|
|55|Pixhawk AUXOUT6|
|111|PX4 FMU Relay1|
|112|PX4 FMU Relay2|
|113|PX4IO Relay1|
|114|PX4IO Relay2|
|115|PX4IO ACC1|
|116|PX4IO ACC2|

## BTN_PIN3: Third button Pin

Digital pin number for third button input. 

|Value|Meaning|
|:---:|:---:|
|-1|Disabled|
|50|Pixhawk AUXOUT1|
|51|Pixhawk AUXOUT2|
|52|Pixhawk AUXOUT3|
|53|Pixhawk AUXOUT4|
|54|Pixhawk AUXOUT5|
|55|Pixhawk AUXOUT6|
|111|PX4 FMU Relay1|
|112|PX4 FMU Relay2|
|113|PX4IO Relay1|
|114|PX4IO Relay2|
|115|PX4IO ACC1|
|116|PX4IO ACC2|

## BTN_PIN4: Fourth button Pin

Digital pin number for fourth button input. 

|Value|Meaning|
|:---:|:---:|
|-1|Disabled|
|50|Pixhawk AUXOUT1|
|51|Pixhawk AUXOUT2|
|52|Pixhawk AUXOUT3|
|53|Pixhawk AUXOUT4|
|54|Pixhawk AUXOUT5|
|55|Pixhawk AUXOUT6|
|111|PX4 FMU Relay1|
|112|PX4 FMU Relay2|
|113|PX4IO Relay1|
|114|PX4IO Relay2|
|115|PX4IO ACC1|
|116|PX4IO ACC2|

## BTN_REPORT_SEND: Report send time

The duration in seconds that a BUTTON_CHANGE report is repeatedly sent to the GCS regarding a button changing state. Note that the BUTTON_CHANGE message is MAVLink2 only.

- Range: 0 3600

# CAM Parameters

## CAM_TRIGG_TYPE: Camera shutter (trigger) type

how to trigger the camera to take a picture

|Value|Meaning|
|:---:|:---:|
|0|Servo|
|1|Relay|

## CAM_DURATION: Duration that shutter is held open

How long the shutter will be held open in 10ths of a second (i.e. enter 10 for 1second, 50 for 5seconds)

- Range: 0 50

- Units: ds

## CAM_SERVO_ON: Servo ON PWM value

PWM value in microseconds to move servo to when shutter is activated

- Range: 1000 2000

- Units: PWM

## CAM_SERVO_OFF: Servo OFF PWM value

PWM value in microseconds to move servo to when shutter is deactivated

- Range: 1000 2000

- Units: PWM

## CAM_TRIGG_DIST: Camera trigger distance

Distance in meters between camera triggers. If this value is non-zero then the camera will trigger whenever the GPS position changes by this number of meters regardless of what mode the APM is in. Note that this parameter can also be set in an auto mission using the DO_SET_CAM_TRIGG_DIST command, allowing you to enable/disable the triggering of the camera during the flight.

- Range: 0 1000

- Units: m

## CAM_RELAY_ON: Relay ON value

This sets whether the relay goes high or low when it triggers. Note that you should also set RELAY_DEFAULT appropriately for your camera

|Value|Meaning|
|:---:|:---:|
|0|Low|
|1|High|

## CAM_MIN_INTERVAL: Minimum time between photos

Postpone shooting if previous picture was taken less than preset time(ms) ago.

- Range: 0 10000

- Units: ms

## CAM_MAX_ROLL: Maximum photo roll angle.

Postpone shooting if roll is greater than limit. (0=Disable, will shoot regardless of roll).

- Range: 0 180

- Units: deg

## CAM_FEEDBACK_PIN: Camera feedback pin

pin number to use for save accurate camera feedback messages. If set to -1 then don't use a pin flag for this, otherwise this is a pin number which if held high after a picture trigger order, will save camera messages when camera really takes a picture. A universal camera hot shoe is needed. The pin should be held high for at least 2 milliseconds for reliable trigger detection. See also the CAM_FEEDBACK_POL option. If using AUX4 pin on a Pixhawk then a fast capture method is used that allows for the trigger time to be as short as one microsecond.

|Value|Meaning|
|:---:|:---:|
|-1|Disabled|
|50|PX4 AUX1|
|51|PX4 AUX2|
|52|PX4 AUX3|
|53|PX4 AUX4(fast capture)|
|54|PX4 AUX5|
|55|PX4 AUX6|

- RebootRequired: True

## CAM_FEEDBACK_POL: Camera feedback pin polarity

Polarity for feedback pin. If this is 1 then the feedback pin should go high on trigger. If set to 0 then it should go low

|Value|Meaning|
|:---:|:---:|
|0|TriggerLow|
|1|TriggerHigh|

## CAM_AUTO_ONLY: Distance-trigging in AUTO mode only

When enabled, trigging by distance is done in AUTO mode only.

|Value|Meaning|
|:---:|:---:|
|0|Always|
|1|Only when in AUTO|

# CAND1 Parameters

## CAN_D1_PROTOCOL: Enable use of specific protocol over virtual driver

*Note: This parameter is for advanced users*

Enabling this option starts selected protocol that will use this virtual driver

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|UAVCAN|

- RebootRequired: True

# CAND1UC Parameters

## CAN_D1_UC_NODE: UAVCAN node that is used for this network

*Note: This parameter is for advanced users*

UAVCAN node should be set implicitly

- Range: 1 250

## CAN_D1_UC_SRV_BM: RC Out channels to be transmitted as servo over UAVCAN

*Note: This parameter is for advanced users*

Bitmask with one set for channel to be transmitted as a servo command over UAVCAN

- Bitmask: 0: Servo 1, 1: Servo 2, 2: Servo 3, 3: Servo 4, 4: Servo 5, 5: Servo 6, 6: Servo 7, 7: Servo 8, 8: Servo 9, 9: Servo 10, 10: Servo 11, 11: Servo 12, 12: Servo 13, 13: Servo 14, 14: Servo 15

## CAN_D1_UC_ESC_BM: RC Out channels to be transmitted as ESC over UAVCAN

*Note: This parameter is for advanced users*

Bitmask with one set for channel to be transmitted as a ESC command over UAVCAN

- Bitmask: 0: ESC 1, 1: ESC 2, 2: ESC 3, 3: ESC 4, 4: ESC 5, 5: ESC 6, 6: ESC 7, 7: ESC 8, 8: ESC 9, 9: ESC 10, 10: ESC 11, 11: ESC 12, 12: ESC 13, 13: ESC 14, 14: ESC 15, 15: ESC 16

## CAN_D1_UC_SRV_RT: Servo output rate

*Note: This parameter is for advanced users*

Maximum transmit rate for servo outputs

- Range: 1 200

- Units: Hz

# CAND2 Parameters

## CAN_D2_PROTOCOL: Enable use of specific protocol over virtual driver

*Note: This parameter is for advanced users*

Enabling this option starts selected protocol that will use this virtual driver

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|UAVCAN|

- RebootRequired: True

# CAND2UC Parameters

## CAN_D2_UC_NODE: UAVCAN node that is used for this network

*Note: This parameter is for advanced users*

UAVCAN node should be set implicitly

- Range: 1 250

## CAN_D2_UC_SRV_BM: RC Out channels to be transmitted as servo over UAVCAN

*Note: This parameter is for advanced users*

Bitmask with one set for channel to be transmitted as a servo command over UAVCAN

- Bitmask: 0: Servo 1, 1: Servo 2, 2: Servo 3, 3: Servo 4, 4: Servo 5, 5: Servo 6, 6: Servo 7, 7: Servo 8, 8: Servo 9, 9: Servo 10, 10: Servo 11, 11: Servo 12, 12: Servo 13, 13: Servo 14, 14: Servo 15

## CAN_D2_UC_ESC_BM: RC Out channels to be transmitted as ESC over UAVCAN

*Note: This parameter is for advanced users*

Bitmask with one set for channel to be transmitted as a ESC command over UAVCAN

- Bitmask: 0: ESC 1, 1: ESC 2, 2: ESC 3, 3: ESC 4, 4: ESC 5, 5: ESC 6, 6: ESC 7, 7: ESC 8, 8: ESC 9, 9: ESC 10, 10: ESC 11, 11: ESC 12, 12: ESC 13, 13: ESC 14, 14: ESC 15, 15: ESC 16

## CAN_D2_UC_SRV_RT: Servo output rate

*Note: This parameter is for advanced users*

Maximum transmit rate for servo outputs

- Range: 1 200

- Units: Hz

# CAND3 Parameters

## CAN_D3_PROTOCOL: Enable use of specific protocol over virtual driver

*Note: This parameter is for advanced users*

Enabling this option starts selected protocol that will use this virtual driver

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|UAVCAN|

- RebootRequired: True

# CAND3UC Parameters

## CAN_D3_UC_NODE: UAVCAN node that is used for this network

*Note: This parameter is for advanced users*

UAVCAN node should be set implicitly

- Range: 1 250

## CAN_D3_UC_SRV_BM: RC Out channels to be transmitted as servo over UAVCAN

*Note: This parameter is for advanced users*

Bitmask with one set for channel to be transmitted as a servo command over UAVCAN

- Bitmask: 0: Servo 1, 1: Servo 2, 2: Servo 3, 3: Servo 4, 4: Servo 5, 5: Servo 6, 6: Servo 7, 7: Servo 8, 8: Servo 9, 9: Servo 10, 10: Servo 11, 11: Servo 12, 12: Servo 13, 13: Servo 14, 14: Servo 15

## CAN_D3_UC_ESC_BM: RC Out channels to be transmitted as ESC over UAVCAN

*Note: This parameter is for advanced users*

Bitmask with one set for channel to be transmitted as a ESC command over UAVCAN

- Bitmask: 0: ESC 1, 1: ESC 2, 2: ESC 3, 3: ESC 4, 4: ESC 5, 5: ESC 6, 6: ESC 7, 7: ESC 8, 8: ESC 9, 9: ESC 10, 10: ESC 11, 11: ESC 12, 12: ESC 13, 13: ESC 14, 14: ESC 15, 15: ESC 16

## CAN_D3_UC_SRV_RT: Servo output rate

*Note: This parameter is for advanced users*

Maximum transmit rate for servo outputs

- Range: 1 200

- Units: Hz

# CANP1 Parameters

## CAN_P1_DRIVER: Index of virtual driver to be used with physical CAN interface

Enabling this option enables use of CAN buses.

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|First driver|
|2|Second driver|

- RebootRequired: True

## CAN_P1_BITRATE: Bitrate of CAN interface

*Note: This parameter is for advanced users*

Bit rate can be set up to from 10000 to 1000000

- Range: 10000 1000000

## CAN_P1_DEBUG: Level of debug for CAN devices

*Note: This parameter is for advanced users*

Enabling this option will provide debug messages

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Major messages|
|2|All messages|

# CANP2 Parameters

## CAN_P2_DRIVER: Index of virtual driver to be used with physical CAN interface

Enabling this option enables use of CAN buses.

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|First driver|
|2|Second driver|

- RebootRequired: True

## CAN_P2_BITRATE: Bitrate of CAN interface

*Note: This parameter is for advanced users*

Bit rate can be set up to from 10000 to 1000000

- Range: 10000 1000000

## CAN_P2_DEBUG: Level of debug for CAN devices

*Note: This parameter is for advanced users*

Enabling this option will provide debug messages

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Major messages|
|2|All messages|

# CANP3 Parameters

## CAN_P3_DRIVER: Index of virtual driver to be used with physical CAN interface

Enabling this option enables use of CAN buses.

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|First driver|
|2|Second driver|

- RebootRequired: True

## CAN_P3_BITRATE: Bitrate of CAN interface

*Note: This parameter is for advanced users*

Bit rate can be set up to from 10000 to 1000000

- Range: 10000 1000000

## CAN_P3_DEBUG: Level of debug for CAN devices

*Note: This parameter is for advanced users*

Enabling this option will provide debug messages

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Major messages|
|2|All messages|

# CHUTE Parameters

## CHUTE_ENABLED: Parachute release enabled or disabled

Parachute release enabled or disabled

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## CHUTE_TYPE: Parachute release mechanism type (relay or servo)

Parachute release mechanism type (relay or servo)

|Value|Meaning|
|:---:|:---:|
|0|First Relay|
|1|Second Relay|
|2|Third Relay|
|3|Fourth Relay|
|10|Servo|

## CHUTE_SERVO_ON: Parachute Servo ON PWM value

Parachute Servo PWM value in microseconds when parachute is released

- Range: 1000 2000

- Increment: 1

- Units: PWM

## CHUTE_SERVO_OFF: Servo OFF PWM value

Parachute Servo PWM value in microseconds when parachute is not released

- Range: 1000 2000

- Increment: 1

- Units: PWM

## CHUTE_ALT_MIN: Parachute min altitude in meters above home

Parachute min altitude above home.  Parachute will not be released below this altitude.  0 to disable alt check.

- Range: 0 32000

- Increment: 1

- Units: m

## CHUTE_DELAY_MS: Parachute release delay

Delay in millseconds between motor stop and chute release

- Range: 0 5000

- Increment: 1

- Units: ms

# CIRCLE Parameters

## CIRCLE_RADIUS: Circle Radius

Defines the radius of the circle the vehicle will fly when in Circle flight mode

- Range: 0 10000

- Increment: 100

- Units: cm

## CIRCLE_RATE: Circle rate

Circle mode's turn rate in deg/sec.  Positive to turn clockwise, negative for counter clockwise

- Range: -90 90

- Increment: 1

- Units: deg/s

# COMPASS Parameters

## COMPASS_OFS_X: Compass offsets in milligauss on the X axis

*Note: This parameter is for advanced users*

Offset to be added to the compass x-axis values to compensate for metal in the frame

- Range: -400 400

- Increment: 1

- Units: mGauss

## COMPASS_OFS_Y: Compass offsets in milligauss on the Y axis

*Note: This parameter is for advanced users*

Offset to be added to the compass y-axis values to compensate for metal in the frame

- Range: -400 400

- Increment: 1

- Units: mGauss

## COMPASS_OFS_Z: Compass offsets in milligauss on the Z axis

*Note: This parameter is for advanced users*

Offset to be added to the compass z-axis values to compensate for metal in the frame

- Range: -400 400

- Increment: 1

- Units: mGauss

## COMPASS_DEC: Compass declination

An angle to compensate between the true north and magnetic north

- Range: -3.142 3.142

- Increment: 0.01

- Units: rad

## COMPASS_LEARN: Learn compass offsets automatically

*Note: This parameter is for advanced users*

Enable or disable the automatic learning of compass offsets. You can enable learning either using a compass-only method that is suitable only for fixed wing aircraft or using the offsets learnt by the active EKF state estimator. If this option is enabled then the learnt offsets are saved when you disarm the vehicle.

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Internal-Learning|
|2|EKF-Learning|

## COMPASS_USE: Use compass for yaw

*Note: This parameter is for advanced users*

Enable or disable the use of the compass (instead of the GPS) for determining heading

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## COMPASS_AUTODEC: Auto Declination

*Note: This parameter is for advanced users*

Enable or disable the automatic calculation of the declination based on gps location

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## COMPASS_MOTCT: Motor interference compensation type

*Note: This parameter is for advanced users*

Set motor interference compensation type to disabled, throttle or current.  Do not change manually.

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Use Throttle|
|2|Use Current|

## COMPASS_MOT_X: Motor interference compensation for body frame X axis

*Note: This parameter is for advanced users*

Multiplied by the current throttle and added to the compass's x-axis values to compensate for motor interference (Offset per Amp or at Full Throttle)

- Range: -1000 1000

- Increment: 1

- Units: mGauss/A

## COMPASS_MOT_Y: Motor interference compensation for body frame Y axis

*Note: This parameter is for advanced users*

Multiplied by the current throttle and added to the compass's y-axis values to compensate for motor interference (Offset per Amp or at Full Throttle)

- Range: -1000 1000

- Increment: 1

- Units: mGauss/A

## COMPASS_MOT_Z: Motor interference compensation for body frame Z axis

*Note: This parameter is for advanced users*

Multiplied by the current throttle and added to the compass's z-axis values to compensate for motor interference (Offset per Amp or at Full Throttle)

- Range: -1000 1000

- Increment: 1

- Units: mGauss/A

## COMPASS_ORIENT: Compass orientation

*Note: This parameter is for advanced users*

The orientation of the first external compass relative to the vehicle frame. This value will be ignored unless this compass is set as an external compass. When set correctly in the northern hemisphere, pointing the nose and right side down should increase the MagX and MagY values respectively. Rolling the vehicle upside down should decrease the MagZ value. For southern hemisphere, switch increase and decrease. NOTE: For internal compasses, AHRS_ORIENT is used.

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|Yaw45|
|2|Yaw90|
|3|Yaw135|
|4|Yaw180|
|5|Yaw225|
|6|Yaw270|
|7|Yaw315|
|8|Roll180|
|9|Roll180Yaw45|
|10|Roll180Yaw90|
|11|Roll180Yaw135|
|12|Pitch180|
|13|Roll180Yaw225|
|14|Roll180Yaw270|
|15|Roll180Yaw315|
|16|Roll90|
|17|Roll90Yaw45|
|18|Roll90Yaw90|
|19|Roll90Yaw135|
|20|Roll270|
|21|Roll270Yaw45|
|22|Roll270Yaw90|
|23|Roll270Yaw135|
|24|Pitch90|
|25|Pitch270|
|26|Pitch180Yaw90|
|27|Pitch180Yaw270|
|28|Roll90Pitch90|
|29|Roll180Pitch90|
|30|Roll270Pitch90|
|31|Roll90Pitch180|
|32|Roll270Pitch180|
|33|Roll90Pitch270|
|34|Roll180Pitch270|
|35|Roll270Pitch270|
|36|Roll90Pitch180Yaw90|
|37|Roll90Yaw270|
|38|Yaw293Pitch68Roll180|
|39|Pitch315|
|40|Roll90Pitch315|

## COMPASS_EXTERNAL: Compass is attached via an external cable

*Note: This parameter is for advanced users*

Configure compass so it is attached externally. This is auto-detected on PX4 and Pixhawk. Set to 1 if the compass is externally connected. When externally connected the COMPASS_ORIENT option operates independently of the AHRS_ORIENTATION board orientation option. If set to 0 or 1 then auto-detection by bus connection can override the value. If set to 2 then auto-detection will be disabled.

|Value|Meaning|
|:---:|:---:|
|0|Internal|
|1|External|
|2|ForcedExternal|

## COMPASS_OFS2_X: Compass2 offsets in milligauss on the X axis

*Note: This parameter is for advanced users*

Offset to be added to compass2's x-axis values to compensate for metal in the frame

- Range: -400 400

- Increment: 1

- Units: mGauss

## COMPASS_OFS2_Y: Compass2 offsets in milligauss on the Y axis

*Note: This parameter is for advanced users*

Offset to be added to compass2's y-axis values to compensate for metal in the frame

- Range: -400 400

- Increment: 1

- Units: mGauss

## COMPASS_OFS2_Z: Compass2 offsets in milligauss on the Z axis

*Note: This parameter is for advanced users*

Offset to be added to compass2's z-axis values to compensate for metal in the frame

- Range: -400 400

- Increment: 1

- Units: mGauss

## COMPASS_MOT2_X: Motor interference compensation to compass2 for body frame X axis

*Note: This parameter is for advanced users*

Multiplied by the current throttle and added to compass2's x-axis values to compensate for motor interference (Offset per Amp or at Full Throttle)

- Range: -1000 1000

- Increment: 1

- Units: mGauss/A

## COMPASS_MOT2_Y: Motor interference compensation to compass2 for body frame Y axis

*Note: This parameter is for advanced users*

Multiplied by the current throttle and added to compass2's y-axis values to compensate for motor interference (Offset per Amp or at Full Throttle)

- Range: -1000 1000

- Increment: 1

- Units: mGauss/A

## COMPASS_MOT2_Z: Motor interference compensation to compass2 for body frame Z axis

*Note: This parameter is for advanced users*

Multiplied by the current throttle and added to compass2's z-axis values to compensate for motor interference (Offset per Amp or at Full Throttle)

- Range: -1000 1000

- Increment: 1

- Units: mGauss/A

## COMPASS_PRIMARY: Choose primary compass

*Note: This parameter is for advanced users*

If more than one compass is available, this selects which compass is the primary. When external compasses are connected, they will be ordered first. NOTE: If no external compass is attached, this parameter is ignored.

|Value|Meaning|
|:---:|:---:|
|0|FirstCompass|
|1|SecondCompass|
|2|ThirdCompass|

## COMPASS_OFS3_X: Compass3 offsets in milligauss on the X axis

*Note: This parameter is for advanced users*

Offset to be added to compass3's x-axis values to compensate for metal in the frame

- Range: -400 400

- Increment: 1

- Units: mGauss

## COMPASS_OFS3_Y: Compass3 offsets in milligauss on the Y axis

*Note: This parameter is for advanced users*

Offset to be added to compass3's y-axis values to compensate for metal in the frame

- Range: -400 400

- Increment: 1

- Units: mGauss

## COMPASS_OFS3_Z: Compass3 offsets in milligauss on the Z axis

*Note: This parameter is for advanced users*

Offset to be added to compass3's z-axis values to compensate for metal in the frame

- Range: -400 400

- Increment: 1

- Units: mGauss

## COMPASS_MOT3_X: Motor interference compensation to compass3 for body frame X axis

*Note: This parameter is for advanced users*

Multiplied by the current throttle and added to compass3's x-axis values to compensate for motor interference (Offset per Amp or at Full Throttle)

- Range: -1000 1000

- Increment: 1

- Units: mGauss/A

## COMPASS_MOT3_Y: Motor interference compensation to compass3 for body frame Y axis

*Note: This parameter is for advanced users*

Multiplied by the current throttle and added to compass3's y-axis values to compensate for motor interference (Offset per Amp or at Full Throttle)

- Range: -1000 1000

- Increment: 1

- Units: mGauss/A

## COMPASS_MOT3_Z: Motor interference compensation to compass3 for body frame Z axis

*Note: This parameter is for advanced users*

Multiplied by the current throttle and added to compass3's z-axis values to compensate for motor interference (Offset per Amp or at Full Throttle)

- Range: -1000 1000

- Increment: 1

- Units: mGauss/A

## COMPASS_DEV_ID: Compass device id

*Note: This parameter is for advanced users*

Compass device id.  Automatically detected, do not set manually

## COMPASS_DEV_ID2: Compass2 device id

*Note: This parameter is for advanced users*

Second compass's device id.  Automatically detected, do not set manually

## COMPASS_DEV_ID3: Compass3 device id

*Note: This parameter is for advanced users*

Third compass's device id.  Automatically detected, do not set manually

## COMPASS_USE2: Compass2 used for yaw

*Note: This parameter is for advanced users*

Enable or disable the second compass for determining heading.

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## COMPASS_ORIENT2: Compass2 orientation

*Note: This parameter is for advanced users*

The orientation of a second external compass relative to the vehicle frame. This value will be ignored unless this compass is set as an external compass. When set correctly in the northern hemisphere, pointing the nose and right side down should increase the MagX and MagY values respectively. Rolling the vehicle upside down should decrease the MagZ value. For southern hemisphere, switch increase and decrease. NOTE: For internal compasses, AHRS_ORIENT is used.

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|Yaw45|
|2|Yaw90|
|3|Yaw135|
|4|Yaw180|
|5|Yaw225|
|6|Yaw270|
|7|Yaw315|
|8|Roll180|
|9|Roll180Yaw45|
|10|Roll180Yaw90|
|11|Roll180Yaw135|
|12|Pitch180|
|13|Roll180Yaw225|
|14|Roll180Yaw270|
|15|Roll180Yaw315|
|16|Roll90|
|17|Roll90Yaw45|
|18|Roll90Yaw90|
|19|Roll90Yaw135|
|20|Roll270|
|21|Roll270Yaw45|
|22|Roll270Yaw90|
|23|Roll270Yaw135|
|24|Pitch90|
|25|Pitch270|
|26|Pitch180Yaw90|
|27|Pitch180Yaw270|
|28|Roll90Pitch90|
|29|Roll180Pitch90|
|30|Roll270Pitch90|
|31|Roll90Pitch180|
|32|Roll270Pitch180|
|33|Roll90Pitch270|
|34|Roll180Pitch270|
|35|Roll270Pitch270|
|36|Roll90Pitch180Yaw90|
|37|Roll90Yaw270|
|38|Yaw293Pitch68Roll180|
|39|Pitch315|
|40|Roll90Pitch315|

## COMPASS_EXTERN2: Compass2 is attached via an external cable

*Note: This parameter is for advanced users*

Configure second compass so it is attached externally. This is auto-detected on PX4 and Pixhawk. If set to 0 or 1 then auto-detection by bus connection can override the value. If set to 2 then auto-detection will be disabled.

|Value|Meaning|
|:---:|:---:|
|0|Internal|
|1|External|
|2|ForcedExternal|

## COMPASS_USE3: Compass3 used for yaw

*Note: This parameter is for advanced users*

Enable or disable the third compass for determining heading.

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## COMPASS_ORIENT3: Compass3 orientation

*Note: This parameter is for advanced users*

The orientation of a third external compass relative to the vehicle frame. This value will be ignored unless this compass is set as an external compass. When set correctly in the northern hemisphere, pointing the nose and right side down should increase the MagX and MagY values respectively. Rolling the vehicle upside down should decrease the MagZ value. For southern hemisphere, switch increase and decrease. NOTE: For internal compasses, AHRS_ORIENT is used.

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|Yaw45|
|2|Yaw90|
|3|Yaw135|
|4|Yaw180|
|5|Yaw225|
|6|Yaw270|
|7|Yaw315|
|8|Roll180|
|9|Roll180Yaw45|
|10|Roll180Yaw90|
|11|Roll180Yaw135|
|12|Pitch180|
|13|Roll180Yaw225|
|14|Roll180Yaw270|
|15|Roll180Yaw315|
|16|Roll90|
|17|Roll90Yaw45|
|18|Roll90Yaw90|
|19|Roll90Yaw135|
|20|Roll270|
|21|Roll270Yaw45|
|22|Roll270Yaw90|
|23|Roll270Yaw135|
|24|Pitch90|
|25|Pitch270|
|26|Pitch180Yaw90|
|27|Pitch180Yaw270|
|28|Roll90Pitch90|
|29|Roll180Pitch90|
|30|Roll270Pitch90|
|31|Roll90Pitch180|
|32|Roll270Pitch180|
|33|Roll90Pitch270|
|34|Roll180Pitch270|
|35|Roll270Pitch270|
|36|Roll90Pitch180Yaw90|
|37|Roll90Yaw270|
|38|Yaw293Pitch68Roll180|
|39|Pitch315|
|40|Roll90Pitch315|

## COMPASS_EXTERN3: Compass3 is attached via an external cable

*Note: This parameter is for advanced users*

Configure third compass so it is attached externally. This is auto-detected on PX4 and Pixhawk. If set to 0 or 1 then auto-detection by bus connection can override the value. If set to 2 then auto-detection will be disabled.

|Value|Meaning|
|:---:|:---:|
|0|Internal|
|1|External|
|2|ForcedExternal|

## COMPASS_DIA_X: Compass soft-iron diagonal X component

*Note: This parameter is for advanced users*

DIA_X in the compass soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]

## COMPASS_DIA_Y: Compass soft-iron diagonal Y component

*Note: This parameter is for advanced users*

DIA_Y in the compass soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]

## COMPASS_DIA_Z: Compass soft-iron diagonal Z component

*Note: This parameter is for advanced users*

DIA_Z in the compass soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]

## COMPASS_ODI_X: Compass soft-iron off-diagonal X component

*Note: This parameter is for advanced users*

ODI_X in the compass soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]

## COMPASS_ODI_Y: Compass soft-iron off-diagonal Y component

*Note: This parameter is for advanced users*

ODI_Y in the compass soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]

## COMPASS_ODI_Z: Compass soft-iron off-diagonal Z component

*Note: This parameter is for advanced users*

ODI_Z in the compass soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]

## COMPASS_DIA2_X: Compass2 soft-iron diagonal X component

*Note: This parameter is for advanced users*

DIA_X in the compass2 soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]

## COMPASS_DIA2_Y: Compass2 soft-iron diagonal Y component

*Note: This parameter is for advanced users*

DIA_Y in the compass2 soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]

## COMPASS_DIA2_Z: Compass2 soft-iron diagonal Z component

*Note: This parameter is for advanced users*

DIA_Z in the compass2 soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]

## COMPASS_ODI2_X: Compass2 soft-iron off-diagonal X component

*Note: This parameter is for advanced users*

ODI_X in the compass2 soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]

## COMPASS_ODI2_Y: Compass2 soft-iron off-diagonal Y component

*Note: This parameter is for advanced users*

ODI_Y in the compass2 soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]

## COMPASS_ODI2_Z: Compass2 soft-iron off-diagonal Z component

*Note: This parameter is for advanced users*

ODI_Z in the compass2 soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]

## COMPASS_DIA3_X: Compass3 soft-iron diagonal X component

*Note: This parameter is for advanced users*

DIA_X in the compass3 soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]

## COMPASS_DIA3_Y: Compass3 soft-iron diagonal Y component

*Note: This parameter is for advanced users*

DIA_Y in the compass3 soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]

## COMPASS_DIA3_Z: Compass3 soft-iron diagonal Z component

*Note: This parameter is for advanced users*

DIA_Z in the compass3 soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]

## COMPASS_ODI3_X: Compass3 soft-iron off-diagonal X component

*Note: This parameter is for advanced users*

ODI_X in the compass3 soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]

## COMPASS_ODI3_Y: Compass3 soft-iron off-diagonal Y component

*Note: This parameter is for advanced users*

ODI_Y in the compass3 soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]

## COMPASS_ODI3_Z: Compass3 soft-iron off-diagonal Z component

*Note: This parameter is for advanced users*

ODI_Z in the compass3 soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]

## COMPASS_CAL_FIT: Compass calibration fitness

*Note: This parameter is for advanced users*

This controls the fitness level required for a successful compass calibration. A lower value makes for a stricter fit (less likely to pass). This is the value used for the primary magnetometer. Other magnetometers get double the value.

- Range: 4 32

|Value|Meaning|
|:---:|:---:|
|4|Very Strict|
|8|Strict|
|16|Default|
|32|Relaxed|

- Increment: 0.1

## COMPASS_OFFS_MAX: Compass maximum offset

*Note: This parameter is for advanced users*

This sets the maximum allowed compass offset in calibration and arming checks

- Range: 500 3000

- Increment: 1

## COMPASS_TYPEMASK: Compass disable driver type mask

*Note: This parameter is for advanced users*

This is a bitmask of driver types to disable. If a driver type is set in this mask then that driver will not try to find a sensor at startup

- Bitmask: 0:HMC5883,1:LSM303D,2:AK8963,3:BMM150,4:LSM9DS1,5:LIS3MDL,6:AK09916,7:IST8310,8:ICM20948,9:MMC3416,11:UAVCAN,12:QMC5883

## COMPASS_FLTR_RNG: Range in which sample is accepted

This sets the range around the average value that new samples must be within to be accepted. This can help reduce the impact of noise on sensors that are on long I2C cables. The value is a percentage from the average value. A value of zero disables this filter.

- Range: 0 100

- Increment: 1

- Units: %

## COMPASS_AUTO_ROT: Automatically check orientation

When enabled this will automatically check the orientation of compasses on successful completion of compass calibration. If set to 2 then external compasses will have their orientation automatically corrected.

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|CheckOnly|
|2|CheckAndFix|

## COMPASS_SCALE: Compass1 scale factor

Scaling factor for first compass to compensate for sensor scaling errors. If this is 0 then no scaling is done

- Range: 0 1.3

## COMPASS_SCALE2: Compass2 scale factor

Scaling factor for 2nd compass to compensate for sensor scaling errors. If this is 0 then no scaling is done

- Range: 0 1.3

## COMPASS_SCALE3: Compass3 scale factor

Scaling factor for 3rd compass to compensate for sensor scaling errors. If this is 0 then no scaling is done

- Range: 0 1.3

# COMPASSPMOT Parameters

## COMPASS_PMOT_EN: per-motor compass correction enable

*Note: This parameter is for advanced users*

This enables per-motor compass corrections

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## COMPASS_PMOT_EXP: per-motor exponential correction

*Note: This parameter is for advanced users*

This is the exponential correction for the power output of the motor for per-motor compass correction

- Range: 0 2

- Increment: 0.01

## COMPASS_PMOT1_X: Compass per-motor1 X

*Note: This parameter is for advanced users*

Compensation for X axis of motor1

## COMPASS_PMOT1_Y: Compass per-motor1 Y

*Note: This parameter is for advanced users*

Compensation for Y axis of motor1

## COMPASS_PMOT1_Z: Compass per-motor1 Z

*Note: This parameter is for advanced users*

Compensation for Z axis of motor1

## COMPASS_PMOT2_X: Compass per-motor2 X

*Note: This parameter is for advanced users*

Compensation for X axis of motor2

## COMPASS_PMOT2_Y: Compass per-motor2 Y

*Note: This parameter is for advanced users*

Compensation for Y axis of motor2

## COMPASS_PMOT2_Z: Compass per-motor2 Z

*Note: This parameter is for advanced users*

Compensation for Z axis of motor2

## COMPASS_PMOT3_X: Compass per-motor3 X

*Note: This parameter is for advanced users*

Compensation for X axis of motor3

## COMPASS_PMOT3_Y: Compass per-motor3 Y

*Note: This parameter is for advanced users*

Compensation for Y axis of motor3

## COMPASS_PMOT3_Z: Compass per-motor3 Z

*Note: This parameter is for advanced users*

Compensation for Z axis of motor3

## COMPASS_PMOT4_X: Compass per-motor4 X

*Note: This parameter is for advanced users*

Compensation for X axis of motor4

## COMPASS_PMOT4_Y: Compass per-motor4 Y

*Note: This parameter is for advanced users*

Compensation for Y axis of motor4

## COMPASS_PMOT4_Z: Compass per-motor4 Z

*Note: This parameter is for advanced users*

Compensation for Z axis of motor4

# EK2 Parameters

## EK2_ENABLE: Enable EKF2

*Note: This parameter is for advanced users*

This enables EKF2. Enabling EKF2 only makes the maths run, it does not mean it will be used for flight control. To use it for flight control set AHRS_EKF_TYPE=2. A reboot or restart will need to be performed after changing the value of EK2_ENABLE for it to take effect.

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
| 1|Enabled|

- RebootRequired: True

## EK2_GPS_TYPE: GPS mode control

*Note: This parameter is for advanced users*

This controls use of GPS measurements : 0 = use 3D velocity & 2D position, 1 = use 2D velocity and 2D position, 2 = use 2D position, 3 = Inhibit GPS use - this can be useful when flying with an optical flow sensor in an environment where GPS quality is poor and subject to large multipath errors.

|Value|Meaning|
|:---:|:---:|
|0|GPS 3D Vel and 2D Pos|
| 1|GPS 2D vel and 2D pos|
| 2|GPS 2D pos|
| 3|No GPS|

## EK2_VELNE_M_NSE: GPS horizontal velocity measurement noise (m/s)

*Note: This parameter is for advanced users*

This sets a lower limit on the speed accuracy reported by the GPS receiver that is used to set horizontal velocity observation noise. If the model of receiver used does not provide a speed accurcy estimate, then the parameter value will be used. Increasing it reduces the weighting of the GPS horizontal velocity measurements.

- Range: 0.05 5.0

- Increment: 0.05

- Units: m/s

## EK2_VELD_M_NSE: GPS vertical velocity measurement noise (m/s)

*Note: This parameter is for advanced users*

This sets a lower limit on the speed accuracy reported by the GPS receiver that is used to set vertical velocity observation noise. If the model of receiver used does not provide a speed accurcy estimate, then the parameter value will be used. Increasing it reduces the weighting of the GPS vertical velocity measurements.

- Range: 0.05 5.0

- Increment: 0.05

- Units: m/s

## EK2_VEL_I_GATE: GPS velocity innovation gate size

*Note: This parameter is for advanced users*

This sets the percentage number of standard deviations applied to the GPS velocity measurement innovation consistency check. Decreasing it makes it more likely that good measurements willbe rejected. Increasing it makes it more likely that bad measurements will be accepted.

- Range: 100 1000

- Increment: 25

## EK2_POSNE_M_NSE: GPS horizontal position measurement noise (m)

*Note: This parameter is for advanced users*

This sets the GPS horizontal position observation noise. Increasing it reduces the weighting of GPS horizontal position measurements.

- Range: 0.1 10.0

- Increment: 0.1

- Units: m

## EK2_POS_I_GATE: GPS position measurement gate size

*Note: This parameter is for advanced users*

This sets the percentage number of standard deviations applied to the GPS position measurement innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.

- Range: 100 1000

- Increment: 25

## EK2_GLITCH_RAD: GPS glitch radius gate size (m)

*Note: This parameter is for advanced users*

This controls the maximum radial uncertainty in position between the value predicted by the filter and the value measured by the GPS before the filter position and velocity states are reset to the GPS. Making this value larger allows the filter to ignore larger GPS glitches but also means that non-GPS errors such as IMU and compass can create a larger error in position before the filter is forced back to the GPS position.

- Range: 10 100

- Increment: 5

- Units: m

## EK2_GPS_DELAY: GPS measurement delay (msec)

*Note: This parameter is for advanced users*

This is the number of msec that the GPS measurements lag behind the inertial measurements.

- Range: 0 250

- Increment: 10

- Units: ms

- RebootRequired: True

## EK2_ALT_SOURCE: Primary altitude sensor source

*Note: This parameter is for advanced users*

This parameter controls the primary height sensor used by the EKF. If the selected option cannot be used, it will default to Baro as the primary height source. Setting 0 will use the baro altitude at all times. Setting 1 uses the range finder and is only available in combination with optical flow navigation (EK2_GPS_TYPE = 3). Setting 2 uses GPS. Setting 3 uses the range beacon data. NOTE - the EK2_RNG_USE_HGT parameter can be used to switch to range-finder when close to the ground.

|Value|Meaning|
|:---:|:---:|
|0|Use Baro|
| 1|Use Range Finder|
| 2|Use GPS|
| 3|Use Range Beacon|

- RebootRequired: True

## EK2_ALT_M_NSE: Altitude measurement noise (m)

*Note: This parameter is for advanced users*

This is the RMS value of noise in the altitude measurement. Increasing it reduces the weighting of the baro measurement and will make the filter respond more slowly to baro measurement errors, but will make it more sensitive to GPS and accelerometer errors.

- Range: 0.1 10.0

- Increment: 0.1

- Units: m

## EK2_HGT_I_GATE: Height measurement gate size

*Note: This parameter is for advanced users*

This sets the percentage number of standard deviations applied to the height measurement innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.

- Range: 100 1000

- Increment: 25

## EK2_HGT_DELAY: Height measurement delay (msec)

*Note: This parameter is for advanced users*

This is the number of msec that the Height measurements lag behind the inertial measurements.

- Range: 0 250

- Increment: 10

- Units: ms

- RebootRequired: True

## EK2_MAG_M_NSE: Magnetometer measurement noise (Gauss)

*Note: This parameter is for advanced users*

This is the RMS value of noise in magnetometer measurements. Increasing it reduces the weighting on these measurements.

- Range: 0.01 0.5

- Increment: 0.01

- Units: Gauss

## EK2_MAG_CAL: Magnetometer default fusion mode

*Note: This parameter is for advanced users*

This determines when the filter will use the 3-axis magnetometer fusion model that estimates both earth and body fixed magnetic field states and when it will use a simpler magnetic heading fusion model that does not use magnetic field states. The 3-axis magnetometer fusion is only suitable for use when the external magnetic field environment is stable. EK2_MAG_CAL = 0 uses heading fusion on ground, 3-axis fusion in-flight, and is the default setting for Plane users. EK2_MAG_CAL = 1 uses 3-axis fusion only when manoeuvring. EK2_MAG_CAL = 2 uses heading fusion at all times, is recommended if the external magnetic field is varying and is the default for rovers. EK2_MAG_CAL = 3 uses heading fusion on the ground and 3-axis fusion after the first in-air field and yaw reset has completed, and is the default for copters. EK2_MAG_CAL = 4 uses 3-axis fusion at all times. NOTE : Use of simple heading magnetometer fusion makes vehicle compass calibration and alignment errors harder for the EKF to detect which reduces the sensitivity of the Copter EKF failsafe algorithm. NOTE: The fusion mode can be forced to 2 for specific EKF cores using the EK2_MAG_MASK parameter.

|Value|Meaning|
|:---:|:---:|
|0|When flying|
|1|When manoeuvring|
|2|Never|
|3|After first climb yaw reset|
|4|Always|

## EK2_MAG_I_GATE: Magnetometer measurement gate size

*Note: This parameter is for advanced users*

This sets the percentage number of standard deviations applied to the magnetometer measurement innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.

- Range: 100 1000

- Increment: 25

## EK2_EAS_M_NSE: Equivalent airspeed measurement noise (m/s)

*Note: This parameter is for advanced users*

This is the RMS value of noise in equivalent airspeed measurements used by planes. Increasing it reduces the weighting of airspeed measurements and will make wind speed estimates less noisy and slower to converge. Increasing also increases navigation errors when dead-reckoning without GPS measurements.

- Range: 0.5 5.0

- Increment: 0.1

- Units: m/s

## EK2_EAS_I_GATE: Airspeed measurement gate size

*Note: This parameter is for advanced users*

This sets the percentage number of standard deviations applied to the airspeed measurement innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.

- Range: 100 1000

- Increment: 25

## EK2_RNG_M_NSE: Range finder measurement noise (m)

*Note: This parameter is for advanced users*

This is the RMS value of noise in the range finder measurement. Increasing it reduces the weighting on this measurement.

- Range: 0.1 10.0

- Increment: 0.1

- Units: m

## EK2_RNG_I_GATE: Range finder measurement gate size

*Note: This parameter is for advanced users*

This sets the percentage number of standard deviations applied to the range finder innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.

- Range: 100 1000

- Increment: 25

## EK2_MAX_FLOW: Maximum valid optical flow rate

*Note: This parameter is for advanced users*

This sets the magnitude maximum optical flow rate in rad/sec that will be accepted by the filter

- Range: 1.0 4.0

- Increment: 0.1

- Units: rad/s

## EK2_FLOW_M_NSE: Optical flow measurement noise (rad/s)

*Note: This parameter is for advanced users*

This is the RMS value of noise and errors in optical flow measurements. Increasing it reduces the weighting on these measurements.

- Range: 0.05 1.0

- Increment: 0.05

- Units: rad/s

## EK2_FLOW_I_GATE: Optical Flow measurement gate size

*Note: This parameter is for advanced users*

This sets the percentage number of standard deviations applied to the optical flow innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.

- Range: 100 1000

- Increment: 25

## EK2_FLOW_DELAY: Optical Flow measurement delay (msec)

*Note: This parameter is for advanced users*

This is the number of msec that the optical flow measurements lag behind the inertial measurements. It is the time from the end of the optical flow averaging period and does not include the time delay due to the 100msec of averaging within the flow sensor.

- Range: 0 127

- Increment: 10

- Units: ms

- RebootRequired: True

## EK2_GYRO_P_NSE: Rate gyro noise (rad/s)

*Note: This parameter is for advanced users*

This control disturbance noise controls the growth of estimated error due to gyro measurement errors excluding bias. Increasing it makes the flter trust the gyro measurements less and other measurements more.

- Range: 0.0001 0.1

- Increment: 0.0001

- Units: rad/s

## EK2_ACC_P_NSE: Accelerometer noise (m/s^2)

*Note: This parameter is for advanced users*

This control disturbance noise controls the growth of estimated error due to accelerometer measurement errors excluding bias. Increasing it makes the flter trust the accelerometer measurements less and other measurements more.

- Range: 0.01 1.0

- Increment: 0.01

- Units: m/s/s

## EK2_GBIAS_P_NSE: Rate gyro bias stability (rad/s/s)

*Note: This parameter is for advanced users*

This state  process noise controls growth of the gyro delta angle bias state error estimate. Increasing it makes rate gyro bias estimation faster and noisier.

- Range: 0.00001 0.001

- Units: rad/s/s

## EK2_GSCL_P_NSE: Rate gyro scale factor stability (1/s)

*Note: This parameter is for advanced users*

This noise controls the rate of gyro scale factor learning. Increasing it makes rate gyro scale factor estimation faster and noisier.

- Range: 0.000001 0.001

- Units: Hz

## EK2_ABIAS_P_NSE: Accelerometer bias stability (m/s^3)

*Note: This parameter is for advanced users*

This noise controls the growth of the vertical accelerometer delta velocity bias state error estimate. Increasing it makes accelerometer bias estimation faster and noisier.

- Range: 0.00001 0.001

- Units: m/s/s/s

## EK2_WIND_P_NSE: Wind velocity process noise (m/s^2)

*Note: This parameter is for advanced users*

This state process noise controls the growth of wind state error estimates. Increasing it makes wind estimation faster and noisier.

- Range: 0.01 1.0

- Increment: 0.1

- Units: m/s/s

## EK2_WIND_PSCALE: Height rate to wind process noise scaler

*Note: This parameter is for advanced users*

This controls how much the process noise on the wind states is increased when gaining or losing altitude to take into account changes in wind speed and direction with altitude. Increasing this parameter increases how rapidly the wind states adapt when changing altitude, but does make wind velocity estimation noiser.

- Range: 0.0 1.0

- Increment: 0.1

## EK2_GPS_CHECK: GPS preflight check

*Note: This parameter is for advanced users*

This is a 1 byte bitmap controlling which GPS preflight checks are performed. Set to 0 to bypass all checks. Set to 255 perform all checks. Set to 3 to check just the number of satellites and HDoP. Set to 31 for the most rigorous checks that will still allow checks to pass when the copter is moving, eg launch from a boat.

- Bitmask: 0:NSats,1:HDoP,2:speed error,3:position error,4:yaw error,5:pos drift,6:vert speed,7:horiz speed

## EK2_IMU_MASK: Bitmask of active IMUs

*Note: This parameter is for advanced users*

1 byte bitmap of IMUs to use in EKF2. A separate instance of EKF2 will be started for each IMU selected. Set to 1 to use the first IMU only (default), set to 2 to use the second IMU only, set to 3 to use the first and second IMU. Additional IMU's can be used up to a maximum of 6 if memory and processing resources permit. There may be insufficient memory and processing resources to run multiple instances. If this occurs EKF2 will fail to start.

- Bitmask: 0:FirstIMU,1:SecondIMU,2:ThirdIMU,3:FourthIMU,4:FifthIMU,5:SixthIMU

- RebootRequired: True

## EK2_CHECK_SCALE: GPS accuracy check scaler (%)

*Note: This parameter is for advanced users*

This scales the thresholds that are used to check GPS accuracy before it is used by the EKF. A value of 100 is the default. Values greater than 100 increase and values less than 100 reduce the maximum GPS error the EKF will accept. A value of 200 will double the allowable GPS error.

- Range: 50 200

- Units: %

## EK2_NOAID_M_NSE: Non-GPS operation position uncertainty (m)

*Note: This parameter is for advanced users*

This sets the amount of position variation that the EKF allows for when operating without external measurements (eg GPS or optical flow). Increasing this parameter makes the EKF attitude estimate less sensitive to vehicle manoeuvres but more sensitive to IMU errors.

- Range: 0.5 50.0

- Units: m

## EK2_LOG_MASK: EKF sensor logging IMU mask

*Note: This parameter is for advanced users*

This sets the IMU mask of sensors to do full logging for

- Bitmask: 0:FirstIMU,1:SecondIMU,2:ThirdIMU,3:FourthIMU,4:FifthIMU,5:SixthIMU

- RebootRequired: True

## EK2_YAW_M_NSE: Yaw measurement noise (rad)

*Note: This parameter is for advanced users*

This is the RMS value of noise in yaw measurements from the magnetometer. Increasing it reduces the weighting on these measurements.

- Range: 0.05 1.0

- Increment: 0.05

- Units: rad

## EK2_YAW_I_GATE: Yaw measurement gate size

*Note: This parameter is for advanced users*

This sets the percentage number of standard deviations applied to the magnetometer yaw measurement innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.

- Range: 100 1000

- Increment: 25

## EK2_TAU_OUTPUT: Output complementary filter time constant (centi-sec)

*Note: This parameter is for advanced users*

Sets the time constant of the output complementary filter/predictor in centi-seconds.

- Range: 10 50

- Increment: 5

- Units: cs

## EK2_MAGE_P_NSE: Earth magnetic field process noise (gauss/s)

*Note: This parameter is for advanced users*

This state process noise controls the growth of earth magnetic field state error estimates. Increasing it makes earth magnetic field estimation faster and noisier.

- Range: 0.00001 0.01

- Units: Gauss/s

## EK2_MAGB_P_NSE: Body magnetic field process noise (gauss/s)

*Note: This parameter is for advanced users*

This state process noise controls the growth of body magnetic field state error estimates. Increasing it makes magnetometer bias error estimation faster and noisier.

- Range: 0.00001 0.01

- Units: Gauss/s

## EK2_RNG_USE_HGT: Range finder switch height percentage

*Note: This parameter is for advanced users*

The range finder will be used as the primary height source when below a specified percentage of the sensor maximum as set by the RNGFND_MAX_CM parameter. Set to -1 to prevent range finder use.

- Range: -1 70

- Increment: 1

- Units: %

## EK2_TERR_GRAD: Maximum terrain gradient

*Note: This parameter is for advanced users*

Specifies the maximum gradient of the terrain below the vehicle when it is using range finder as a height reference

- Range: 0 0.2

- Increment: 0.01

## EK2_BCN_M_NSE: Range beacon measurement noise (m)

*Note: This parameter is for advanced users*

This is the RMS value of noise in the range beacon measurement. Increasing it reduces the weighting on this measurement.

- Range: 0.1 10.0

- Increment: 0.1

- Units: m

## EK2_BCN_I_GTE: Range beacon measurement gate size

*Note: This parameter is for advanced users*

This sets the percentage number of standard deviations applied to the range beacon measurement innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.

- Range: 100 1000

- Increment: 25

## EK2_BCN_DELAY: Range beacon measurement delay (msec)

*Note: This parameter is for advanced users*

This is the number of msec that the range beacon measurements lag behind the inertial measurements. It is the time from the end of the optical flow averaging period and does not include the time delay due to the 100msec of averaging within the flow sensor.

- Range: 0 127

- Increment: 10

- Units: ms

- RebootRequired: True

## EK2_RNG_USE_SPD: Range finder max ground speed

*Note: This parameter is for advanced users*

The range finder will not be used as the primary height source when the horizontal ground speed is greater than this value.

- Range: 2.0 6.0

- Increment: 0.5

- Units: m/s

## EK2_MAG_MASK: Bitmask of active EKF cores that will always use heading fusion

*Note: This parameter is for advanced users*

1 byte bitmap of EKF cores that will disable magnetic field states and use simple magnetic heading fusion at all times. This parameter enables specified cores to be used as a backup for flight into an environment with high levels of external magnetic interference which may degrade the EKF attitude estimate when using 3-axis magnetometer fusion. NOTE : Use of a different magnetometer fusion algorithm on different cores makes unwanted EKF core switches due to magnetometer errors more likely.

- Bitmask: 0:FirstEKF,1:SecondEKF,2:ThirdEKF,3:FourthEKF,4:FifthEKF,5:SixthEKF

- RebootRequired: True

## EK2_OGN_HGT_MASK: Bitmask control of EKF reference height correction

*Note: This parameter is for advanced users*

When a height sensor other than GPS is used as the primary height source by the EKF, the position of the zero height datum is defined by that sensor and its frame of reference. If a GPS height measurement is also available, then the height of the WGS-84 height datum used by the EKF can be corrected so that the height returned by the getLLH() function is compensated for primary height sensor drift and change in datum over time. The first two bit positions control when the height datum will be corrected. Correction is performed using a Bayes filter and only operates when GPS quality permits. The third bit position controls where the corrections to the GPS reference datum are applied. Corrections can be applied to the local vertical position or to the reported EKF origin height (default).

- Bitmask: 0:Correct when using Baro height,1:Correct when using range finder height,2:Apply corrections to local position

- RebootRequired: True

## EK2_MAG_EF_LIM: EarthField error limit

*Note: This parameter is for advanced users*

This limits the difference between the learned earth magnetic field and the earth field from the world magnetic model tables. A value of zero means to disable the use of the WMM tables.

- Range: 0 500

- Units: mGauss

# EK3 Parameters

## EK3_ENABLE: Enable EKF3

*Note: This parameter is for advanced users*

This enables EKF3. Enabling EKF3 only makes the maths run, it does not mean it will be used for flight control. To use it for flight control set AHRS_EKF_TYPE=3. A reboot or restart will need to be performed after changing the value of EK3_ENABLE for it to take effect.

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
| 1|Enabled|

- RebootRequired: True

## EK3_GPS_TYPE: GPS mode control

*Note: This parameter is for advanced users*

This controls use of GPS measurements : 0 = use 3D velocity & 2D position, 1 = use 2D velocity and 2D position, 2 = use 2D position, 3 = Inhibit GPS use - this can be useful when flying with an optical flow sensor in an environment where GPS quality is poor and subject to large multipath errors.

|Value|Meaning|
|:---:|:---:|
|0|GPS 3D Vel and 2D Pos|
| 1|GPS 2D vel and 2D pos|
| 2|GPS 2D pos|
| 3|No GPS|

## EK3_VELNE_M_NSE: GPS horizontal velocity measurement noise (m/s)

*Note: This parameter is for advanced users*

This sets a lower limit on the speed accuracy reported by the GPS receiver that is used to set horizontal velocity observation noise. If the model of receiver used does not provide a speed accurcy estimate, then the parameter value will be used. Increasing it reduces the weighting of the GPS horizontal velocity measurements.

- Range: 0.05 5.0

- Increment: 0.05

- Units: m/s

## EK3_VELD_M_NSE: GPS vertical velocity measurement noise (m/s)

*Note: This parameter is for advanced users*

This sets a lower limit on the speed accuracy reported by the GPS receiver that is used to set vertical velocity observation noise. If the model of receiver used does not provide a speed accurcy estimate, then the parameter value will be used. Increasing it reduces the weighting of the GPS vertical velocity measurements.

- Range: 0.05 5.0

- Increment: 0.05

- Units: m/s

## EK3_VEL_I_GATE: GPS velocity innovation gate size

*Note: This parameter is for advanced users*

This sets the percentage number of standard deviations applied to the GPS velocity measurement innovation consistency check. Decreasing it makes it more likely that good measurements willbe rejected. Increasing it makes it more likely that bad measurements will be accepted.

- Range: 100 1000

- Increment: 25

## EK3_POSNE_M_NSE: GPS horizontal position measurement noise (m)

*Note: This parameter is for advanced users*

This sets the GPS horizontal position observation noise. Increasing it reduces the weighting of GPS horizontal position measurements.

- Range: 0.1 10.0

- Increment: 0.1

- Units: m

## EK3_POS_I_GATE: GPS position measurement gate size

*Note: This parameter is for advanced users*

This sets the percentage number of standard deviations applied to the GPS position measurement innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.

- Range: 100 1000

- Increment: 25

## EK3_GLITCH_RAD: GPS glitch radius gate size (m)

*Note: This parameter is for advanced users*

This controls the maximum radial uncertainty in position between the value predicted by the filter and the value measured by the GPS before the filter position and velocity states are reset to the GPS. Making this value larger allows the filter to ignore larger GPS glitches but also means that non-GPS errors such as IMU and compass can create a larger error in position before the filter is forced back to the GPS position.

- Range: 10 100

- Increment: 5

- Units: m

## EK3_ALT_SOURCE: Primary altitude sensor source

*Note: This parameter is for advanced users*

This parameter controls the primary height sensor used by the EKF. If the selected option cannot be used, it will default to Baro as the primary height source. Setting 0 will use the baro altitude at all times. Setting 1 uses the range finder and is only available in combination with optical flow navigation (EK3_GPS_TYPE = 3). Setting 2 uses GPS. Setting 3 uses the range beacon data. NOTE - the EK3_RNG_USE_HGT parameter can be used to switch to range-finder when close to the ground.

|Value|Meaning|
|:---:|:---:|
|0|Use Baro|
| 1|Use Range Finder|
| 2|Use GPS|
| 3|Use Range Beacon|

- RebootRequired: True

## EK3_ALT_M_NSE: Altitude measurement noise (m)

*Note: This parameter is for advanced users*

This is the RMS value of noise in the altitude measurement. Increasing it reduces the weighting of the baro measurement and will make the filter respond more slowly to baro measurement errors, but will make it more sensitive to GPS and accelerometer errors.

- Range: 0.1 10.0

- Increment: 0.1

- Units: m

## EK3_HGT_I_GATE: Height measurement gate size

*Note: This parameter is for advanced users*

This sets the percentage number of standard deviations applied to the height measurement innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.

- Range: 100 1000

- Increment: 25

## EK3_HGT_DELAY: Height measurement delay (msec)

*Note: This parameter is for advanced users*

This is the number of msec that the Height measurements lag behind the inertial measurements.

- Range: 0 250

- Increment: 10

- Units: ms

- RebootRequired: True

## EK3_MAG_M_NSE: Magnetometer measurement noise (Gauss)

*Note: This parameter is for advanced users*

This is the RMS value of noise in magnetometer measurements. Increasing it reduces the weighting on these measurements.

- Range: 0.01 0.5

- Increment: 0.01

- Units: Gauss

## EK3_MAG_CAL: Magnetometer default fusion mode

*Note: This parameter is for advanced users*

This determines when the filter will use the 3-axis magnetometer fusion model that estimates both earth and body fixed magnetic field states and when it will use a simpler magnetic heading fusion model that does not use magnetic field states. The 3-axis magnetometer fusion is only suitable for use when the external magnetic field environment is stable. EK3_MAG_CAL = 0 uses heading fusion on ground, 3-axis fusion in-flight, and is the default setting for Plane users. EK3_MAG_CAL = 1 uses 3-axis fusion only when manoeuvring. EK3_MAG_CAL = 2 uses heading fusion at all times, is recommended if the external magnetic field is varying and is the default for rovers. EK3_MAG_CAL = 3 uses heading fusion on the ground and 3-axis fusion after the first in-air field and yaw reset has completed, and is the default for copters. EK3_MAG_CAL = 4 uses 3-axis fusion at all times. NOTE : Use of simple heading magnetometer fusion makes vehicle compass calibration and alignment errors harder for the EKF to detect which reduces the sensitivity of the Copter EKF failsafe algorithm. NOTE: The fusion mode can be forced to 2 for specific EKF cores using the EK3_MAG_MASK parameter.

|Value|Meaning|
|:---:|:---:|
|0|When flying|
|1|When manoeuvring|
|2|Never|
|3|After first climb yaw reset|
|4|Always|

- RebootRequired: True

## EK3_MAG_I_GATE: Magnetometer measurement gate size

*Note: This parameter is for advanced users*

This sets the percentage number of standard deviations applied to the magnetometer measurement innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.

- Range: 100 1000

- Increment: 25

## EK3_EAS_M_NSE: Equivalent airspeed measurement noise (m/s)

*Note: This parameter is for advanced users*

This is the RMS value of noise in equivalent airspeed measurements used by planes. Increasing it reduces the weighting of airspeed measurements and will make wind speed estimates less noisy and slower to converge. Increasing also increases navigation errors when dead-reckoning without GPS measurements.

- Range: 0.5 5.0

- Increment: 0.1

- Units: m/s

## EK3_EAS_I_GATE: Airspeed measurement gate size

*Note: This parameter is for advanced users*

This sets the percentage number of standard deviations applied to the airspeed measurement innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.

- Range: 100 1000

- Increment: 25

## EK3_RNG_M_NSE: Range finder measurement noise (m)

*Note: This parameter is for advanced users*

This is the RMS value of noise in the range finder measurement. Increasing it reduces the weighting on this measurement.

- Range: 0.1 10.0

- Increment: 0.1

- Units: m

## EK3_RNG_I_GATE: Range finder measurement gate size

*Note: This parameter is for advanced users*

This sets the percentage number of standard deviations applied to the range finder innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.

- Range: 100 1000

- Increment: 25

## EK3_MAX_FLOW: Maximum valid optical flow rate

*Note: This parameter is for advanced users*

This sets the magnitude maximum optical flow rate in rad/sec that will be accepted by the filter

- Range: 1.0 4.0

- Increment: 0.1

- Units: rad/s

## EK3_FLOW_M_NSE: Optical flow measurement noise (rad/s)

*Note: This parameter is for advanced users*

This is the RMS value of noise and errors in optical flow measurements. Increasing it reduces the weighting on these measurements.

- Range: 0.05 1.0

- Increment: 0.05

- Units: rad/s

## EK3_FLOW_I_GATE: Optical Flow measurement gate size

*Note: This parameter is for advanced users*

This sets the percentage number of standard deviations applied to the optical flow innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.

- Range: 100 1000

- Increment: 25

## EK3_FLOW_DELAY: Optical Flow measurement delay (msec)

*Note: This parameter is for advanced users*

This is the number of msec that the optical flow measurements lag behind the inertial measurements. It is the time from the end of the optical flow averaging period and does not include the time delay due to the 100msec of averaging within the flow sensor.

- Range: 0 250

- Increment: 10

- Units: ms

- RebootRequired: True

## EK3_GYRO_P_NSE: Rate gyro noise (rad/s)

*Note: This parameter is for advanced users*

This control disturbance noise controls the growth of estimated error due to gyro measurement errors excluding bias. Increasing it makes the flter trust the gyro measurements less and other measurements more.

- Range: 0.0001 0.1

- Increment: 0.0001

- Units: rad/s

## EK3_ACC_P_NSE: Accelerometer noise (m/s^2)

*Note: This parameter is for advanced users*

This control disturbance noise controls the growth of estimated error due to accelerometer measurement errors excluding bias. Increasing it makes the flter trust the accelerometer measurements less and other measurements more.

- Range: 0.01 1.0

- Increment: 0.01

- Units: m/s/s

## EK3_GBIAS_P_NSE: Rate gyro bias stability (rad/s/s)

*Note: This parameter is for advanced users*

This state  process noise controls growth of the gyro delta angle bias state error estimate. Increasing it makes rate gyro bias estimation faster and noisier.

- Range: 0.00001 0.001

- Units: rad/s/s

## EK3_ABIAS_P_NSE: Accelerometer bias stability (m/s^3)

*Note: This parameter is for advanced users*

This noise controls the growth of the vertical accelerometer delta velocity bias state error estimate. Increasing it makes accelerometer bias estimation faster and noisier.

- Range: 0.00001 0.001

- Units: m/s/s/s

## EK3_WIND_P_NSE: Wind velocity process noise (m/s^2)

*Note: This parameter is for advanced users*

This state process noise controls the growth of wind state error estimates. Increasing it makes wind estimation faster and noisier.

- Range: 0.01 1.0

- Increment: 0.1

- Units: m/s/s

## EK3_WIND_PSCALE: Height rate to wind process noise scaler

*Note: This parameter is for advanced users*

This controls how much the process noise on the wind states is increased when gaining or losing altitude to take into account changes in wind speed and direction with altitude. Increasing this parameter increases how rapidly the wind states adapt when changing altitude, but does make wind velocity estimation noiser.

- Range: 0.0 1.0

- Increment: 0.1

## EK3_GPS_CHECK: GPS preflight check

*Note: This parameter is for advanced users*

This is a 1 byte bitmap controlling which GPS preflight checks are performed. Set to 0 to bypass all checks. Set to 255 perform all checks. Set to 3 to check just the number of satellites and HDoP. Set to 31 for the most rigorous checks that will still allow checks to pass when the copter is moving, eg launch from a boat.

- Bitmask: 0:NSats,1:HDoP,2:speed error,3:position error,4:yaw error,5:pos drift,6:vert speed,7:horiz speed

## EK3_IMU_MASK: Bitmask of active IMUs

*Note: This parameter is for advanced users*

1 byte bitmap of IMUs to use in EKF3. A separate instance of EKF3 will be started for each IMU selected. Set to 1 to use the first IMU only (default), set to 2 to use the second IMU only, set to 3 to use the first and second IMU. Additional IMU's can be used up to a maximum of 6 if memory and processing resources permit. There may be insufficient memory and processing resources to run multiple instances. If this occurs EKF3 will fail to start.

- Bitmask: 0:FirstIMU,1:SecondIMU,2:ThirdIMU,3:FourthIMU,4:FifthIMU,5:SixthIMU

- RebootRequired: True

## EK3_CHECK_SCALE: GPS accuracy check scaler (%)

*Note: This parameter is for advanced users*

This scales the thresholds that are used to check GPS accuracy before it is used by the EKF. A value of 100 is the default. Values greater than 100 increase and values less than 100 reduce the maximum GPS error the EKF will accept. A value of 200 will double the allowable GPS error.

- Range: 50 200

- Units: %

## EK3_NOAID_M_NSE: Non-GPS operation position uncertainty (m)

*Note: This parameter is for advanced users*

This sets the amount of position variation that the EKF allows for when operating without external measurements (eg GPS or optical flow). Increasing this parameter makes the EKF attitude estimate less sensitive to vehicle manoeuvres but more sensitive to IMU errors.

- Range: 0.5 50.0

- Units: m

## EK3_LOG_MASK: EKF sensor logging IMU mask

*Note: This parameter is for advanced users*

This sets the IMU mask of sensors to do full logging for

- Bitmask: 0:FirstIMU,1:SecondIMU,2:ThirdIMU,3:FourthIMU,4:FifthIMU,5:SixthIMU

- RebootRequired: True

## EK3_YAW_M_NSE: Yaw measurement noise (rad)

*Note: This parameter is for advanced users*

This is the RMS value of noise in yaw measurements from the magnetometer. Increasing it reduces the weighting on these measurements.

- Range: 0.05 1.0

- Increment: 0.05

- Units: rad

## EK3_YAW_I_GATE: Yaw measurement gate size

*Note: This parameter is for advanced users*

This sets the percentage number of standard deviations applied to the magnetometer yaw measurement innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.

- Range: 100 1000

- Increment: 25

## EK3_TAU_OUTPUT: Output complementary filter time constant (centi-sec)

*Note: This parameter is for advanced users*

Sets the time constant of the output complementary filter/predictor in centi-seconds.

- Range: 10 50

- Increment: 5

- Units: cs

## EK3_MAGE_P_NSE: Earth magnetic field process noise (gauss/s)

*Note: This parameter is for advanced users*

This state process noise controls the growth of earth magnetic field state error estimates. Increasing it makes earth magnetic field estimation faster and noisier.

- Range: 0.00001 0.01

- Units: Gauss/s

## EK3_MAGB_P_NSE: Body magnetic field process noise (gauss/s)

*Note: This parameter is for advanced users*

This state process noise controls the growth of body magnetic field state error estimates. Increasing it makes magnetometer bias error estimation faster and noisier.

- Range: 0.00001 0.01

- Units: Gauss/s

## EK3_RNG_USE_HGT: Range finder switch height percentage

*Note: This parameter is for advanced users*

The range finder will be used as the primary height source when below a specified percentage of the sensor maximum as set by the RNGFND_MAX_CM parameter. Set to -1 to prevent range finder use.

- Range: -1 70

- Increment: 1

- Units: %

## EK3_TERR_GRAD: Maximum terrain gradient

*Note: This parameter is for advanced users*

Specifies the maximum gradient of the terrain below the vehicle when it is using range finder as a height reference

- Range: 0 0.2

- Increment: 0.01

## EK3_BCN_M_NSE: Range beacon measurement noise (m)

*Note: This parameter is for advanced users*

This is the RMS value of noise in the range beacon measurement. Increasing it reduces the weighting on this measurement.

- Range: 0.1 10.0

- Increment: 0.1

- Units: m

## EK3_BCN_I_GTE: Range beacon measurement gate size

*Note: This parameter is for advanced users*

This sets the percentage number of standard deviations applied to the range beacon measurement innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.

- Range: 100 1000

- Increment: 25

## EK3_BCN_DELAY: Range beacon measurement delay (msec)

*Note: This parameter is for advanced users*

This is the number of msec that the range beacon measurements lag behind the inertial measurements.

- Range: 0 250

- Increment: 10

- Units: ms

- RebootRequired: True

## EK3_RNG_USE_SPD: Range finder max ground speed

*Note: This parameter is for advanced users*

The range finder will not be used as the primary height source when the horizontal ground speed is greater than this value.

- Range: 2.0 6.0

- Increment: 0.5

- Units: m/s

## EK3_ACC_BIAS_LIM: Accelerometer bias limit

*Note: This parameter is for advanced users*

The accelerometer bias state will be limited to +- this value

- Range: 0.5 2.5

- Increment: 0.1

- Units: m/s/s

## EK3_MAG_MASK: Bitmask of active EKF cores that will always use heading fusion

*Note: This parameter is for advanced users*

1 byte bitmap of EKF cores that will disable magnetic field states and use simple magnetic heading fusion at all times. This parameter enables specified cores to be used as a backup for flight into an environment with high levels of external magnetic interference which may degrade the EKF attitude estimate when using 3-axis magnetometer fusion. NOTE : Use of a different magnetometer fusion algorithm on different cores makes unwanted EKF core switches due to magnetometer errors more likely.

- Bitmask: 0:FirstEKF,1:SecondEKF,2:ThirdEKF,3:FourthEKF,4:FifthEKF,5:SixthEKF

- RebootRequired: True

## EK3_OGN_HGT_MASK: Bitmask control of EKF reference height correction

*Note: This parameter is for advanced users*

When a height sensor other than GPS is used as the primary height source by the EKF, the position of the zero height datum is defined by that sensor and its frame of reference. If a GPS height measurement is also available, then the height of the WGS-84 height datum used by the EKF can be corrected so that the height returned by the getLLH() function is compensated for primary height sensor drift and change in datum over time. The first two bit positions control when the height datum will be corrected. Correction is performed using a Bayes filter and only operates when GPS quality permits. The third bit position controls where the corrections to the GPS reference datum are applied. Corrections can be applied to the local vertical position or to the reported EKF origin height (default).

- Bitmask: 0:Correct when using Baro height,1:Correct when using range finder height,2:Apply corrections to local position

- RebootRequired: True

## EK3_VIS_VERR_MIN: Visual odometry minimum velocity error

*Note: This parameter is for advanced users*

This is the 1-STD odometry velocity observation error that will be assumed when maximum quality is reported by the sensor. When quality is between max and min, the error will be calculated using linear interpolation between VIS_VERR_MIN and VIS_VERR_MAX.

- Range: 0.05 0.5

- Increment: 0.05

- Units: m/s

## EK3_VIS_VERR_MAX: Visual odometry maximum velocity error

*Note: This parameter is for advanced users*

This is the 1-STD odometry velocity observation error that will be assumed when minimum quality is reported by the sensor. When quality is between max and min, the error will be calculated using linear interpolation between VIS_VERR_MIN and VIS_VERR_MAX.

- Range: 0.5 5.0

- Increment: 0.1

- Units: m/s

## EK3_WENC_VERR: Wheel odometry velocity error

*Note: This parameter is for advanced users*

This is the 1-STD odometry velocity observation error that will be assumed when wheel encoder data is being fused.

- Range: 0.01 1.0

- Increment: 0.1

- Units: m/s

# FENCE Parameters

## FENCE_ENABLE: Fence enable/disable

Allows you to enable (1) or disable (0) the fence functionality

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## FENCE_TYPE: Fence Type

Enabled fence types held as bitmask

- Bitmask: 0:Altitude,1:Circle,2:Polygon

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|Altitude|
|2|Circle|
|3|Altitude and Circle|
|4|Polygon|
|5|Altitude and Polygon|
|6|Circle and Polygon|
|7|All|

## FENCE_ACTION: Fence Action

What action should be taken when fence is breached

|Value|Meaning|
|:---:|:---:|
|0|Report Only|
|1|RTL or Land|
| 2|Always land|

## FENCE_ALT_MAX: Fence Maximum Altitude

Maximum altitude allowed before geofence triggers

- Range: 10 1000

- Increment: 1

- Units: m

## FENCE_RADIUS: Circular Fence Radius

Circle fence radius which when breached will cause an RTL

- Range: 30 10000

- Units: m

## FENCE_MARGIN: Fence Margin

Distance that autopilot's should maintain from the fence to avoid a breach

- Range: 1 10

- Units: m

## FENCE_TOTAL: Fence polygon point total

Number of polygon points saved in eeprom (do not update manually)

- Range: 1 20

## FENCE_ALT_MIN: Fence Minimum Altitude

Minimum altitude allowed before geofence triggers

- Range: -100 100

- Increment: 1

- Units: m

# FHLD Parameters

## FHLD_XY_P: FlowHold P gain

*Note: This parameter is for advanced users*

FlowHold (horizontal) P gain.

- Range: 0.1 6.0

- Increment: 0.1

## FHLD_XY_I: FlowHold I gain

*Note: This parameter is for advanced users*

FlowHold (horizontal) I gain

- Range: 0.02 1.00

- Increment: 0.01

## FHLD_XY_IMAX: FlowHold Integrator Max

*Note: This parameter is for advanced users*

FlowHold (horizontal) integrator maximum

- Range: 0 4500

- Increment: 10

- Units: cdeg

## FHLD_FLOW_MAX: FlowHold Flow Rate Max

Controls maximum apparent flow rate in flowhold

- Range: 0.1 2.5

## FHLD_FILT_HZ: FlowHold Filter Frequency

Filter frequency for flow data

- Range: 1 100

- Units: Hz

## FHLD_QUAL_MIN: FlowHold Flow quality minimum

Minimum flow quality to use flow position hold

- Range: 0 255

## FHLD_BRAKE_RATE: FlowHold Braking rate

Controls deceleration rate on stick release

- Range: 1 30

- Units: deg/s

# FLOW Parameters

## FLOW_ENABLE: Optical flow enable/disable

Setting this to Enabled(1) will enable optical flow. Setting this to Disabled(0) will disable optical flow

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
| 1|Enabled|

## FLOW_FXSCALER: X axis optical flow scale factor correction

This sets the parts per thousand scale factor correction applied to the flow sensor X axis optical rate. It can be used to correct for variations in effective focal length. Each positive increment of 1 increases the scale factor applied to the X axis optical flow reading by 0.1%. Negative values reduce the scale factor.

- Range: -200 +200

- Increment: 1

## FLOW_FYSCALER: Y axis optical flow scale factor correction

This sets the parts per thousand scale factor correction applied to the flow sensor Y axis optical rate. It can be used to correct for variations in effective focal length. Each positive increment of 1 increases the scale factor applied to the Y axis optical flow reading by 0.1%. Negative values reduce the scale factor.

- Range: -200 +200

- Increment: 1

## FLOW_ORIENT_YAW: Flow sensor yaw alignment

Specifies the number of centi-degrees that the flow sensor is yawed relative to the vehicle. A sensor with its X-axis pointing to the right of the vehicle X axis has a positive yaw angle.

- Range: -18000 +18000

- Increment: 1

## FLOW_POS_X:  X position offset

*Note: This parameter is for advanced users*

X position of the optical flow sensor focal point in body frame. Positive X is forward of the origin.

- Units: m

## FLOW_POS_Y: Y position offset

*Note: This parameter is for advanced users*

Y position of the optical flow sensor focal point in body frame. Positive Y is to the right of the origin.

- Units: m

## FLOW_POS_Z: Z position offset

*Note: This parameter is for advanced users*

Z position of the optical flow sensor focal point in body frame. Positive Z is down from the origin.

- Units: m

## FLOW_ADDR: Address on the bus

*Note: This parameter is for advanced users*

This is used to select between multiple possible I2C addresses for some sensor types. For PX4Flow you can choose 0 to 7 for the 8 possible addresses on the I2C bus.

- Range: 0 127

# FOLL Parameters

## FOLL_ENABLE: Follow enable/disable

Enabled/disable following a target

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## FOLL_SYSID: Follow target's mavlink system id

Follow target's mavlink system id

- Range: 0 255

## FOLL_DIST_MAX: Follow distance maximum

Follow distance maximum.  targets further than this will be ignored

- Range: 1 1000

- Units: m

## FOLL_OFS_TYPE: Follow offset type

Follow offset type

|Value|Meaning|
|:---:|:---:|
|0|North-East-Down|
| 1|Relative to lead vehicle heading|

## FOLL_OFS_X: Follow offsets in meters north/forward

Follow offsets in meters north/forward.  If positive, this vehicle fly ahead or north of lead vehicle.  Depends on FOLL_OFS_TYPE

- Range: -100 100

- Increment: 1

- Units: m

## FOLL_OFS_Y: Follow offsets in meters east/right

Follow offsets in meters east/right.  If positive, this vehicle fly to the right or east of lead vehicle.  Depends on FOLL_OFS_TYPE

- Range: -100 100

- Increment: 1

- Units: m

## FOLL_OFS_Z: Follow offsets in meters down

Follow offsets in meters down.  If positive, this vehicle fly below the lead vehicle

- Range: -100 100

- Increment: 1

- Units: m

## FOLL_YAW_BEHAVE: Follow yaw behaviour

Follow yaw behaviour

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|Face Lead Vehicle|
|2|Same as Lead vehicle|
|3|Direction of Flight|

## FOLL_POS_P: Follow position error P gain

Follow position error P gain.  Converts the difference between desired vertical speed and actual speed into a desired acceleration that is passed to the throttle acceleration controller

- Range: 0.01 1.00

- Increment: 0.01

## FOLL_ALT_TYPE: Follow altitude type

Follow altitude type

|Value|Meaning|
|:---:|:---:|
|0|absolute|
| 1| relative|

# GND Parameters

## GND_ABS_PRESS: Absolute Pressure

*Note: This parameter is for advanced users*

calibrated ground pressure in Pascals

- ReadOnly: True

- Volatile: True

- Increment: 1

- Units: Pa

## GND_TEMP: ground temperature

*Note: This parameter is for advanced users*

User provided ambient ground temperature in degrees Celsius. This is used to improve the calculation of the altitude the vehicle is at. This parameter is not persistent and will be reset to 0 every time the vehicle is rebooted. A value of 0 means use the internal measurement ambient temperature.

- Volatile: True

- Increment: 1

- Units: degC

## GND_ALT_OFFSET: altitude offset

*Note: This parameter is for advanced users*

altitude offset in meters added to barometric altitude. This is used to allow for automatic adjustment of the base barometric altitude by a ground station equipped with a barometer. The value is added to the barometric altitude read by the aircraft. It is automatically reset to 0 when the barometer is calibrated on each reboot or when a preflight calibration is performed.

- Increment: 0.1

- Units: m

## GND_PRIMARY: Primary barometer

*Note: This parameter is for advanced users*

This selects which barometer will be the primary if multiple barometers are found

|Value|Meaning|
|:---:|:---:|
|0|FirstBaro|
|1|2ndBaro|
|2|3rdBaro|

## GND_EXT_BUS: External baro bus

*Note: This parameter is for advanced users*

This selects the bus number for looking for an I2C barometer

|Value|Meaning|
|:---:|:---:|
|-1|Disabled|
|0|Bus0|
|1|Bus1|

## GND_SPEC_GRAV: Specific Gravity (For water depth measurement)

This sets the specific gravity of the fluid when flying an underwater ROV.

- Values: 1.0:Freshwater,1.024:Saltwater

## GND_ABS_PRESS2: Absolute Pressure

*Note: This parameter is for advanced users*

calibrated ground pressure in Pascals

- ReadOnly: True

- Volatile: True

- Increment: 1

- Units: Pa

## GND_ABS_PRESS3: Absolute Pressure

*Note: This parameter is for advanced users*

calibrated ground pressure in Pascals

- ReadOnly: True

- Volatile: True

- Increment: 1

- Units: Pa

## GND_FLTR_RNG: Range in which sample is accepted

This sets the range around the average value that new samples must be within to be accepted. This can help reduce the impact of noise on sensors that are on long I2C cables. The value is a percentage from the average value. A value of zero disables this filter.

- Range: 0 100

- Increment: 1

- Units: %

# GPS Parameters

## GPS_TYPE: GPS type

*Note: This parameter is for advanced users*

GPS type

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|AUTO|
|2|uBlox|
|3|MTK|
|4|MTK19|
|5|NMEA|
|6|SiRF|
|7|HIL|
|8|SwiftNav|
|9|UAVCAN|
|10|SBF|
|11|GSOF|
|13|ERB|
|14|MAV|
|15|NOVA|

- RebootRequired: True

## GPS_TYPE2: 2nd GPS type

*Note: This parameter is for advanced users*

GPS type of 2nd GPS

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|AUTO|
|2|uBlox|
|3|MTK|
|4|MTK19|
|5|NMEA|
|6|SiRF|
|7|HIL|
|8|SwiftNav|
|9|UAVCAN|
|10|SBF|
|11|GSOF|
|13|ERB|
|14|MAV|
|15|NOVA|

- RebootRequired: True

## GPS_NAVFILTER: Navigation filter setting

*Note: This parameter is for advanced users*

Navigation filter engine setting

|Value|Meaning|
|:---:|:---:|
|0|Portable|
|2|Stationary|
|3|Pedestrian|
|4|Automotive|
|5|Sea|
|6|Airborne1G|
|7|Airborne2G|
|8|Airborne4G|

## GPS_AUTO_SWITCH: Automatic Switchover Setting

*Note: This parameter is for advanced users*

Automatic switchover to GPS reporting best lock

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|UseBest|
|2|Blend|

## GPS_MIN_DGPS: Minimum Lock Type Accepted for DGPS

*Note: This parameter is for advanced users*

Sets the minimum type of differential GPS corrections required before allowing to switch into DGPS mode.

|Value|Meaning|
|:---:|:---:|
|0|Any|
|50|FloatRTK|
|100|IntegerRTK|

- RebootRequired: True

## GPS_SBAS_MODE: SBAS Mode

*Note: This parameter is for advanced users*

This sets the SBAS (satellite based augmentation system) mode if available on this GPS. If set to 2 then the SBAS mode is not changed in the GPS. Otherwise the GPS will be reconfigured to enable/disable SBAS. Disabling SBAS may be worthwhile in some parts of the world where an SBAS signal is available but the baseline is too long to be useful.

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|
|2|NoChange|

## GPS_MIN_ELEV: Minimum elevation

*Note: This parameter is for advanced users*

This sets the minimum elevation of satellites above the horizon for them to be used for navigation. Setting this to -100 leaves the minimum elevation set to the GPS modules default.

- Range: -100 90

- Units: deg

## GPS_INJECT_TO: Destination for GPS_INJECT_DATA MAVLink packets

*Note: This parameter is for advanced users*

The GGS can send raw serial packets to inject data to multiple GPSes.

|Value|Meaning|
|:---:|:---:|
|0|send to first GPS|
|1|send to 2nd GPS|
|127|send to all|

## GPS_SBP_LOGMASK: Swift Binary Protocol Logging Mask

*Note: This parameter is for advanced users*

Masked with the SBP msg_type field to determine whether SBR1/SBR2 data is logged

|Value|Meaning|
|:---:|:---:|
|0|None (0x0000)|
|-1|All (0xFFFF)|
|-256|External only (0xFF00)|

## GPS_RAW_DATA: Raw data logging

*Note: This parameter is for advanced users*

Handles logging raw data; on uBlox chips that support raw data this will log RXM messages into dataflash log; on Septentrio this will log on the equipment's SD card and when set to 2, the autopilot will try to stop logging after disarming and restart after arming

|Value|Meaning|
|:---:|:---:|
|0|Ignore|
|1|Always log|
|2|Stop logging when disarmed (SBF only)|
|5|Only log every five samples (uBlox only)|

- RebootRequired: True

## GPS_GNSS_MODE: GNSS system configuration

*Note: This parameter is for advanced users*

Bitmask for what GNSS system to use on the first GPS (all unchecked or zero to leave GPS as configured)

- Bitmask: 0:GPS,1:SBAS,2:Galileo,3:Beidou,4:IMES,5:QZSS,6:GLOSNASS

|Value|Meaning|
|:---:|:---:|
|0|Leave as currently configured|
| 1|GPS-NoSBAS|
| 3|GPS+SBAS|
| 4|Galileo-NoSBAS|
| 6|Galileo+SBAS|
| 8|Beidou|
| 51|GPS+IMES+QZSS+SBAS (Japan Only)|
| 64|GLONASS|
| 66|GLONASS+SBAS|
| 67|GPS+GLONASS+SBAS|

## GPS_SAVE_CFG: Save GPS configuration

*Note: This parameter is for advanced users*

Determines whether the configuration for this GPS should be written to non-volatile memory on the GPS. Currently working for UBlox 6 series and above.

|Value|Meaning|
|:---:|:---:|
|0|Do not save config|
|1|Save config|
|2|Save only when needed|

## GPS_GNSS_MODE2: GNSS system configuration

*Note: This parameter is for advanced users*

Bitmask for what GNSS system to use on the second GPS (all unchecked or zero to leave GPS as configured)

- Bitmask: 0:GPS,1:SBAS,2:Galileo,3:Beidou,4:IMES,5:QZSS,6:GLOSNASS

|Value|Meaning|
|:---:|:---:|
|0|Leave as currently configured|
| 1|GPS-NoSBAS|
| 3|GPS+SBAS|
| 4|Galileo-NoSBAS|
| 6|Galileo+SBAS|
| 8|Beidou|
| 51|GPS+IMES+QZSS+SBAS (Japan Only)|
| 64|GLONASS|
| 66|GLONASS+SBAS|
| 67|GPS+GLONASS+SBAS|

## GPS_AUTO_CONFIG: Automatic GPS configuration

*Note: This parameter is for advanced users*

Controls if the autopilot should automatically configure the GPS based on the parameters and default settings

|Value|Meaning|
|:---:|:---:|
|0|Disables automatic configuration|
|1|Enable automatic configuration|

## GPS_RATE_MS: GPS update rate in milliseconds

*Note: This parameter is for advanced users*

Controls how often the GPS should provide a position update. Lowering below 5Hz is not allowed

- Range: 50 200

|Value|Meaning|
|:---:|:---:|
|100|10Hz|
|125|8Hz|
|200|5Hz|

- Units: ms

## GPS_RATE_MS2: GPS 2 update rate in milliseconds

*Note: This parameter is for advanced users*

Controls how often the GPS should provide a position update. Lowering below 5Hz is not allowed

- Range: 50 200

|Value|Meaning|
|:---:|:---:|
|100|10Hz|
|125|8Hz|
|200|5Hz|

- Units: ms

## GPS_POS1_X: Antenna X position offset

*Note: This parameter is for advanced users*

X position of the first GPS antenna in body frame. Positive X is forward of the origin. Use antenna phase centroid location if provided by the manufacturer.

- Units: m

## GPS_POS1_Y: Antenna Y position offset

*Note: This parameter is for advanced users*

Y position of the first GPS antenna in body frame. Positive Y is to the right of the origin. Use antenna phase centroid location if provided by the manufacturer.

- Units: m

## GPS_POS1_Z: Antenna Z position offset

*Note: This parameter is for advanced users*

Z position of the first GPS antenna in body frame. Positive Z is down from the origin. Use antenna phase centroid location if provided by the manufacturer.

- Units: m

## GPS_POS2_X: Antenna X position offset

*Note: This parameter is for advanced users*

X position of the second GPS antenna in body frame. Positive X is forward of the origin. Use antenna phase centroid location if provided by the manufacturer.

- Units: m

## GPS_POS2_Y: Antenna Y position offset

*Note: This parameter is for advanced users*

Y position of the second GPS antenna in body frame. Positive Y is to the right of the origin. Use antenna phase centroid location if provided by the manufacturer.

- Units: m

## GPS_POS2_Z: Antenna Z position offset

*Note: This parameter is for advanced users*

Z position of the second GPS antenna in body frame. Positive Z is down from the origin. Use antenna phase centroid location if provided by the manufacturer.

- Units: m

## GPS_DELAY_MS: GPS delay in milliseconds

*Note: This parameter is for advanced users*

Controls the amount of GPS  measurement delay that the autopilot compensates for. Set to zero to use the default delay for the detected GPS type.

- Range: 0 250

- Units: ms

- RebootRequired: True

## GPS_DELAY_MS2: GPS 2 delay in milliseconds

*Note: This parameter is for advanced users*

Controls the amount of GPS  measurement delay that the autopilot compensates for. Set to zero to use the default delay for the detected GPS type.

- Range: 0 250

- Units: ms

- RebootRequired: True

## GPS_BLEND_MASK: Multi GPS Blending Mask

*Note: This parameter is for advanced users*

Determines which of the accuracy measures Horizontal position, Vertical Position and Speed are used to calculate the weighting on each GPS receiver when soft switching has been selected by setting GPS_AUTO_SWITCH to 2

- Bitmask: 0:Horiz Pos,1:Vert Pos,2:Speed

## GPS_BLEND_TC: Blending time constant

*Note: This parameter is for advanced users*

Controls the slowest time constant applied to the calculation of GPS position and height offsets used to adjust different GPS receivers for steady state position differences.

- Range: 5.0 30.0

- Units: s

# GRIP Parameters

## GRIP_ENABLE: Gripper Enable/Disable

Gripper enable/disable

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
| 1|Enabled|

## GRIP_TYPE: Gripper Type

Gripper enable/disable

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|Servo|
|2|EPM|

## GRIP_GRAB: Gripper Grab PWM

*Note: This parameter is for advanced users*

PWM value in microseconds sent to Gripper to initiate grabbing the cargo

- Range: 1000 2000

- Units: PWM

## GRIP_RELEASE: Gripper Release PWM

*Note: This parameter is for advanced users*

PWM value in microseconds sent to Gripper to release the cargo

- Range: 1000 2000

- Units: PWM

## GRIP_NEUTRAL: Neutral PWM

*Note: This parameter is for advanced users*

PWM value in microseconds sent to grabber when not grabbing or releasing

- Range: 1000 2000

- Units: PWM

## GRIP_REGRAB: Gripper Regrab interval

*Note: This parameter is for advanced users*

Time in seconds that gripper will regrab the cargo to ensure grip has not weakened; 0 to disable

- Range: 0 255

- Units: s

## GRIP_UAVCAN_ID: EPM UAVCAN Hardpoint ID

Refer to https://docs.zubax.com/opengrab_epm_v3#UAVCAN_interface

- Range: 0 255

# H Parameters

## H_COL_MID: Collective Zero Thrust

Swash servo position corresponding to zero collective pitch (or zero thrust for asymmetric blades)

- Range: 1000 2000

- Increment: 1

- Units: PWM

## H_COL_MIN: Collective Minimum

Minimum blade pitch. Must be set for proper autorotation performance at best autorotation airspeed

- Range: 1000 2000

- Increment: 1

- Units: PWM

## H_COL_MAX: Collective Maximum

Maximum blade pitch. Must be set to correspond with maximum available engine torque at full collective climb

- Range: 1000 2000

- Increment: 1

- Units: PWM

## H_COL_YAW: Collective-Yaw Mixing

Feed-forward compensation to automatically add rudder input when collective pitch is increased. Can be positive or negative depending on mechanics.

- Range: -10 10

- Increment: 0.1

## H_CYCLIC_DEG: Cyclic Degrees

Cyclic tilt angle of the swashplate. Normally set this to whatever it takes to get 7-8 degrees of cyclic pitch

- Range: 0 45

- Increment: 1

- Units: deg

## H_GOV_DROOP: Engine #1 Droop Response

AutoThrottle governor droop response under load, normal settings of 0-100%. Higher value is quicker response but may cause surging. Adjust this to be as aggressive as possible without getting surging or Rrpm over-run when the governor engages. For twin-engine helicopters this will normally be tuned in static hover, adjusting the droop response higher on each engine until governor hunting is noted, then reduce the setting to where the governor is stable

- Range: 10 50

- Increment: 1

- Units: %

## H_GOV_TORQUE: Governor Torque Limiter

Adjusts the engine's torque rise percent on AutoThrottle during governor ramp-up to full engage speed. The torque rise will determine how fast the rotor speed will ramp up when the governor is turned on. 30% torque rise is a good starting setting to adjust the governor ramp-in for piston and turbine engines

- Range: 10 60

- Increment: 1

- Units: %

## H_GOV_TCGAIN: Engine #1 TCGain

Percentage of throttle curve in governor output. This provides a feed-forward response to sudden loading or unloading of the rotor system. If Rrpm drops below Rrpm Low Warning during full collective climb increase the throttle curve gain

- Range: 0 100

- Increment: 1

- Units: %

## H_ROTOR_CRITICAL: Critical Rotor Speed

Percentage of normal rotor speed where entry to autorotation becomes dangerous. For helicopters with rotor speed sensor should be set to a percentage of the rotor rpm setting. Even if governor is not used when a speed sensor is installed, set the rotor rpm to normal headspeed then set critical to a percentage of normal rpm (usually 90%). This can be considered the bottom of the warning arc for autorotation. For helicopters without rotor speed sensor leave at 90%. Lack of a speed sensor results in using an estimated rotor speed instead of actual and is only marginally accurate

- Range: 50 95

- Increment: 1

- Units: %

## H_ROTOR_RPM: Headspeed RPM

Set to the rotor rpm your helicopter runs in flight. When a speed sensor is installed the rotor governor maintains this speed. Also used for autorotation and for runup

- Range: 500 2500

- Increment: 10

## H_ROTOR_RUNUP: Rotor Runup Time

Time in seconds for the main rotor to reach full speed on AutoThrottle. SET TO ZERO TO USE ROTOR SPEED SENSOR FOR RUNUP (recommended). If not using rotor speed sensor the rotor runup must be at least 1 second longer than the throttle ramp time.!WARNING! - when measured rotor speed is not used to determine runup, setting rotor runup time to an excessively high value can cause rapid power recovery from manual throttle, resulting in blade lag and potential rotor imbalance. With all electric helicopters it is recommended to set rotor runup one second longer than throttle ramp time. Piston and turbine helicopters must use a rotor speed sensor with this setting set to zero

- Range: 0 60

- Units: s

## H_SWASH_SETUP: Swashplate Setup

Manual servo override for swashplate setup only

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Passthrough|
|2|Max collective|
|3|Mid collective|
|4|Min collective|

## H_THROTTLE_IDLE: Engine Ground Idle

For piston or turbine engines in single-engine helicopters only. Use of manual throttle to set engine idle speed is recommended instead of using this setting. For twin-engine helicopters always set the engine ground idle speeds with the RC radio manual throttles as using this setting will not result in the same idle speed for both engines. At ground idle the engines should idle with clutch disengaged, and for engine start. !!WARNING!! Using this setting requires disarm of the flight control to shut down engines on either single or twin-engine helicopters. Using this setting for electric helicopters could result in motor start when the flight control system is armed. This is a legacy setting, it will be deprecated in future versions of HeliPilot

- Range: 0 55

- Increment: 1

## H_THROTTLE_P1: Engine #1 P1

Sets the engine's throttle percent for the throttle curve with the swashplate all the way to its maximum negative or low collective pitch position. This setting, combined with THROTTLE_P2 corresponds to engine flight idle, rotor turning at rated speed with no engine load

- Range: 0 100

- Increment: 1

## H_THROTTLE_P2: Engine #1 P2

Sets the engine's throttle percent for the throttle curve with the swashplate at 25% of it's full collective travel.This may or may not correspond to 25% position of the collective stick, depending on the range of negative pitch in the setup. Example: if the setup has -2 degree to +10 degree collective pitch setup, the total range is 12 degrees. 25% of 12 degrees is 3 degrees, so this setting would correspond to +1 degree of positive pitch. This setting, combined with THROTTLE_P1 corresponds to engine flight idle, rotors turning at rated speed with no engine load

- Range: 0 100

- Increment: 1

## H_THROTTLE_P3: Engine #1 P3

Sets the engine's throttle percent for the throttle curve with the swashplate at 50% of it's full collective travel.This may or may not correspond to 50% position of the collective stick, depending on the range of negative pitch in the setup. Example: if the setup has -2 degree to +10 degree collective pitch setup, the total range is 12 degrees. 50% of 12 degrees is 6 degrees, so this setting would correspond to +4 degrees of positive pitch

- Range: 0 100

- Increment: 1

## H_THROTTLE_P4: Engine #1 P4

Sets the engine's throttle percent for the throttle curve with the swashplate at 75% of it's full collective travel.This may or may not correspond to 75% position of the collective stick, depending on the range of negative pitch in the setup. Example: if the setup has -2 degree to +10 degree collective pitch setup, the total range is 12 degrees. 75% of 12 degrees is 9 degrees, so this setting would correspond to +7 degrees of positive pitch

- Range: 0 100

- Increment: 1

## H_THROTTLE_P5: Engine #1 P5

Sets the engine's throttle percent for the throttle curve with the swashplate at 100% of it's full collective travel, which is maximum positive pitch

- Range: 0 100

- Increment: 1

## H_THROTTLE_RAMP: Throttle Ramp Time

Time in seconds for throttle to ramp from ground idle to AutoThrottle when manual throttle(s) are suddenly advanced from fuel cutoff to current throttle curve position. This setting is used primarily by piston and turbine engines to smoothly engage the transmission clutch. However, it can also be used for electric ESC's that do not have an internal soft-start. If used with electric ESC with soft-start it is recommended to set this to 1 second so as to not confuse the ESC's soft-start function

- Range: 0 60

- Units: s

## H_NUM_ENGINES: Number of Engines

Set number of active throttle controls for either single-engine or twin-engine helicopters. If twin-engine is selected RC7 input is used for engine #2 throttle control. RC8 input is used for engine #1 throttle control on both single and twin-engine helicopters. One of the SERVO outputs must be set to HeliThrottle2 to enable the throttle servo output for the second engine

|Value|Meaning|
|:---:|:---:|
|1|Single Engine|
|2|Twin Engine|

## H_GOV2_DROOP: Engine #2 Droop Response

AutoThrottle governor droop response under load for engine #2, normal settings of 10-100%. Higher value is quicker response but may cause surging. Adjust this to be as aggressive as possible without getting surging or Rrpm over-run when the governor engages. For twin-engine helicopters this will normally be tuned in static hover, adjusting the droop response higher on each engine until governor hunting is noted, then reduce the setting to where the governor is stable

- Range: 10 50

- Increment: 1

- Units: %

## H_GOV2_TCGAIN: Engine #2 TCGain

Percentage of throttle curve in governor output for engine #2. This provides a feed-forward response to sudden loading or unloading of the rotor system. If Rrpm drops below Rrpm Low Warning during full collective climb increase the throttle curve gain

- Range: 0 100

- Increment: 1

- Units: %

## H_THROTTLE2_P1: Engine #2 P1

Sets the engine's throttle percent for the throttle curve with the swashplate all the way to its maximum negative or low collective pitch position for engine #2. This setting, combined with THROTTLE2_P2 corresponds to engine flight idle, rotors turning at rated speed with no engine load

- Range: 0 100

- Increment: 1

## H_THROTTLE2_P2: Engine #2 P2

Sets the engine's throttle percent for the throttle curve with the swashplate at 25% of it's full collective travel for engine #2.This may or may not correspond to 25% position of the collective stick, depending on the range of negative pitch in the setup. Example: if the setup has -2 degree to +10 degree collective pitch setup, the total range is 12 degrees. 25% of 12 degrees is 3 degrees, so this setting would correspond to +1 degree of positive pitch. This setting, combined with THROTTLE2_P1 corresponds to engine flight idle, rotors turning at rated speed with no engine load

- Range: 0 100

- Increment: 1

## H_THROTTLE2_P3: Engine #2 P3

Sets the engine's throttle percent for the throttle curve with the swashplate at 50% of it's full collective travel for engine #2.This may or may not correspond to 50% position of the collective stick, depending on the range of negative pitch in the setup. Example: if the setup has -2 degree to +10 degree collective pitch setup, the total range is 12 degrees. 50% of 12 degrees is 6 degrees, so this setting would correspond to +4 degrees of positive pitch

- Range: 0 100

- Increment: 1

## H_THROTTLE2_P4: Engine #2 P4

Sets the engine's throttle percent for the throttle curve with the swashplate at 75% of it's full collective travel for engine #2.This may or may not correspond to 75% position of the collective stick, depending on the range of negative pitch in the setup. Example: if the setup has -2 degree to +10 degree collective pitch setup, the total range is 12 degrees. 75% of 12 degrees is 9 degrees, so this setting would correspond to +7 degrees of positive pitch

- Range: 0 100

- Increment: 1

## H_THROTTLE2_P5: Engine #2 P5

Sets the engine's throttle percent for the throttle curve with the swashplate at 100% of it's full collective travel for engine #2, which is maximum positive pitch

- Range: 0 100

- Increment: 1

# HSWASH Parameters

## H_SWASHTYPE: Swashplate Type

H3_120/H3_140 plates have SERVO1 left side, SERVO2 right side, SERVO3 (elevator) in rear. HR3_120/HR3_140 have SERVO1 right side, SERVO2 left side, SERVO3 (elevator) in front. For HR3 style swashplate use H3_120/H3_140 and reverse servo and collective directions as necessary. For all H3_90 swashplates use H4_90 and don't use servo output for the missing servo. For H4-90 SERVOS1 and 2 are left/right respectively, SERVOS3 and 4 are rear/front respectively. For H4-45 SERVOS1 and 2 are LF/RF, SERVOS3 and 4 are LR/RR. For four-servo swashplates fourth servo output must be enabled on a SERVO output labeled Cyclic4 

|Value|Meaning|
|:---:|:---:|
|1|H1 non-CPPM|
|2|H3_140|
|3|H3_120|
|4|H4_90|
|5|H4_45|

## H_SWASHCOLL_DIR: Collective Control Direction

Direction collective moves to increase blade pitch. 0 for Normal, 1 for Reversed

|Value|Meaning|
|:---:|:---:|
|0|Normal|
|1|Reversed|

## H_SWASHLINEAR: Linearize swashplate servo mechanical throw

This setting is primarily for four-servo swashplates to prevent servo binding. It linearizes the swashplate servo's mechanical output to account for nonlinear output due to arm rotation.  This requires a specific mechanical setup procedure to work properly.  The servo arm must be centered on the mechanical throw at the servo trim position and the servo trim position kept as close to 1500 pwm as possible. Leveling the swashplate can only be done through the swash links. After the swashplate is level the pitch links should be adjusted at a value of 1500 pwm to achieve zero blade pitch

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

# IM Parameters

## IM_STAB_COL_1: Stick At Bottom

Collective pitch percentage at 0% collective stick travel. If the setup has a significant amount of negative pitch, and the pilot desires to not use the negative pitch in Stabilize then set this higher than 0%

- Range: 0 30

- Increment: 1

- Units: %

## IM_STAB_COL_2: Stick at 40%

Collective pitch percentage at 40% collective stick travel. This setting allows a custom collective curve to get the helicopter to hover at center stick travel in Stabilize flight mode to line up the collective control for smooth transition to the altitude controlled flight modes. Setting this and the Stick at 60% points closer together will flatten the collective curve at center stick travel to make collective management easier in Stabilize flight mode

- Range: 30 65

- Increment: 1

- Units: %

## IM_STAB_COL_3: Stick at 60%

Collective pitch percentage at 60% collective stick travel. This setting allows a custom collective curve to get the helicopter to hover at center stick travel in Stabilize flight mode to line up the collective control for smooth transition to the altitude controlled flight modes. Setting this and the Stick at 40% points closer together will flatten the collective curve at center stick travel to make collective management easier in Stabilize flight mode

- Range: 50 85

- Increment: 1

- Units: %

## IM_STAB_COL_4: Stick At Top

Collective pitch percentage at 100% collective stick travel. This setting allows a custom collective maximum pitch in Stabilize flight mode. If the setup has a significant amount of maximum collective and it is desired to not use the full the collective pitch in Stabilize, set this to a lower value than 100%

- Range: 85 100

- Increment: 1

- Units: %

## IM_ACRO_COL_EXP: Acro Mode Collective Expo

*Note: This parameter is for advanced users*

Used to soften collective pitch inputs near center point in Acro mode.

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|0.1|Very Low|
|0.2|Low|
|0.3|Medium|
|0.4|High|
|0.5|Very High|

# INS Parameters

## INS_PRODUCT_ID: IMU Product ID

*Note: This parameter is for advanced users*

unused

## INS_GYROFFS_X: Gyro offsets of X axis

*Note: This parameter is for advanced users*

Gyro sensor offsets of X axis. This is setup on each boot during gyro calibrations

- Units: rad/s

## INS_GYROFFS_Y: Gyro offsets of Y axis

*Note: This parameter is for advanced users*

Gyro sensor offsets of Y axis. This is setup on each boot during gyro calibrations

- Units: rad/s

## INS_GYROFFS_Z: Gyro offsets of Z axis

*Note: This parameter is for advanced users*

Gyro sensor offsets of Z axis. This is setup on each boot during gyro calibrations

- Units: rad/s

## INS_GYR2OFFS_X: Gyro2 offsets of X axis

*Note: This parameter is for advanced users*

Gyro2 sensor offsets of X axis. This is setup on each boot during gyro calibrations

- Units: rad/s

## INS_GYR2OFFS_Y: Gyro2 offsets of Y axis

*Note: This parameter is for advanced users*

Gyro2 sensor offsets of Y axis. This is setup on each boot during gyro calibrations

- Units: rad/s

## INS_GYR2OFFS_Z: Gyro2 offsets of Z axis

*Note: This parameter is for advanced users*

Gyro2 sensor offsets of Z axis. This is setup on each boot during gyro calibrations

- Units: rad/s

## INS_GYR3OFFS_X: Gyro3 offsets of X axis

*Note: This parameter is for advanced users*

Gyro3 sensor offsets of X axis. This is setup on each boot during gyro calibrations

- Units: rad/s

## INS_GYR3OFFS_Y: Gyro3 offsets of Y axis

*Note: This parameter is for advanced users*

Gyro3 sensor offsets of Y axis. This is setup on each boot during gyro calibrations

- Units: rad/s

## INS_GYR3OFFS_Z: Gyro3 offsets of Z axis

*Note: This parameter is for advanced users*

Gyro3 sensor offsets of Z axis. This is setup on each boot during gyro calibrations

- Units: rad/s

## INS_ACCSCAL_X: Accelerometer scaling of X axis

*Note: This parameter is for advanced users*

Accelerometer scaling of X axis.  Calculated during acceleration calibration routine

- Range: 0.8 1.2

## INS_ACCSCAL_Y: Accelerometer scaling of Y axis

*Note: This parameter is for advanced users*

Accelerometer scaling of Y axis  Calculated during acceleration calibration routine

- Range: 0.8 1.2

## INS_ACCSCAL_Z: Accelerometer scaling of Z axis

*Note: This parameter is for advanced users*

Accelerometer scaling of Z axis  Calculated during acceleration calibration routine

- Range: 0.8 1.2

## INS_ACCOFFS_X: Accelerometer offsets of X axis

*Note: This parameter is for advanced users*

Accelerometer offsets of X axis. This is setup using the acceleration calibration or level operations

- Range: -3.5 3.5

- Units: m/s/s

## INS_ACCOFFS_Y: Accelerometer offsets of Y axis

*Note: This parameter is for advanced users*

Accelerometer offsets of Y axis. This is setup using the acceleration calibration or level operations

- Range: -3.5 3.5

- Units: m/s/s

## INS_ACCOFFS_Z: Accelerometer offsets of Z axis

*Note: This parameter is for advanced users*

Accelerometer offsets of Z axis. This is setup using the acceleration calibration or level operations

- Range: -3.5 3.5

- Units: m/s/s

## INS_ACC2SCAL_X: Accelerometer2 scaling of X axis

*Note: This parameter is for advanced users*

Accelerometer2 scaling of X axis.  Calculated during acceleration calibration routine

- Range: 0.8 1.2

## INS_ACC2SCAL_Y: Accelerometer2 scaling of Y axis

*Note: This parameter is for advanced users*

Accelerometer2 scaling of Y axis  Calculated during acceleration calibration routine

- Range: 0.8 1.2

## INS_ACC2SCAL_Z: Accelerometer2 scaling of Z axis

*Note: This parameter is for advanced users*

Accelerometer2 scaling of Z axis  Calculated during acceleration calibration routine

- Range: 0.8 1.2

## INS_ACC2OFFS_X: Accelerometer2 offsets of X axis

*Note: This parameter is for advanced users*

Accelerometer2 offsets of X axis. This is setup using the acceleration calibration or level operations

- Range: -3.5 3.5

- Units: m/s/s

## INS_ACC2OFFS_Y: Accelerometer2 offsets of Y axis

*Note: This parameter is for advanced users*

Accelerometer2 offsets of Y axis. This is setup using the acceleration calibration or level operations

- Range: -3.5 3.5

- Units: m/s/s

## INS_ACC2OFFS_Z: Accelerometer2 offsets of Z axis

*Note: This parameter is for advanced users*

Accelerometer2 offsets of Z axis. This is setup using the acceleration calibration or level operations

- Range: -3.5 3.5

- Units: m/s/s

## INS_ACC3SCAL_X: Accelerometer3 scaling of X axis

*Note: This parameter is for advanced users*

Accelerometer3 scaling of X axis.  Calculated during acceleration calibration routine

- Range: 0.8 1.2

## INS_ACC3SCAL_Y: Accelerometer3 scaling of Y axis

*Note: This parameter is for advanced users*

Accelerometer3 scaling of Y axis  Calculated during acceleration calibration routine

- Range: 0.8 1.2

## INS_ACC3SCAL_Z: Accelerometer3 scaling of Z axis

*Note: This parameter is for advanced users*

Accelerometer3 scaling of Z axis  Calculated during acceleration calibration routine

- Range: 0.8 1.2

## INS_ACC3OFFS_X: Accelerometer3 offsets of X axis

*Note: This parameter is for advanced users*

Accelerometer3 offsets of X axis. This is setup using the acceleration calibration or level operations

- Range: -3.5 3.5

- Units: m/s/s

## INS_ACC3OFFS_Y: Accelerometer3 offsets of Y axis

*Note: This parameter is for advanced users*

Accelerometer3 offsets of Y axis. This is setup using the acceleration calibration or level operations

- Range: -3.5 3.5

- Units: m/s/s

## INS_ACC3OFFS_Z: Accelerometer3 offsets of Z axis

*Note: This parameter is for advanced users*

Accelerometer3 offsets of Z axis. This is setup using the acceleration calibration or level operations

- Range: -3.5 3.5

- Units: m/s/s

## INS_GYRO_FILTER: Gyro filter cutoff frequency

*Note: This parameter is for advanced users*

Filter cutoff frequency for gyroscopes. This can be set to a lower value to try to cope with very high vibration levels in aircraft. This option takes effect on the next reboot. A value of zero means no filtering (not recommended!)

- Range: 0 127

- Units: Hz

## INS_ACCEL_FILTER: Accel filter cutoff frequency

*Note: This parameter is for advanced users*

Filter cutoff frequency for accelerometers. This can be set to a lower value to try to cope with very high vibration levels in aircraft. This option takes effect on the next reboot. A value of zero means no filtering (not recommended!)

- Range: 0 127

- Units: Hz

## INS_USE: Use first IMU for attitude, velocity and position estimates

*Note: This parameter is for advanced users*

Use first IMU for attitude, velocity and position estimates

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## INS_USE2: Use second IMU for attitude, velocity and position estimates

*Note: This parameter is for advanced users*

Use second IMU for attitude, velocity and position estimates

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## INS_USE3: Use third IMU for attitude, velocity and position estimates

*Note: This parameter is for advanced users*

Use third IMU for attitude, velocity and position estimates

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## INS_STILL_THRESH: Stillness threshold for detecting if we are moving

*Note: This parameter is for advanced users*

Threshold to tolerate vibration to determine if vehicle is motionless. This depends on the frame type and if there is a constant vibration due to motors before launch or after landing. Total motionless is about 0.05. Suggested values: Planes/rover use 0.1, multirotors use 1, tradHeli uses 5

- Range: 0.05 50

## INS_GYR_CAL: Gyro Calibration scheme

*Note: This parameter is for advanced users*

Conrols when automatic gyro calibration is performed

|Value|Meaning|
|:---:|:---:|
|0|Never|
| 1|Start-up only|

## INS_TRIM_OPTION: Accel cal trim option

*Note: This parameter is for advanced users*

Specifies how the accel cal routine determines the trims

|Value|Meaning|
|:---:|:---:|
|0|Don't adjust the trims|
|1|Assume first orientation was level|
|2|Assume ACC_BODYFIX is perfectly aligned to the vehicle|

## INS_ACC_BODYFIX: Body-fixed accelerometer

*Note: This parameter is for advanced users*

The body-fixed accelerometer to be used for trim calculation

|Value|Meaning|
|:---:|:---:|
|1|IMU 1|
|2|IMU 2|
|3|IMU 3|

## INS_POS1_X: IMU accelerometer X position

*Note: This parameter is for advanced users*

X position of the first IMU Accelerometer in body frame. Positive X is forward of the origin. Attention: The IMU should be located as close to the vehicle c.g. as practical so that the value of this parameter is minimised. Failure to do so can result in noisy navigation velocity measurements due to vibration and IMU gyro noise. If the IMU cannot be moved and velocity noise is a problem, a location closer to the IMU can be used as the body frame origin.

- Units: m

## INS_POS1_Y: IMU accelerometer Y position

*Note: This parameter is for advanced users*

Y position of the first IMU accelerometer in body frame. Positive Y is to the right of the origin. Attention: The IMU should be located as close to the vehicle c.g. as practical so that the value of this parameter is minimised. Failure to do so can result in noisy navigation velocity measurements due to vibration and IMU gyro noise. If the IMU cannot be moved and velocity noise is a problem, a location closer to the IMU can be used as the body frame origin.

- Units: m

## INS_POS1_Z: IMU accelerometer Z position

*Note: This parameter is for advanced users*

Z position of the first IMU accelerometer in body frame. Positive Z is down from the origin. Attention: The IMU should be located as close to the vehicle c.g. as practical so that the value of this parameter is minimised. Failure to do so can result in noisy navigation velocity measurements due to vibration and IMU gyro noise. If the IMU cannot be moved and velocity noise is a problem, a location closer to the IMU can be used as the body frame origin.

- Units: m

## INS_POS2_X: IMU accelerometer X position

*Note: This parameter is for advanced users*

X position of the second IMU accelerometer in body frame. Positive X is forward of the origin. Attention: The IMU should be located as close to the vehicle c.g. as practical so that the value of this parameter is minimised. Failure to do so can result in noisy navigation velocity measurements due to vibration and IMU gyro noise. If the IMU cannot be moved and velocity noise is a problem, a location closer to the IMU can be used as the body frame origin.

- Units: m

## INS_POS2_Y: IMU accelerometer Y position

*Note: This parameter is for advanced users*

Y position of the second IMU accelerometer in body frame. Positive Y is to the right of the origin. Attention: The IMU should be located as close to the vehicle c.g. as practical so that the value of this parameter is minimised. Failure to do so can result in noisy navigation velocity measurements due to vibration and IMU gyro noise. If the IMU cannot be moved and velocity noise is a problem, a location closer to the IMU can be used as the body frame origin.

- Units: m

## INS_POS2_Z: IMU accelerometer Z position

*Note: This parameter is for advanced users*

Z position of the second IMU accelerometer in body frame. Positive Z is down from the origin. Attention: The IMU should be located as close to the vehicle c.g. as practical so that the value of this parameter is minimised. Failure to do so can result in noisy navigation velocity measurements due to vibration and IMU gyro noise. If the IMU cannot be moved and velocity noise is a problem, a location closer to the IMU can be used as the body frame origin.

- Units: m

## INS_POS3_X: IMU accelerometer X position

*Note: This parameter is for advanced users*

X position of the third IMU accelerometer in body frame. Positive X is forward of the origin. Attention: The IMU should be located as close to the vehicle c.g. as practical so that the value of this parameter is minimised. Failure to do so can result in noisy navigation velocity measurements due to vibration and IMU gyro noise. If the IMU cannot be moved and velocity noise is a problem, a location closer to the IMU can be used as the body frame origin.

- Units: m

## INS_POS3_Y: IMU accelerometer Y position

*Note: This parameter is for advanced users*

Y position of the third IMU accelerometer in body frame. Positive Y is to the right of the origin. Attention: The IMU should be located as close to the vehicle c.g. as practical so that the value of this parameter is minimised. Failure to do so can result in noisy navigation velocity measurements due to vibration and IMU gyro noise. If the IMU cannot be moved and velocity noise is a problem, a location closer to the IMU can be used as the body frame origin.

- Units: m

## INS_POS3_Z: IMU accelerometer Z position

*Note: This parameter is for advanced users*

Z position of the third IMU accelerometer in body frame. Positive Z is down from the origin. Attention: The IMU should be located as close to the vehicle c.g. as practical so that the value of this parameter is minimised. Failure to do so can result in noisy navigation velocity measurements due to vibration and IMU gyro noise. If the IMU cannot be moved and velocity noise is a problem, a location closer to the IMU can be used as the body frame origin.

- Units: m

## INS_GYR_ID: Gyro ID

*Note: This parameter is for advanced users*

Gyro sensor ID, taking into account its type, bus and instance

- ReadOnly: True

## INS_GYR2_ID: Gyro2 ID

*Note: This parameter is for advanced users*

Gyro2 sensor ID, taking into account its type, bus and instance

- ReadOnly: True

## INS_GYR3_ID: Gyro3 ID

*Note: This parameter is for advanced users*

Gyro3 sensor ID, taking into account its type, bus and instance

- ReadOnly: True

## INS_ACC_ID: Accelerometer ID

*Note: This parameter is for advanced users*

Accelerometer sensor ID, taking into account its type, bus and instance

- ReadOnly: True

## INS_ACC2_ID: Accelerometer2 ID

*Note: This parameter is for advanced users*

Accelerometer2 sensor ID, taking into account its type, bus and instance

- ReadOnly: True

## INS_ACC3_ID: Accelerometer3 ID

*Note: This parameter is for advanced users*

Accelerometer3 sensor ID, taking into account its type, bus and instance

- ReadOnly: True

## INS_FAST_SAMPLE: Fast sampling mask

*Note: This parameter is for advanced users*

Mask of IMUs to enable fast sampling on, if available

- Bitmask: 0:FirstIMU,1:SecondIMU,2:ThirdIMU

|Value|Meaning|
|:---:|:---:|
|1|FirstIMUOnly|
|3|FirstAndSecondIMU|

# INSLOG Parameters

## INS_LOG_BAT_CNT: sample count per batch

*Note: This parameter is for advanced users*

Number of samples to take when logging streams of IMU sensor readings.  Will be rounded down to a multiple of 32.

- Increment: 32

## INS_LOG_BAT_MASK: Sensor Bitmask

*Note: This parameter is for advanced users*

Bitmap of which IMUs to log batch data for

- Bitmask: 0:IMU1,1:IMU2,2:IMU3

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|First IMU|
|255|All|

## INS_LOG_BAT_OPT: Batch Logging Options Mask

*Note: This parameter is for advanced users*

Options for the BatchSampler

- Bitmask: 0:Sensor-Rate Logging (sample at full sensor rate seen by AP)

## INS_LOG_BAT_LGIN: logging interval

Interval between pushing samples to the DataFlash log

- Units: ms

- Increment: 10

## INS_LOG_BAT_LGCT: logging count

Number of samples to push to count every INS_LOG_BAT_LGIN

- Increment: 1

# INSNOTCH Parameters

## INS_NOTCH_ENABLE: Enable

*Note: This parameter is for advanced users*

Enable notch filter

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## INS_NOTCH_FREQ: Frequency

*Note: This parameter is for advanced users*

Notch center frequency in Hz

- Range: 10 200

- Units: Hz

## INS_NOTCH_BW: Bandwidth

*Note: This parameter is for advanced users*

Notch bandwidth in Hz

- Range: 5 50

- Units: Hz

## INS_NOTCH_ATT: Attenuation

*Note: This parameter is for advanced users*

Notch attenuation in dB

- Range: 5 30

- Units: dB

# LGR Parameters

## LGR_SERVO_RTRACT: Landing Gear Servo Retracted PWM Value

Servo PWM value in microseconds when landing gear is retracted

- Range: 1000 2000

- Increment: 1

- Units: PWM

## LGR_SERVO_DEPLOY: Landing Gear Servo Deployed PWM Value

Servo PWM value in microseconds when landing gear is deployed

- Range: 1000 2000

- Increment: 1

- Units: PWM

## LGR_STARTUP: Landing Gear Startup position

Landing Gear Startup behaviour control

|Value|Meaning|
|:---:|:---:|
|0|WaitForPilotInput|
| 1|Retract|
| 2|Deploy|

# LOG Parameters

## LOG_BACKEND_TYPE: DataFlash Backend Storage type

0 for None, 1 for File, 2 for dataflash mavlink, 3 for both file and dataflash

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|File|
|2|MAVLink|
|3|BothFileAndMAVLink|

## LOG_FILE_BUFSIZE: Maximum DataFlash File Backend buffer size (in kilobytes)

The DataFlash_File backend uses a buffer to store data before writing to the block device.  Raising this value may reduce "gaps" in your SD card logging.  This buffer size may be reduced depending on available memory.  PixHawk requires at least 4 kilobytes.  Maximum value available here is 64 kilobytes.

## LOG_DISARMED: Enable logging while disarmed

If LOG_DISARMED is set to 1 then logging will be enabled while disarmed. This can make for very large logfiles but can help a lot when tracking down startup issues

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## LOG_REPLAY: Enable logging of information needed for Replay

If LOG_REPLAY is set to 1 then the EKF2 state estimator will log detailed information needed for diagnosing problems with the Kalman filter. It is suggested that you also raise LOG_FILE_BUFSIZE to give more buffer space for logging and use a high quality microSD card to ensure no sensor data is lost

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## LOG_FILE_DSRMROT: Stop logging to current file on disarm

When set, the current log file is closed when the vehicle is disarmed.  If LOG_DISARMED is set then a fresh log will be opened.

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## LOG_MAV_BUFSIZE: Maximum DataFlash MAVLink Backend buffer size

*Note: This parameter is for advanced users*

Maximum amount of memory to allocate to DataFlash-over-mavlink

- Units: kB

# LOIT Parameters

## LOIT_ANG_MAX: Loiter Angle Max

*Note: This parameter is for advanced users*

Loiter maximum lean angle. Set to zero for 2/3 of PSC_ANGLE_MAX or ANGLE_MAX

- Range: 0 45

- Increment: 1

- Units: deg

## LOIT_SPEED: Loiter Horizontal Maximum Speed

Defines the maximum speed in cm/s which the aircraft will travel horizontally while in loiter mode

- Range: 20 2000

- Increment: 50

- Units: cm/s

## LOIT_ACC_MAX: Loiter maximum correction acceleration

*Note: This parameter is for advanced users*

Loiter maximum correction acceleration in cm/s/s.  Higher values cause the copter to correct position errors more aggressively.

- Range: 100 981

- Increment: 1

- Units: cm/s/s

## LOIT_BRK_ACCEL: Loiter braking acceleration

*Note: This parameter is for advanced users*

Loiter braking acceleration in cm/s/s. Higher values stop the copter more quickly when the stick is centered.

- Range: 25 250

- Increment: 1

- Units: cm/s/s

## LOIT_BRK_JERK: Loiter braking jerk

*Note: This parameter is for advanced users*

Loiter braking jerk in cm/s/s/s. Higher values will remove braking faster if the pilot moves the sticks during a braking manuver.

- Range: 500 5000

- Increment: 1

- Units: cm/s/s/s

## LOIT_BRK_DELAY: Loiter brake start delay (in seconds)

*Note: This parameter is for advanced users*

Loiter brake start delay (in seconds)

- Range: 0 2

- Increment: 0.1

- Units: s

# MIS Parameters

## MIS_TOTAL: Total mission commands

*Note: This parameter is for advanced users*

The number of mission mission items that has been loaded by the ground station. Do not change this manually.

- Range: 0 32766

- Increment: 1

## MIS_RESTART: Mission Restart when entering Auto mode

*Note: This parameter is for advanced users*

Controls mission starting point when entering Auto mode (either restart from beginning of mission or resume from last command run)

|Value|Meaning|
|:---:|:---:|
|0|Resume Mission|
| 1|Restart Mission|

## MIS_OPTIONS: Mission options bitmask

*Note: This parameter is for advanced users*

Bitmask of what options to use in missions.

- Bitmask: 0:Clear Mission on reboot

# MNT Parameters

## MNT_DEFLT_MODE: Mount default operating mode

Mount default operating mode on startup and after control is returned from autopilot

|Value|Meaning|
|:---:|:---:|
|0|Retracted|
|1|Neutral|
|2|MavLink Targeting|
|3|RC Targeting|
|4|GPS Point|

## MNT_RETRACT_X: Mount roll angle when in retracted position

Mount roll angle when in retracted position

- Range: -180.00 179.99

- Increment: 1

- Units: deg

## MNT_RETRACT_Y: Mount tilt/pitch angle when in retracted position

Mount tilt/pitch angle when in retracted position

- Range: -180.00 179.99

- Increment: 1

- Units: deg

## MNT_RETRACT_Z: Mount yaw/pan angle when in retracted position

Mount yaw/pan angle when in retracted position

- Range: -180.00 179.99

- Increment: 1

- Units: deg

## MNT_NEUTRAL_X: Mount roll angle when in neutral position

Mount roll angle when in neutral position

- Range: -180.00 179.99

- Increment: 1

- Units: deg

## MNT_NEUTRAL_Y: Mount tilt/pitch angle when in neutral position

Mount tilt/pitch angle when in neutral position

- Range: -180.00 179.99

- Increment: 1

- Units: deg

## MNT_NEUTRAL_Z: Mount pan/yaw angle when in neutral position

Mount pan/yaw angle when in neutral position

- Range: -180.00 179.99

- Increment: 1

- Units: deg

## MNT_STAB_ROLL: Stabilize mount's roll angle

enable roll stabilisation relative to Earth

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## MNT_STAB_TILT: Stabilize mount's pitch/tilt angle

enable tilt/pitch stabilisation relative to Earth

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## MNT_STAB_PAN: Stabilize mount pan/yaw angle

enable pan/yaw stabilisation relative to Earth

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## MNT_RC_IN_ROLL: roll RC input channel

0 for none, any other for the RC channel to be used to control roll movements

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|5|RC5|
|6|RC6|
|7|RC7|
|8|RC8|
|9|RC9|
|10|RC10|
|11|RC11|
|12|RC12|

## MNT_ANGMIN_ROL: Minimum roll angle

Minimum physical roll angular position of mount.

- Range: -18000 17999

- Increment: 1

- Units: cdeg

## MNT_ANGMAX_ROL: Maximum roll angle

Maximum physical roll angular position of the mount

- Range: -18000 17999

- Increment: 1

- Units: cdeg

## MNT_RC_IN_TILT: tilt (pitch) RC input channel

0 for none, any other for the RC channel to be used to control tilt (pitch) movements

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|5|RC5|
|6|RC6|
|7|RC7|
|8|RC8|
|9|RC9|
|10|RC10|
|11|RC11|
|12|RC12|

## MNT_ANGMIN_TIL: Minimum tilt angle

Minimum physical tilt (pitch) angular position of mount.

- Range: -18000 17999

- Increment: 1

- Units: cdeg

## MNT_ANGMAX_TIL: Maximum tilt angle

Maximum physical tilt (pitch) angular position of the mount

- Range: -18000 17999

- Increment: 1

- Units: cdeg

## MNT_RC_IN_PAN: pan (yaw) RC input channel

0 for none, any other for the RC channel to be used to control pan (yaw) movements

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|5|RC5|
|6|RC6|
|7|RC7|
|8|RC8|
|9|RC9|
|10|RC10|
|11|RC11|
|12|RC12|

## MNT_ANGMIN_PAN: Minimum pan angle

Minimum physical pan (yaw) angular position of mount.

- Range: -18000 17999

- Increment: 1

- Units: cdeg

## MNT_ANGMAX_PAN: Maximum pan angle

Maximum physical pan (yaw) angular position of the mount

- Range: -18000 17999

- Increment: 1

- Units: cdeg

## MNT_JSTICK_SPD: mount joystick speed

0 for position control, small for low speeds, 100 for max speed. A good general value is 10 which gives a movement speed of 3 degrees per second.

- Range: 0 100

- Increment: 1

## MNT_LEAD_RLL: Roll stabilization lead time

Causes the servo angle output to lead the current angle of the vehicle by some amount of time based on current angular rate, compensating for servo delay. Increase until the servo is responsive but doesn't overshoot. Does nothing with pan stabilization enabled.

- Range: 0.0 0.2

- Increment: .005

- Units: s

## MNT_LEAD_PTCH: Pitch stabilization lead time

Causes the servo angle output to lead the current angle of the vehicle by some amount of time based on current angular rate. Increase until the servo is responsive but doesn't overshoot. Does nothing with pan stabilization enabled.

- Range: 0.0 0.2

- Increment: .005

- Units: s

## MNT_TYPE: Mount Type

Mount Type (None, Servo or MAVLink)

|Value|Meaning|
|:---:|:---:|
|0|None|
| 1|Servo|
| 2|3DR Solo|
| 3|Alexmos Serial|
| 4|SToRM32 MAVLink|
| 5|SToRM32 Serial|

- RebootRequired: True

## MNT2_DEFLT_MODE: Mount default operating mode

Mount default operating mode on startup and after control is returned from autopilot

|Value|Meaning|
|:---:|:---:|
|0|Retracted|
|1|Neutral|
|2|MavLink Targeting|
|3|RC Targeting|
|4|GPS Point|

## MNT2_RETRACT_X: Mount2 roll angle when in retracted position

Mount2 roll angle when in retracted position

- Range: -180.00 179.99

- Increment: 1

- Units: deg

## MNT2_RETRACT_Y: Mount2 tilt/pitch angle when in retracted position

Mount2 tilt/pitch angle when in retracted position

- Range: -180.00 179.99

- Increment: 1

- Units: deg

## MNT2_RETRACT_Z: Mount2 yaw/pan angle when in retracted position

Mount2 yaw/pan angle when in retracted position

- Range: -180.00 179.99

- Increment: 1

- Units: deg

## MNT2_NEUTRAL_X: Mount2 roll angle when in neutral position

Mount2 roll angle when in neutral position

- Range: -180.00 179.99

- Increment: 1

- Units: deg

## MNT2_NEUTRAL_Y: Mount2 tilt/pitch angle when in neutral position

Mount2 tilt/pitch angle when in neutral position

- Range: -180.00 179.99

- Increment: 1

- Units: deg

## MNT2_NEUTRAL_Z: Mount2 pan/yaw angle when in neutral position

Mount2 pan/yaw angle when in neutral position

- Range: -180.00 179.99

- Increment: 1

- Units: deg

## MNT2_STAB_ROLL: Stabilize Mount2's roll angle

enable roll stabilisation relative to Earth

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## MNT2_STAB_TILT: Stabilize Mount2's pitch/tilt angle

enable tilt/pitch stabilisation relative to Earth

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## MNT2_STAB_PAN: Stabilize mount2 pan/yaw angle

enable pan/yaw stabilisation relative to Earth

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## MNT2_RC_IN_ROLL: Mount2's roll RC input channel

0 for none, any other for the RC channel to be used to control roll movements

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|5|RC5|
|6|RC6|
|7|RC7|
|8|RC8|
|9|RC9|
|10|RC10|
|11|RC11|
|12|RC12|

## MNT2_ANGMIN_ROL: Mount2's minimum roll angle

Mount2's minimum physical roll angular position

- Range: -18000 17999

- Increment: 1

- Units: cdeg

## MNT2_ANGMAX_ROL: Mount2's maximum roll angle

Mount2's maximum physical roll angular position

- Range: -18000 17999

- Increment: 1

- Units: cdeg

## MNT2_RC_IN_TILT: Mount2's tilt (pitch) RC input channel

0 for none, any other for the RC channel to be used to control tilt (pitch) movements

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|5|RC5|
|6|RC6|
|7|RC7|
|8|RC8|
|9|RC9|
|10|RC10|
|11|RC11|
|12|RC12|

## MNT2_ANGMIN_TIL: Mount2's minimum tilt angle

Mount2's minimum physical tilt (pitch) angular position

- Range: -18000 17999

- Increment: 1

- Units: cdeg

## MNT2_ANGMAX_TIL: Mount2's maximum tilt angle

Mount2's maximum physical tilt (pitch) angular position

- Range: -18000 17999

- Increment: 1

- Units: cdeg

## MNT2_RC_IN_PAN: Mount2's pan (yaw) RC input channel

0 for none, any other for the RC channel to be used to control pan (yaw) movements

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|5|RC5|
|6|RC6|
|7|RC7|
|8|RC8|
|9|RC9|
|10|RC10|
|11|RC11|
|12|RC12|

## MNT2_ANGMIN_PAN: Mount2's minimum pan angle

Mount2's minimum physical pan (yaw) angular position

- Range: -18000 17999

- Increment: 1

- Units: cdeg

## MNT2_ANGMAX_PAN: Mount2's maximum pan angle

MOunt2's maximum physical pan (yaw) angular position

- Range: -18000 17999

- Increment: 1

- Units: cdeg

## MNT2_LEAD_RLL: Mount2's Roll stabilization lead time

Causes the servo angle output to lead the current angle of the vehicle by some amount of time based on current angular rate, compensating for servo delay. Increase until the servo is responsive but doesn't overshoot. Does nothing with pan stabilization enabled.

- Range: 0.0 0.2

- Increment: .005

- Units: s

## MNT2_LEAD_PTCH: Mount2's Pitch stabilization lead time

Causes the servo angle output to lead the current angle of the vehicle by some amount of time based on current angular rate. Increase until the servo is responsive but doesn't overshoot. Does nothing with pan stabilization enabled.

- Range: 0.0 0.2

- Increment: .005

- Units: s

## MNT2_TYPE: Mount2 Type

Mount Type (None, Servo or MAVLink)

|Value|Meaning|
|:---:|:---:|
|0|None|
| 1|Servo|
| 2|3DR Solo|
| 3|Alexmos Serial|
| 4|SToRM32 MAVLink|
| 5|SToRM32 Serial|

# MOT Parameters

## MOT_YAW_HEADROOM: Matrix Yaw Min

*Note: This parameter is for advanced users*

Yaw control is given at least this pwm in microseconds range

- Range: 0 500

- Units: PWM

## MOT_THST_EXPO: Thrust Curve Expo

*Note: This parameter is for advanced users*

Motor thrust curve exponent (from 0 for linear to 1.0 for second order curve)

- Range: 0.25 0.8

## MOT_SPIN_MAX: Motor Spin maximum

*Note: This parameter is for advanced users*

Point at which the thrust saturates expressed as a number from 0 to 1 in the entire output range

- Values: 0.9:Low, 0.95:Default, 1.0:High

## MOT_BAT_VOLT_MAX: Battery voltage compensation maximum voltage

*Note: This parameter is for advanced users*

Battery voltage compensation maximum voltage (voltage above this will have no additional scaling effect on thrust).  Recommend 4.4 * cell count, 0 = Disabled

- Range: 6 35

- Units: V

## MOT_BAT_VOLT_MIN: Battery voltage compensation minimum voltage

*Note: This parameter is for advanced users*

Battery voltage compensation minimum voltage (voltage below this will have no additional scaling effect on thrust).  Recommend 3.5 * cell count, 0 = Disabled

- Range: 6 35

- Units: V

## MOT_BAT_CURR_MAX: Motor Current Max

*Note: This parameter is for advanced users*

Maximum current over which maximum throttle is limited (0 = Disabled)

- Range: 0 200

- Units: A

## MOT_PWM_TYPE: Output PWM type

*Note: This parameter is for advanced users*

This selects the output PWM type, allowing for normal PWM continuous output, OneShot, brushed or DShot motor output

|Value|Meaning|
|:---:|:---:|
|0|Normal|
|1|OneShot|
|2|OneShot125|
|3|Brushed|
|4|DShot150|
|5|DShot300|
|6|DShot600|
|7|DShot1200|

- RebootRequired: True

## MOT_PWM_MIN: PWM output miniumum

*Note: This parameter is for advanced users*

This sets the min PWM output value in microseconds that will ever be output to the motors, 0 = use input RC3_MIN

- Range: 0 2000

- Units: PWM

## MOT_PWM_MAX: PWM output maximum

*Note: This parameter is for advanced users*

This sets the max PWM value in microseconds that will ever be output to the motors, 0 = use input RC3_MAX

- Range: 0 2000

- Units: PWM

## MOT_SPIN_MIN: Motor Spin minimum

*Note: This parameter is for advanced users*

Point at which the thrust starts expressed as a number from 0 to 1 in the entire output range.  Should be higher than MOT_SPIN_ARM.

- Values: 0.0:Low, 0.15:Default, 0.3:High

## MOT_SPIN_ARM: Motor Spin armed

*Note: This parameter is for advanced users*

Point at which the motors start to spin expressed as a number from 0 to 1 in the entire output range.  Should be lower than MOT_SPIN_MIN.

- Values: 0.0:Low, 0.1:Default, 0.2:High

## MOT_BAT_CURR_TC: Motor Current Max Time Constant

*Note: This parameter is for advanced users*

Time constant used to limit the maximum current

- Range: 0 10

- Units: s

## MOT_THST_HOVER: Thrust Hover Value

*Note: This parameter is for advanced users*

Motor thrust needed to hover expressed as a number from 0 to 1

- Range: 0.2 0.8

## MOT_HOVER_LEARN: Hover Value Learning

*Note: This parameter is for advanced users*

Enable/Disable automatic learning of hover throttle

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
| 1|Learn|
| 2|LearnAndSave|

## MOT_SAFE_DISARM: Motor PWM output disabled when disarmed

*Note: This parameter is for advanced users*

Disables motor PWM output when disarmed

|Value|Meaning|
|:---:|:---:|
|0|PWM enabled while disarmed|
| 1|PWM disabled while disarmed|

## MOT_YAW_SV_ANGLE: Yaw Servo Max Lean Angle

Yaw servo's maximum lean angle

- Range: 5 80

- Increment: 1

- Units: deg

## MOT_SPOOL_TIME: Spool up time

*Note: This parameter is for advanced users*

Time in seconds to spool up the motors from zero to min throttle. 

- Range: 0 2

- Increment: 0.1

- Units: s

## MOT_BOOST_SCALE: Motor boost scale

*Note: This parameter is for advanced users*

This is a scaling factor for vehicles with a vertical booster motor used for extra lift. It is used with electric multicopters that have an internal combusion booster motor for longer endurance. The output to the BoostThrottle servo function is set to the current motor thottle times this scaling factor. A higher scaling factor will put more of the load on the booster motor. A value of 1 will set the BoostThrottle equal to the main throttle.

- Range: 0 5

- Increment: 0.1

## MOT_BAT_IDX: Battery compensation index

*Note: This parameter is for advanced users*

Which battery monitor should be used for doing compensation

|Value|Meaning|
|:---:|:---:|
|0|First battery|
| 1|Second battery|

# NTF Parameters

## NTF_LED_BRIGHT: LED Brightness

*Note: This parameter is for advanced users*

Select the RGB LED brightness level. When USB is connected brightness will never be higher than low regardless of the setting.

|Value|Meaning|
|:---:|:---:|
|0|Off|
|1|Low|
|2|Medium|
|3|High|

## NTF_BUZZ_ENABLE: Buzzer enable

*Note: This parameter is for advanced users*

Enable or disable the buzzer. Only for Linux and PX4 based boards.

|Value|Meaning|
|:---:|:---:|
|0|Disable|
|1|Enable|

## NTF_LED_OVERRIDE: Setup for MAVLink LED override

*Note: This parameter is for advanced users*

This sets up the board RGB LED for override by MAVLink. Normal notify LED control is disabled

|Value|Meaning|
|:---:|:---:|
|0|Disable|
|1|Enable|

## NTF_DISPLAY_TYPE: Type of on-board I2C display

*Note: This parameter is for advanced users*

This sets up the type of on-board I2C display. Disabled by default.

|Value|Meaning|
|:---:|:---:|
|0|Disable|
|1|ssd1306|
|2|sh1106|

## NTF_OREO_THEME: OreoLED Theme

*Note: This parameter is for advanced users*

Enable/Disable Solo Oreo LED driver, 0 to disable, 1 for Aircraft theme, 2 for Rover theme

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Aircraft|
|2|Rover|

## NTF_BUZZ_PIN: Buzzer pin

*Note: This parameter is for advanced users*

Enables to connect active buzzer to arbitrary pin. Requires 3-pin buzzer or additional MOSFET!

|Value|Meaning|
|:---:|:---:|
|0|Disabled|

## NTF_LED_TYPES: LED Driver Types

*Note: This parameter is for advanced users*

Controls what types of LEDs will be enabled

- Bitmask: 0:Build in LED, 1:Internal ToshibaLED, 2:External ToshibaLED, 3:External PCA9685, 4:Oreo LED, 5:UAVCAN, 6:NCP5623 External, 7:NCP5623 Internal

# OSD Parameters

## OSD_TYPE: OSD type

OSD type

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|MAX7456|

- RebootRequired: True

## OSD_CHAN: Screen switch transmitter channel

This sets the channel used to switch different OSD screens.

|Value|Meaning|
|:---:|:---:|
|0|Disable|
|5|Chan5|
|6|Chan6|
|7|Chan7|
|8|Chan8|
|9|Chan9|
|10|Chan10|
|11|Chan11|
|12|Chan12|
|13|Chan13|
|14|Chan14|
|15|Chan15|
|16|Chan16|

## OSD_OPTIONS: OSD Options

This sets options that change the display

- Bitmask: 0:UseDecimalPack, 1:InvertedWindPointer, 2:InvertedAHRoll

## OSD_FONT: OSD Font

This sets which OSD font to use. It is an integer from 0 to the number of fonts available

- RebootRequired: True

## OSD_V_OFFSET: OSD vertical offset

Sets vertical offset of the osd inside image

- Range: 0 31

- RebootRequired: True

## OSD_H_OFFSET: OSD horizontal offset

Sets horizontal offset of the osd inside image

- Range: 0 63

- RebootRequired: True

## OSD_W_RSSI: RSSI warn level (in %)

Set level at which RSSI item will flash

- Range: 0 99

## OSD_W_NSAT: NSAT warn level

Set level at which NSAT item will flash

- Range: 1 30

## OSD_W_BATVOLT: BAT_VOLT warn level

Set level at which BAT_VOLT item will flash

- Range: 0 100

## OSD_UNITS: Display Units

Sets the units to use in displaying items

|Value|Meaning|
|:---:|:---:|
|0|Metric|
|1|Imperial|
|2|SI|
|3|Aviation|

## OSD_MSG_TIME: Message display duration in seconds

Sets message duration seconds

- Range: 1 20

# OSD1 Parameters

## OSD1_ENABLE: Enable screen

Enable this screen

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD1_CHAN_MIN: Transmitter switch screen minimum pwm

This sets the PWM lower limit for this screen

- Range: 900 2100

## OSD1_CHAN_MAX: Transmitter switch screen maximum pwm

This sets the PWM upper limit for this screen

- Range: 900 2100

# OSD1ALTITUDE Parameters

## OSD1_ALTITUDE_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD1_ALTITUDE_X: X position

Horizontal position on screen

- Range: 0 29

## OSD1_ALTITUDE_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD1BATUSED Parameters

## OSD1_BATUSED_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD1_BATUSED_X: X position

Horizontal position on screen

- Range: 0 29

## OSD1_BATUSED_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD1BATVOLT Parameters

## OSD1_BATVOLT_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD1_BATVOLT_X: X position

Horizontal position on screen

- Range: 0 29

## OSD1_BATVOLT_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD1BLHAMPS Parameters

## OSD1_BLHAMPS_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD1_BLHAMPS_X: X position

Horizontal position on screen

- Range: 0 29

## OSD1_BLHAMPS_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD1BLHRPM Parameters

## OSD1_BLHRPM_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD1_BLHRPM_X: X position

Horizontal position on screen

- Range: 0 29

## OSD1_BLHRPM_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD1BLHTEMP Parameters

## OSD1_BLHTEMP_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD1_BLHTEMP_X: X position

Horizontal position on screen

- Range: 0 29

## OSD1_BLHTEMP_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD1CURRENT Parameters

## OSD1_CURRENT_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD1_CURRENT_X: X position

Horizontal position on screen

- Range: 0 29

## OSD1_CURRENT_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD1FLTMODE Parameters

## OSD1_FLTMODE_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD1_FLTMODE_X: X position

Horizontal position on screen

- Range: 0 29

## OSD1_FLTMODE_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD1GPSLAT Parameters

## OSD1_GPSLAT_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD1_GPSLAT_X: X position

Horizontal position on screen

- Range: 0 29

## OSD1_GPSLAT_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD1GPSLONG Parameters

## OSD1_GPSLONG_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD1_GPSLONG_X: X position

Horizontal position on screen

- Range: 0 29

## OSD1_GPSLONG_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD1GSPEED Parameters

## OSD1_GSPEED_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD1_GSPEED_X: X position

Horizontal position on screen

- Range: 0 29

## OSD1_GSPEED_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD1HOME Parameters

## OSD1_HOME_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD1_HOME_X: X position

Horizontal position on screen

- Range: 0 29

## OSD1_HOME_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD1HORIZON Parameters

## OSD1_HORIZON_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD1_HORIZON_X: X position

Horizontal position on screen

- Range: 0 29

## OSD1_HORIZON_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD1MESSAGE Parameters

## OSD1_MESSAGE_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD1_MESSAGE_X: X position

Horizontal position on screen

- Range: 0 29

## OSD1_MESSAGE_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD1PITCH Parameters

## OSD1_PITCH_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD1_PITCH_X: X position

Horizontal position on screen

- Range: 0 29

## OSD1_PITCH_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD1ROLL Parameters

## OSD1_ROLL_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD1_ROLL_X: X position

Horizontal position on screen

- Range: 0 29

## OSD1_ROLL_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD1RSSI Parameters

## OSD1_RSSI_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD1_RSSI_X: X position

Horizontal position on screen

- Range: 0 29

## OSD1_RSSI_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD1SATS Parameters

## OSD1_SATS_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD1_SATS_X: X position

Horizontal position on screen

- Range: 0 29

## OSD1_SATS_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD2 Parameters

## OSD2_ENABLE: Enable screen

Enable this screen

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD2_CHAN_MIN: Transmitter switch screen minimum pwm

This sets the PWM lower limit for this screen

- Range: 900 2100

## OSD2_CHAN_MAX: Transmitter switch screen maximum pwm

This sets the PWM upper limit for this screen

- Range: 900 2100

# OSD2ALTITUDE Parameters

## OSD2_ALTITUDE_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD2_ALTITUDE_X: X position

Horizontal position on screen

- Range: 0 29

## OSD2_ALTITUDE_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD2BATUSED Parameters

## OSD2_BATUSED_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD2_BATUSED_X: X position

Horizontal position on screen

- Range: 0 29

## OSD2_BATUSED_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD2BATVOLT Parameters

## OSD2_BATVOLT_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD2_BATVOLT_X: X position

Horizontal position on screen

- Range: 0 29

## OSD2_BATVOLT_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD2BLHAMPS Parameters

## OSD2_BLHAMPS_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD2_BLHAMPS_X: X position

Horizontal position on screen

- Range: 0 29

## OSD2_BLHAMPS_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD2BLHRPM Parameters

## OSD2_BLHRPM_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD2_BLHRPM_X: X position

Horizontal position on screen

- Range: 0 29

## OSD2_BLHRPM_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD2BLHTEMP Parameters

## OSD2_BLHTEMP_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD2_BLHTEMP_X: X position

Horizontal position on screen

- Range: 0 29

## OSD2_BLHTEMP_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD2CURRENT Parameters

## OSD2_CURRENT_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD2_CURRENT_X: X position

Horizontal position on screen

- Range: 0 29

## OSD2_CURRENT_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD2FLTMODE Parameters

## OSD2_FLTMODE_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD2_FLTMODE_X: X position

Horizontal position on screen

- Range: 0 29

## OSD2_FLTMODE_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD2GPSLAT Parameters

## OSD2_GPSLAT_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD2_GPSLAT_X: X position

Horizontal position on screen

- Range: 0 29

## OSD2_GPSLAT_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD2GPSLONG Parameters

## OSD2_GPSLONG_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD2_GPSLONG_X: X position

Horizontal position on screen

- Range: 0 29

## OSD2_GPSLONG_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD2GSPEED Parameters

## OSD2_GSPEED_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD2_GSPEED_X: X position

Horizontal position on screen

- Range: 0 29

## OSD2_GSPEED_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD2HOME Parameters

## OSD2_HOME_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD2_HOME_X: X position

Horizontal position on screen

- Range: 0 29

## OSD2_HOME_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD2HORIZON Parameters

## OSD2_HORIZON_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD2_HORIZON_X: X position

Horizontal position on screen

- Range: 0 29

## OSD2_HORIZON_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD2MESSAGE Parameters

## OSD2_MESSAGE_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD2_MESSAGE_X: X position

Horizontal position on screen

- Range: 0 29

## OSD2_MESSAGE_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD2PITCH Parameters

## OSD2_PITCH_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD2_PITCH_X: X position

Horizontal position on screen

- Range: 0 29

## OSD2_PITCH_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD2ROLL Parameters

## OSD2_ROLL_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD2_ROLL_X: X position

Horizontal position on screen

- Range: 0 29

## OSD2_ROLL_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD2RSSI Parameters

## OSD2_RSSI_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD2_RSSI_X: X position

Horizontal position on screen

- Range: 0 29

## OSD2_RSSI_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD2SATS Parameters

## OSD2_SATS_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD2_SATS_X: X position

Horizontal position on screen

- Range: 0 29

## OSD2_SATS_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD3 Parameters

## OSD3_ENABLE: Enable screen

Enable this screen

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD3_CHAN_MIN: Transmitter switch screen minimum pwm

This sets the PWM lower limit for this screen

- Range: 900 2100

## OSD3_CHAN_MAX: Transmitter switch screen maximum pwm

This sets the PWM upper limit for this screen

- Range: 900 2100

# OSD3ALTITUDE Parameters

## OSD3_ALTITUDE_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD3_ALTITUDE_X: X position

Horizontal position on screen

- Range: 0 29

## OSD3_ALTITUDE_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD3BATUSED Parameters

## OSD3_BATUSED_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD3_BATUSED_X: X position

Horizontal position on screen

- Range: 0 29

## OSD3_BATUSED_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD3BATVOLT Parameters

## OSD3_BATVOLT_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD3_BATVOLT_X: X position

Horizontal position on screen

- Range: 0 29

## OSD3_BATVOLT_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD3BLHAMPS Parameters

## OSD3_BLHAMPS_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD3_BLHAMPS_X: X position

Horizontal position on screen

- Range: 0 29

## OSD3_BLHAMPS_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD3BLHRPM Parameters

## OSD3_BLHRPM_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD3_BLHRPM_X: X position

Horizontal position on screen

- Range: 0 29

## OSD3_BLHRPM_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD3BLHTEMP Parameters

## OSD3_BLHTEMP_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD3_BLHTEMP_X: X position

Horizontal position on screen

- Range: 0 29

## OSD3_BLHTEMP_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD3CURRENT Parameters

## OSD3_CURRENT_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD3_CURRENT_X: X position

Horizontal position on screen

- Range: 0 29

## OSD3_CURRENT_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD3FLTMODE Parameters

## OSD3_FLTMODE_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD3_FLTMODE_X: X position

Horizontal position on screen

- Range: 0 29

## OSD3_FLTMODE_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD3GPSLAT Parameters

## OSD3_GPSLAT_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD3_GPSLAT_X: X position

Horizontal position on screen

- Range: 0 29

## OSD3_GPSLAT_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD3GPSLONG Parameters

## OSD3_GPSLONG_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD3_GPSLONG_X: X position

Horizontal position on screen

- Range: 0 29

## OSD3_GPSLONG_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD3GSPEED Parameters

## OSD3_GSPEED_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD3_GSPEED_X: X position

Horizontal position on screen

- Range: 0 29

## OSD3_GSPEED_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD3HOME Parameters

## OSD3_HOME_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD3_HOME_X: X position

Horizontal position on screen

- Range: 0 29

## OSD3_HOME_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD3HORIZON Parameters

## OSD3_HORIZON_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD3_HORIZON_X: X position

Horizontal position on screen

- Range: 0 29

## OSD3_HORIZON_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD3MESSAGE Parameters

## OSD3_MESSAGE_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD3_MESSAGE_X: X position

Horizontal position on screen

- Range: 0 29

## OSD3_MESSAGE_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD3PITCH Parameters

## OSD3_PITCH_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD3_PITCH_X: X position

Horizontal position on screen

- Range: 0 29

## OSD3_PITCH_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD3ROLL Parameters

## OSD3_ROLL_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD3_ROLL_X: X position

Horizontal position on screen

- Range: 0 29

## OSD3_ROLL_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD3RSSI Parameters

## OSD3_RSSI_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD3_RSSI_X: X position

Horizontal position on screen

- Range: 0 29

## OSD3_RSSI_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD3SATS Parameters

## OSD3_SATS_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD3_SATS_X: X position

Horizontal position on screen

- Range: 0 29

## OSD3_SATS_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD4 Parameters

## OSD4_ENABLE: Enable screen

Enable this screen

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD4_CHAN_MIN: Transmitter switch screen minimum pwm

This sets the PWM lower limit for this screen

- Range: 900 2100

## OSD4_CHAN_MAX: Transmitter switch screen maximum pwm

This sets the PWM upper limit for this screen

- Range: 900 2100

# OSD4ALTITUDE Parameters

## OSD4_ALTITUDE_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD4_ALTITUDE_X: X position

Horizontal position on screen

- Range: 0 29

## OSD4_ALTITUDE_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD4BATUSED Parameters

## OSD4_BATUSED_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD4_BATUSED_X: X position

Horizontal position on screen

- Range: 0 29

## OSD4_BATUSED_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD4BATVOLT Parameters

## OSD4_BATVOLT_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD4_BATVOLT_X: X position

Horizontal position on screen

- Range: 0 29

## OSD4_BATVOLT_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD4BLHAMPS Parameters

## OSD4_BLHAMPS_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD4_BLHAMPS_X: X position

Horizontal position on screen

- Range: 0 29

## OSD4_BLHAMPS_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD4BLHRPM Parameters

## OSD4_BLHRPM_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD4_BLHRPM_X: X position

Horizontal position on screen

- Range: 0 29

## OSD4_BLHRPM_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD4BLHTEMP Parameters

## OSD4_BLHTEMP_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD4_BLHTEMP_X: X position

Horizontal position on screen

- Range: 0 29

## OSD4_BLHTEMP_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD4CURRENT Parameters

## OSD4_CURRENT_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD4_CURRENT_X: X position

Horizontal position on screen

- Range: 0 29

## OSD4_CURRENT_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD4FLTMODE Parameters

## OSD4_FLTMODE_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD4_FLTMODE_X: X position

Horizontal position on screen

- Range: 0 29

## OSD4_FLTMODE_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD4GPSLAT Parameters

## OSD4_GPSLAT_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD4_GPSLAT_X: X position

Horizontal position on screen

- Range: 0 29

## OSD4_GPSLAT_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD4GPSLONG Parameters

## OSD4_GPSLONG_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD4_GPSLONG_X: X position

Horizontal position on screen

- Range: 0 29

## OSD4_GPSLONG_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD4GSPEED Parameters

## OSD4_GSPEED_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD4_GSPEED_X: X position

Horizontal position on screen

- Range: 0 29

## OSD4_GSPEED_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD4HOME Parameters

## OSD4_HOME_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD4_HOME_X: X position

Horizontal position on screen

- Range: 0 29

## OSD4_HOME_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD4HORIZON Parameters

## OSD4_HORIZON_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD4_HORIZON_X: X position

Horizontal position on screen

- Range: 0 29

## OSD4_HORIZON_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD4MESSAGE Parameters

## OSD4_MESSAGE_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD4_MESSAGE_X: X position

Horizontal position on screen

- Range: 0 29

## OSD4_MESSAGE_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD4PITCH Parameters

## OSD4_PITCH_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD4_PITCH_X: X position

Horizontal position on screen

- Range: 0 29

## OSD4_PITCH_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD4ROLL Parameters

## OSD4_ROLL_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD4_ROLL_X: X position

Horizontal position on screen

- Range: 0 29

## OSD4_ROLL_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD4RSSI Parameters

## OSD4_RSSI_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD4_RSSI_X: X position

Horizontal position on screen

- Range: 0 29

## OSD4_RSSI_Y: Y position

Vertical position on screen

- Range: 0 15

# OSD4SATS Parameters

## OSD4_SATS_EN: Enable

Enable setting

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## OSD4_SATS_X: X position

Horizontal position on screen

- Range: 0 29

## OSD4_SATS_Y: Y position

Vertical position on screen

- Range: 0 15

# PLND Parameters

## PLND_ENABLED: Precision Land enabled/disabled and behaviour

*Note: This parameter is for advanced users*

Precision Land enabled/disabled and behaviour

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
| 1|Enabled Always Land|
| 2|Enabled Strict|

## PLND_TYPE: Precision Land Type

*Note: This parameter is for advanced users*

Precision Land Type

|Value|Meaning|
|:---:|:---:|
|0|None|
| 1|CompanionComputer|
| 2|IRLock|
| 3|SITL_Gazebo|
| 4|SITL|

## PLND_YAW_ALIGN: Sensor yaw alignment

*Note: This parameter is for advanced users*

Yaw angle from body x-axis to sensor x-axis.

- Range: 0 360

- Increment: 1

- Units: cdeg

## PLND_LAND_OFS_X: Land offset forward

*Note: This parameter is for advanced users*

Desired landing position of the camera forward of the target in vehicle body frame

- Range: -20 20

- Increment: 1

- Units: cm

## PLND_LAND_OFS_Y: Land offset right

*Note: This parameter is for advanced users*

desired landing position of the camera right of the target in vehicle body frame

- Range: -20 20

- Increment: 1

- Units: cm

## PLND_EST_TYPE: Precision Land Estimator Type

*Note: This parameter is for advanced users*

Specifies the estimation method to be used

|Value|Meaning|
|:---:|:---:|
|0|RawSensor|
| 1|KalmanFilter|

## PLND_ACC_P_NSE: Kalman Filter Accelerometer Noise

Kalman Filter Accelerometer Noise, higher values weight the input from the camera more, accels less

- Range: 0.5 5

## PLND_CAM_POS_X: Camera X position offset

*Note: This parameter is for advanced users*

X position of the camera in body frame. Positive X is forward of the origin.

- Units: m

## PLND_CAM_POS_Y: Camera Y position offset

*Note: This parameter is for advanced users*

Y position of the camera in body frame. Positive Y is to the right of the origin.

- Units: m

## PLND_CAM_POS_Z: Camera Z position offset

*Note: This parameter is for advanced users*

Z position of the camera in body frame. Positive Z is down from the origin.

- Units: m

## PLND_BUS: Sensor Bus

*Note: This parameter is for advanced users*

Precland sensor bus for I2C sensors.

|Value|Meaning|
|:---:|:---:|
|-1|DefaultBus|
|0|InternalI2C|
|1|ExternalI2C|

# PRX Parameters

## PRX_TYPE: Proximity type

What type of proximity sensor is connected

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|LightWareSF40C|
|2|MAVLink|
|3|TeraRangerTower|
|4|RangeFinder|
|5|RPLidarA2|
|6|TeraRangerTowerEvo|

- RebootRequired: True

## PRX_ORIENT: Proximity sensor orientation

Proximity sensor orientation

|Value|Meaning|
|:---:|:---:|
|0|Default|
|1|Upside Down|

## PRX_YAW_CORR: Proximity sensor yaw correction

Proximity sensor yaw correction

- Range: -180 180

- Units: deg

## PRX_IGN_ANG1: Proximity sensor ignore angle 1

Proximity sensor ignore angle 1

- Range: 0 360

- Units: deg

## PRX_IGN_WID1: Proximity sensor ignore width 1

Proximity sensor ignore width 1

- Range: 0 45

- Units: deg

## PRX_IGN_ANG2: Proximity sensor ignore angle 2

Proximity sensor ignore angle 2

- Range: 0 360

- Units: deg

## PRX_IGN_WID2: Proximity sensor ignore width 2

Proximity sensor ignore width 2

- Range: 0 45

- Units: deg

## PRX_IGN_ANG3: Proximity sensor ignore angle 3

Proximity sensor ignore angle 3

- Range: 0 360

- Units: deg

## PRX_IGN_WID3: Proximity sensor ignore width 3

Proximity sensor ignore width 3

- Range: 0 45

- Units: deg

## PRX_IGN_ANG4: Proximity sensor ignore angle 4

Proximity sensor ignore angle 4

- Range: 0 360

- Units: deg

## PRX_IGN_WID4: Proximity sensor ignore width 4

Proximity sensor ignore width 4

- Range: 0 45

- Units: deg

## PRX_IGN_ANG5: Proximity sensor ignore angle 5

Proximity sensor ignore angle 5

- Range: 0 360

- Units: deg

## PRX_IGN_WID5: Proximity sensor ignore width 5

Proximity sensor ignore width 5

- Range: 0 45

- Units: deg

## PRX_IGN_ANG6: Proximity sensor ignore angle 6

Proximity sensor ignore angle 6

- Range: 0 360

- Units: deg

## PRX_IGN_WID6: Proximity sensor ignore width 6

Proximity sensor ignore width 6

- Range: 0 45

- Units: deg

## PRX2_TYPE: Second Proximity type

*Note: This parameter is for advanced users*

What type of proximity sensor is connected

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|LightWareSF40C|
|2|MAVLink|
|3|TeraRangerTower|
|4|RangeFinder|
|5|RPLidarA2|
|6|TeraRangerTowerEvo|

- RebootRequired: True

## PRX2_ORIENT: Second Proximity sensor orientation

Second Proximity sensor orientation

|Value|Meaning|
|:---:|:---:|
|0|Default|
|1|Upside Down|

## PRX2_YAW_CORR: Second Proximity sensor yaw correction

Second Proximity sensor yaw correction

- Range: -180 180

- Units: deg

# PSC Parameters

## PSC_ACC_XY_FILT: XY Acceleration filter cutoff frequency

*Note: This parameter is for advanced users*

Lower values will slow the response of the navigation controller and reduce twitchiness

- Range: 0.5 5

- Increment: 0.1

- Units: Hz

## PSC_POSZ_P: Position (vertical) controller P gain

Position (vertical) controller P gain.  Converts the difference between the desired altitude and actual altitude into a climb or descent rate which is passed to the throttle rate controller

- Range: 1.000 3.000

## PSC_VELZ_P: Velocity (vertical) controller P gain

Velocity (vertical) controller P gain.  Converts the difference between desired vertical speed and actual speed into a desired acceleration that is passed to the throttle acceleration controller

- Range: 1.000 8.000

## PSC_ACCZ_P: Acceleration (vertical) controller P gain

Acceleration (vertical) controller P gain.  Converts the difference between desired vertical acceleration and actual acceleration into a motor output

- Range: 0.500 1.500

- Increment: 0.05

## PSC_ACCZ_I: Acceleration (vertical) controller I gain

Acceleration (vertical) controller I gain.  Corrects long-term difference in desired vertical acceleration and actual acceleration

- Range: 0.000 3.000

## PSC_ACCZ_IMAX: Acceleration (vertical) controller I gain maximum

Acceleration (vertical) controller I gain maximum.  Constrains the maximum pwm that the I term will generate

- Range: 0 1000

- Units: d%

## PSC_ACCZ_D: Acceleration (vertical) controller D gain

Acceleration (vertical) controller D gain.  Compensates for short-term change in desired vertical acceleration vs actual acceleration

- Range: 0.000 0.400

## PSC_ACCZ_FILT: Acceleration (vertical) controller filter

Filter applied to acceleration to reduce noise.  Lower values reduce noise but add delay.

- Range: 1.000 100.000

- Units: Hz

## PSC_POSXY_P: Position (horizonal) controller P gain

Position controller P gain.  Converts the distance (in the latitude direction) to the target location into a desired speed which is then passed to the loiter latitude rate controller

- Range: 0.500 2.000

## PSC_VELXY_P: Velocity (horizontal) P gain

*Note: This parameter is for advanced users*

Velocity (horizontal) P gain.  Converts the difference between desired velocity to a target acceleration

- Range: 0.1 6.0

- Increment: 0.1

## PSC_VELXY_I: Velocity (horizontal) I gain

*Note: This parameter is for advanced users*

Velocity (horizontal) I gain.  Corrects long-term difference in desired velocity to a target acceleration

- Range: 0.02 1.00

- Increment: 0.01

## PSC_VELXY_D: Velocity (horizontal) D gain

*Note: This parameter is for advanced users*

Velocity (horizontal) D gain.  Corrects short-term changes in velocity

- Range: 0.00 1.00

- Increment: 0.001

## PSC_VELXY_IMAX: Velocity (horizontal) integrator maximum

*Note: This parameter is for advanced users*

Velocity (horizontal) integrator maximum.  Constrains the target acceleration that the I gain will output

- Range: 0 4500

- Increment: 10

- Units: cm/s/s

## PSC_VELXY_FILT: Velocity (horizontal) input filter

*Note: This parameter is for advanced users*

Velocity (horizontal) input filter.  This filter (in hz) is applied to the input for P and I terms

- Range: 0 100

- Units: Hz

## PSC_VELXY_D_FILT: Velocity (horizontal) input filter

*Note: This parameter is for advanced users*

Velocity (horizontal) input filter.  This filter (in hz) is applied to the input for P and I terms

- Range: 0 100

- Units: Hz

## PSC_ANGLE_MAX: Position Control Angle Max

*Note: This parameter is for advanced users*

Maximum lean angle autopilot can request.  Set to zero to use ANGLE_MAX parameter value

- Range: 0 45

- Increment: 1

- Units: deg

# RALLY Parameters

## RALLY_TOTAL: Rally Total

*Note: This parameter is for advanced users*

Number of rally points currently loaded

## RALLY_LIMIT_KM: Rally Limit

*Note: This parameter is for advanced users*

Maximum distance to rally point. If the closest rally point is more than this number of kilometers from the current position and the home location is closer than any of the rally points from the current position then do RTL to home rather than to the closest rally point. This prevents a leftover rally point from a different airfield being used accidentally. If this is set to 0 then the closest rally point is always used.

- Increment: 0.1

- Units: km

## RALLY_INCL_HOME: Rally Include Home

Controls if Home is included as a Rally point (i.e. as a safe landing place) for RTL

|Value|Meaning|
|:---:|:---:|
|0|DoNotIncludeHome|
|1|IncludeHome|

# RC Parameters

## RC_OVERRIDE_TIME: RC override timeout

*Note: This parameter is for advanced users*

Timeout after which RC overrides will no longer be used, and RC input will resume, 0 will disable RC overrides, -1 will never timeout, and continue using overrides until they are disabled

- Range: 0.0 120.0

- Units: s

# RCn Parameters

## RCn_MIN: RC min PWM

*Note: This parameter is for advanced users*

RC minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.

- Range: 800 2200

- Increment: 1

- Units: PWM

## RCn_TRIM: RC trim PWM

*Note: This parameter is for advanced users*

RC trim (neutral) PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.

- Range: 800 2200

- Increment: 1

- Units: PWM

## RCn_MAX: RC max PWM

*Note: This parameter is for advanced users*

RC maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.

- Range: 800 2200

- Increment: 1

- Units: PWM

## RCn_REVERSED: RC reversed

*Note: This parameter is for advanced users*

Reverse channel input. Set to 0 for normal operation. Set to 1 to reverse this input channel.

|Value|Meaning|
|:---:|:---:|
|0|Normal|
|1|Reversed|

## RCn_DZ: RC dead-zone

*Note: This parameter is for advanced users*

PWM dead zone in microseconds around trim or bottom

- Range: 0 200

- Units: PWM

# RCMAP Parameters

## RCMAP_ROLL: Roll channel

*Note: This parameter is for advanced users*

Roll channel number. This is useful when you have a RC transmitter that can't change the channel order easily. Roll is normally on channel 1, but you can move it to any channel with this parameter.  Reboot is required for changes to take effect.

- Range: 1 8

- Increment: 1

- RebootRequired: True

## RCMAP_PITCH: Pitch channel

*Note: This parameter is for advanced users*

Pitch channel number. This is useful when you have a RC transmitter that can't change the channel order easily. Pitch is normally on channel 2, but you can move it to any channel with this parameter.  Reboot is required for changes to take effect.

- Range: 1 8

- Increment: 1

- RebootRequired: True

## RCMAP_THROTTLE: Throttle channel

*Note: This parameter is for advanced users*

Throttle channel number. This is useful when you have a RC transmitter that can't change the channel order easily. Throttle is normally on channel 3, but you can move it to any channel with this parameter. Warning APM 2.X: Changing the throttle channel could produce unexpected fail-safe results if connection between receiver and on-board PPM Encoder is lost. Disabling on-board PPM Encoder is recommended.  Reboot is required for changes to take effect.

- Range: 1 8

- Increment: 1

- RebootRequired: True

## RCMAP_YAW: Yaw channel

*Note: This parameter is for advanced users*

Yaw channel number. This is useful when you have a RC transmitter that can't change the channel order easily. Yaw (also known as rudder) is normally on channel 4, but you can move it to any channel with this parameter.  Reboot is required for changes to take effect.

- Range: 1 8

- Increment: 1

- RebootRequired: True

## RCMAP_FORWARD: Forward channel

*Note: This parameter is for advanced users*

Forward channel number. This is useful when you have a RC transmitter that can't change the channel order easily. Forward is normally on channel 5, but you can move it to any channel with this parameter. Reboot is required for changes to take effect.

- Range: 1 8

- Increment: 1

- RebootRequired: True

## RCMAP_LATERAL: Lateral channel

*Note: This parameter is for advanced users*

Lateral channel number. This is useful when you have a RC transmitter that can't change the channel order easily. Lateral is normally on channel 6, but you can move it to any channel with this parameter. Reboot is required for changes to take effect.

- Range: 1 8

- Increment: 1

- RebootRequired: True

# RELAY Parameters

## RELAY_PIN: First Relay Pin

Digital pin number for first relay control. This is the pin used for camera control.

|Value|Meaning|
|:---:|:---:|
|-1|Disabled|
|13|APM2 A9 pin|
|47|APM1 relay|
|49|BB Blue GP0 pin 4|
|50|Pixhawk AUXOUT1|
|51|Pixhawk AUXOUT2|
|52|Pixhawk AUXOUT3|
|53|Pixhawk AUXOUT4|
|54|Pixhawk AUXOUT5|
|55|Pixhawk AUXOUT6|
|57|BB Blue GP0 pin 3|
|111|PX4 FMU Relay1|
|112|PX4 FMU Relay2|
|113|PX4IO Relay1/BB Blue GP0 pin 6|
|114|PX4IO Relay2|
|115|PX4IO ACC1|
|116|PX4IO ACC2/BB Blue GP0 pin 5|

## RELAY_PIN2: Second Relay Pin

Digital pin number for 2nd relay control.

|Value|Meaning|
|:---:|:---:|
|-1|Disabled|
|13|APM2 A9 pin|
|47|APM1 relay|
|49|BB Blue GP0 pin 4|
|50|Pixhawk AUXOUT1|
|51|Pixhawk AUXOUT2|
|52|Pixhawk AUXOUT3|
|53|Pixhawk AUXOUT4|
|54|Pixhawk AUXOUT5|
|55|Pixhawk AUXOUT6|
|57|BB Blue GP0 pin 3|
|111|PX4 FMU Relay1|
|112|PX4 FMU Relay2|
|113|PX4IO Relay1/BB Blue GP0 pin 6|
|114|PX4IO Relay2|
|115|PX4IO ACC1|
|116|PX4IO ACC2/BB Blue GP0 pin 5|

## RELAY_PIN3: Third Relay Pin

Digital pin number for 3rd relay control.

|Value|Meaning|
|:---:|:---:|
|-1|Disabled|
|13|APM2 A9 pin|
|47|APM1 relay|
|49|BB Blue GP0 pin 4|
|50|Pixhawk AUXOUT1|
|51|Pixhawk AUXOUT2|
|52|Pixhawk AUXOUT3|
|53|Pixhawk AUXOUT4|
|54|Pixhawk AUXOUT5|
|55|Pixhawk AUXOUT6|
|57|BB Blue GP0 pin 3|
|111|PX4 FMU Relay1|
|112|PX4 FMU Relay2|
|113|PX4IO Relay1/BB Blue GP0 pin 6|
|114|PX4IO Relay2|
|115|PX4IO ACC1|
|116|PX4IO ACC2/BB Blue GP0 pin 5|

## RELAY_PIN4: Fourth Relay Pin

Digital pin number for 4th relay control.

|Value|Meaning|
|:---:|:---:|
|-1|Disabled|
|13|APM2 A9 pin|
|47|APM1 relay|
|49|BB Blue GP0 pin 4|
|50|Pixhawk AUXOUT1|
|51|Pixhawk AUXOUT2|
|52|Pixhawk AUXOUT3|
|53|Pixhawk AUXOUT4|
|54|Pixhawk AUXOUT5|
|55|Pixhawk AUXOUT6|
|57|BB Blue GP0 pin 3|
|111|PX4 FMU Relay1|
|112|PX4 FMU Relay2|
|113|PX4IO Relay1/BB Blue GP0 pin 6|
|114|PX4IO Relay2|
|115|PX4IO ACC1|
|116|PX4IO ACC2/BB Blue GP0 pin 5|

## RELAY_DEFAULT: Default relay state

The state of the relay on boot.

|Value|Meaning|
|:---:|:---:|
|0|Off|
|1|On|
|2|NoChange|

# RNGFND Parameters

## RNGFND_TYPE: Rangefinder type

What type of rangefinder device that is connected

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|Analog|
|2|MaxbotixI2C|
|3|LidarLiteV2-I2C|
|5|PX4-PWM|
|6|BBB-PRU|
|7|LightWareI2C|
|8|LightWareSerial|
|9|Bebop|
|10|MAVLink|
|11|uLanding|
|12|LeddarOne|
|13|MaxbotixSerial|
|14|TeraRangerI2C|
|15|LidarLiteV3-I2C|
|16|VL53L0X|
|17|NMEA|
|18|WASP-LRF|
|19|BenewakeTF02|
|20|BenewakeTFmini|
|21|LidarLiteV3HP-I2C|
|25|BenewakeTFMiniPlus|

## RNGFND_PIN: Rangefinder pin

Analog pin that rangefinder is connected to. Set this to 0..9 for the APM2 analog pins. Set to 64 on an APM1 for the dedicated 'airspeed' port on the end of the board. Set to 11 on PX4 for the analog 'airspeed' port. Set to 15 on the Pixhawk for the analog 'airspeed' port.

|Value|Meaning|
|:---:|:---:|
|-1|Not Used|
| 0|APM2-A0|
| 1|APM2-A1|
| 2|APM2-A2|
| 3|APM2-A3|
| 4|APM2-A4|
| 5|APM2-A5|
| 6|APM2-A6|
| 7|APM2-A7|
| 8|APM2-A8|
| 9|APM2-A9|
| 11|PX4-airspeed port|
| 15|Pixhawk-airspeed port|
| 64|APM1-airspeed port|

## RNGFND_SCALING: Rangefinder scaling

Scaling factor between rangefinder reading and distance. For the linear and inverted functions this is in meters per volt. For the hyperbolic function the units are meterVolts.

- Increment: 0.001

- Units: m/V

## RNGFND_OFFSET: rangefinder offset

Offset in volts for zero distance for analog rangefinders. Offset added to distance in centimeters for PWM and I2C Lidars

- Increment: 0.001

- Units: V

## RNGFND_FUNCTION: Rangefinder function

Control over what function is used to calculate distance. For a linear function, the distance is (voltage-offset)*scaling. For a inverted function the distance is (offset-voltage)*scaling. For a hyperbolic function the distance is scaling/(voltage-offset). The functions return the distance in meters.

|Value|Meaning|
|:---:|:---:|
|0|Linear|
|1|Inverted|
|2|Hyperbolic|

## RNGFND_MIN_CM: Rangefinder minimum distance

Minimum distance in centimeters that rangefinder can reliably read

- Increment: 1

- Units: cm

## RNGFND_MAX_CM: Rangefinder maximum distance

Maximum distance in centimeters that rangefinder can reliably read

- Increment: 1

- Units: cm

## RNGFND_STOP_PIN: Rangefinder stop pin

Digital pin that enables/disables rangefinder measurement for an analog rangefinder. A value of -1 means no pin. If this is set, then the pin is set to 1 to enable the rangefinder and set to 0 to disable it. This can be used to ensure that multiple sonar rangefinders don't interfere with each other.

|Value|Meaning|
|:---:|:---:|
|-1|Not Used|
|50|Pixhawk AUXOUT1|
|51|Pixhawk AUXOUT2|
|52|Pixhawk AUXOUT3|
|53|Pixhawk AUXOUT4|
|54|Pixhawk AUXOUT5|
|55|Pixhawk AUXOUT6|
|111|PX4 FMU Relay1|
|112|PX4 FMU Relay2|
|113|PX4IO Relay1|
|114|PX4IO Relay2|
|115|PX4IO ACC1|
|116|PX4IO ACC2|

## RNGFND_SETTLE: Rangefinder settle time

The time in milliseconds that the rangefinder reading takes to settle. This is only used when a STOP_PIN is specified. It determines how long we have to wait for the rangefinder to give a reading after we set the STOP_PIN high. For a sonar rangefinder with a range of around 7m this would need to be around 50 milliseconds to allow for the sonar pulse to travel to the target and back again.

- Increment: 1

- Units: ms

## RNGFND_RMETRIC: Ratiometric

This parameter sets whether an analog rangefinder is ratiometric. Most analog rangefinders are ratiometric, meaning that their output voltage is influenced by the supply voltage. Some analog rangefinders (such as the SF/02) have their own internal voltage regulators so they are not ratiometric.

|Value|Meaning|
|:---:|:---:|
|0|No|
|1|Yes|

## RNGFND_PWRRNG: Powersave range

This parameter sets the estimated terrain distance in meters above which the sensor will be put into a power saving mode (if available). A value of zero means power saving is not enabled

- Range: 0 32767

- Units: m

## RNGFND_GNDCLEAR: Distance (in cm) from the range finder to the ground

This parameter sets the expected range measurement(in cm) that the range finder should return when the vehicle is on the ground.

- Range: 5 127

- Increment: 1

- Units: cm

## RNGFND_ADDR: Bus address of sensor

This sets the bus address of the sensor, where applicable. Used for the LightWare I2C sensor to allow for multiple sensors on different addresses. A value of 0 disables the sensor.

- Range: 0 127

- Increment: 1

## RNGFND_POS_X:  X position offset

*Note: This parameter is for advanced users*

X position of the first rangefinder in body frame. Positive X is forward of the origin. Use the zero range datum point if supplied.

- Units: m

## RNGFND_POS_Y: Y position offset

*Note: This parameter is for advanced users*

Y position of the first rangefinder in body frame. Positive Y is to the right of the origin. Use the zero range datum point if supplied.

- Units: m

## RNGFND_POS_Z: Z position offset

*Note: This parameter is for advanced users*

Z position of the first rangefinder in body frame. Positive Z is down from the origin. Use the zero range datum point if supplied.

- Units: m

## RNGFND_ORIENT: Rangefinder orientation

*Note: This parameter is for advanced users*

Orientation of rangefinder

|Value|Meaning|
|:---:|:---:|
|0|Forward|
| 1|Forward-Right|
| 2|Right|
| 3|Back-Right|
| 4|Back|
| 5|Back-Left|
| 6|Left|
| 7|Forward-Left|
| 24|Up|
| 25|Down|

## RNGFND2_TYPE: Second Rangefinder type

*Note: This parameter is for advanced users*

What type of rangefinder device that is connected

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|Analog|
|2|MaxbotixI2C|
|3|LidarLiteV2-I2C|
|5|PX4-PWM|
|6|BBB-PRU|
|7|LightWareI2C|
|8|LightWareSerial|
|9|Bebop|
|10|MAVLink|
|11|uLanding|
|12|LeddarOne|
|13|MaxbotixSerial|
|14|TeraRangerI2C|
|15|LidarLiteV3-I2C|
|16|VL53L0X|
|17|NMEA|
|18|WASP-LRF|
|19|BenewakeTF02|
|20|BenewakeTFmini|
|21|LidarLiteV3HP-I2C|
|25|BenewakeTFMiniPlus|

## RNGFND2_PIN: Rangefinder pin

*Note: This parameter is for advanced users*

Analog pin that rangefinder is connected to. Set this to 0..9 for the APM2 analog pins. Set to 64 on an APM1 for the dedicated 'airspeed' port on the end of the board. Set to 11 on PX4 for the analog 'airspeed' port. Set to 15 on the Pixhawk for the analog 'airspeed' port.

|Value|Meaning|
|:---:|:---:|
|-1|Not Used|
| 0|APM2-A0|
| 1|APM2-A1|
| 2|APM2-A2|
| 3|APM2-A3|
| 4|APM2-A4|
| 5|APM2-A5|
| 6|APM2-A6|
| 7|APM2-A7|
| 8|APM2-A8|
| 9|APM2-A9|
| 11|PX4-airspeed port|
| 15|Pixhawk-airspeed port|
| 64|APM1-airspeed port|

## RNGFND2_SCALING: Rangefinder scaling

*Note: This parameter is for advanced users*

Scaling factor between rangefinder reading and distance. For the linear and inverted functions this is in meters per volt. For the hyperbolic function the units are meterVolts.

- Increment: 0.001

- Units: m/V

## RNGFND2_OFFSET: rangefinder offset

*Note: This parameter is for advanced users*

Offset in volts for zero distance

- Increment: 0.001

- Units: V

## RNGFND2_FUNCTION: Rangefinder function

*Note: This parameter is for advanced users*

Control over what function is used to calculate distance. For a linear function, the distance is (voltage-offset)*scaling. For a inverted function the distance is (offset-voltage)*scaling. For a hyperbolic function the distance is scaling/(voltage-offset). The functions return the distance in meters.

|Value|Meaning|
|:---:|:---:|
|0|Linear|
|1|Inverted|
|2|Hyperbolic|

## RNGFND2_MIN_CM: Rangefinder minimum distance

*Note: This parameter is for advanced users*

Minimum distance in centimeters that rangefinder can reliably read

- Increment: 1

- Units: cm

## RNGFND2_MAX_CM: Rangefinder maximum distance

*Note: This parameter is for advanced users*

Maximum distance in centimeters that rangefinder can reliably read

- Increment: 1

- Units: cm

## RNGFND2_STOP_PIN: Rangefinder stop pin

*Note: This parameter is for advanced users*

Digital pin that enables/disables rangefinder measurement for an analog rangefinder. A value of -1 means no pin. If this is set, then the pin is set to 1 to enable the rangefinder and set to 0 to disable it. This can be used to ensure that multiple sonar rangefinders don't interfere with each other.

|Value|Meaning|
|:---:|:---:|
|-1|Not Used|
|50|Pixhawk AUXOUT1|
|51|Pixhawk AUXOUT2|
|52|Pixhawk AUXOUT3|
|53|Pixhawk AUXOUT4|
|54|Pixhawk AUXOUT5|
|55|Pixhawk AUXOUT6|
|111|PX4 FMU Relay1|
|112|PX4 FMU Relay2|
|113|PX4IO Relay1|
|114|PX4IO Relay2|
|115|PX4IO ACC1|
|116|PX4IO ACC2|

## RNGFND2_SETTLE: Sonar settle time

*Note: This parameter is for advanced users*

The time in milliseconds that the rangefinder reading takes to settle. This is only used when a STOP_PIN is specified. It determines how long we have to wait for the rangefinder to give a reading after we set the STOP_PIN high. For a sonar rangefinder with a range of around 7m this would need to be around 50 milliseconds to allow for the sonar pulse to travel to the target and back again.

- Increment: 1

- Units: ms

## RNGFND2_RMETRIC: Ratiometric

*Note: This parameter is for advanced users*

This parameter sets whether an analog rangefinder is ratiometric. Most analog rangefinders are ratiometric, meaning that their output voltage is influenced by the supply voltage. Some analog rangefinders (such as the SF/02) have their own internal voltage regulators so they are not ratiometric.

|Value|Meaning|
|:---:|:---:|
|0|No|
|1|Yes|

## RNGFND2_GNDCLEAR: Distance (in cm) from the second range finder to the ground

*Note: This parameter is for advanced users*

This parameter sets the expected range measurement(in cm) that the second range finder should return when the vehicle is on the ground.

- Range: 0 127

- Increment: 1

- Units: cm

## RNGFND2_ADDR: Bus address of second rangefinder

*Note: This parameter is for advanced users*

This sets the bus address of the sensor, where applicable. Used for the LightWare I2C sensor to allow for multiple sensors on different addresses. A value of 0 disables the sensor.

- Range: 0 127

- Increment: 1

## RNGFND2_POS_X:  X position offset

*Note: This parameter is for advanced users*

X position of the second rangefinder in body frame. Positive X is forward of the origin. Use the zero range datum point if supplied.

- Units: m

## RNGFND2_POS_Y: Y position offset

*Note: This parameter is for advanced users*

Y position of the second rangefinder in body frame. Positive Y is to the right of the origin. Use the zero range datum point if supplied.

- Units: m

## RNGFND2_POS_Z: Z position offset

*Note: This parameter is for advanced users*

Z position of the second rangefinder in body frame. Positive Z is down from the origin. Use the zero range datum point if supplied.

- Units: m

## RNGFND2_ORIENT: Rangefinder 2 orientation

*Note: This parameter is for advanced users*

Orientation of 2nd rangefinder

|Value|Meaning|
|:---:|:---:|
|0|Forward|
| 1|Forward-Right|
| 2|Right|
| 3|Back-Right|
| 4|Back|
| 5|Back-Left|
| 6|Left|
| 7|Forward-Left|
| 24|Up|
| 25|Down|

## RNGFND3_TYPE: Third Rangefinder type

*Note: This parameter is for advanced users*

What type of rangefinder device that is connected

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|Analog|
|2|MaxbotixI2C|
|3|LidarLiteV2-I2C|
|5|PX4-PWM|
|6|BBB-PRU|
|7|LightWareI2C|
|8|LightWareSerial|
|9|Bebop|
|10|MAVLink|
|11|uLanding|
|12|LeddarOne|
|13|MaxbotixSerial|
|14|TeraRangerI2C|
|15|LidarLiteV3-I2C|
|16|VL53L0X|
|17|NMEA|
|18|WASP-LRF|
|19|BenewakeTF02|
|20|BenewakeTFmini|
|21|LidarLiteV3HP-I2C|
|25|BenewakeTFMiniPlus|

## RNGFND3_PIN: Rangefinder pin

*Note: This parameter is for advanced users*

Analog pin that rangefinder is connected to. Set this to 0..9 for the APM2 analog pins. Set to 64 on an APM1 for the dedicated 'airspeed' port on the end of the board. Set to 11 on PX4 for the analog 'airspeed' port. Set to 15 on the Pixhawk for the analog 'airspeed' port.

|Value|Meaning|
|:---:|:---:|
|-1|Not Used|
| 0|APM2-A0|
| 1|APM2-A1|
| 2|APM2-A2|
| 3|APM2-A3|
| 4|APM2-A4|
| 5|APM2-A5|
| 6|APM2-A6|
| 7|APM2-A7|
| 8|APM2-A8|
| 9|APM2-A9|
| 11|PX4-airspeed port|
| 15|Pixhawk-airspeed port|
| 64|APM1-airspeed port|

## RNGFND3_SCALING: Rangefinder scaling

*Note: This parameter is for advanced users*

Scaling factor between rangefinder reading and distance. For the linear and inverted functions this is in meters per volt. For the hyperbolic function the units are meterVolts.

- Increment: 0.001

- Units: m/V

## RNGFND3_OFFSET: rangefinder offset

*Note: This parameter is for advanced users*

Offset in volts for zero distance

- Increment: 0.001

- Units: V

## RNGFND3_FUNCTION: Rangefinder function

*Note: This parameter is for advanced users*

Control over what function is used to calculate distance. For a linear function, the distance is (voltage-offset)*scaling. For a inverted function the distance is (offset-voltage)*scaling. For a hyperbolic function the distance is scaling/(voltage-offset). The functions return the distance in meters.

|Value|Meaning|
|:---:|:---:|
|0|Linear|
|1|Inverted|
|2|Hyperbolic|

## RNGFND3_MIN_CM: Rangefinder minimum distance

*Note: This parameter is for advanced users*

Minimum distance in centimeters that rangefinder can reliably read

- Increment: 1

- Units: cm

## RNGFND3_MAX_CM: Rangefinder maximum distance

*Note: This parameter is for advanced users*

Maximum distance in centimeters that rangefinder can reliably read

- Increment: 1

- Units: cm

## RNGFND3_STOP_PIN: Rangefinder stop pin

*Note: This parameter is for advanced users*

Digital pin that enables/disables rangefinder measurement for an analog rangefinder. A value of -1 means no pin. If this is set, then the pin is set to 1 to enable the rangefinder and set to 0 to disable it. This can be used to ensure that multiple sonar rangefinders don't interfere with each other.

|Value|Meaning|
|:---:|:---:|
|-1|Not Used|
|50|Pixhawk AUXOUT1|
|51|Pixhawk AUXOUT2|
|52|Pixhawk AUXOUT3|
|53|Pixhawk AUXOUT4|
|54|Pixhawk AUXOUT5|
|55|Pixhawk AUXOUT6|
|111|PX4 FMU Relay1|
|112|PX4 FMU Relay2|
|113|PX4IO Relay1|
|114|PX4IO Relay2|
|115|PX4IO ACC1|
|116|PX4IO ACC2|

## RNGFND3_SETTLE: Sonar settle time

*Note: This parameter is for advanced users*

The time in milliseconds that the rangefinder reading takes to settle. This is only used when a STOP_PIN is specified. It determines how long we have to wait for the rangefinder to give a reading after we set the STOP_PIN high. For a sonar rangefinder with a range of around 7m this would need to be around 50 milliseconds to allow for the sonar pulse to travel to the target and back again.

- Increment: 1

- Units: ms

## RNGFND3_RMETRIC: Ratiometric

*Note: This parameter is for advanced users*

This parameter sets whether an analog rangefinder is ratiometric. Most analog rangefinders are ratiometric, meaning that their output voltage is influenced by the supply voltage. Some analog rangefinders (such as the SF/02) have their own internal voltage regulators so they are not ratiometric.

|Value|Meaning|
|:---:|:---:|
|0|No|
|1|Yes|

## RNGFND3_GNDCLEAR: Distance (in cm) from the third range finder to the ground

*Note: This parameter is for advanced users*

This parameter sets the expected range measurement(in cm) that the third range finder should return when the vehicle is on the ground.

- Range: 0 127

- Increment: 1

- Units: cm

## RNGFND3_ADDR: Bus address of third rangefinder

*Note: This parameter is for advanced users*

This sets the bus address of the sensor, where applicable. Used for the LightWare I2C sensor to allow for multiple sensors on different addresses. A value of 0 disables the sensor.

- Range: 0 127

- Increment: 1

## RNGFND3_POS_X:  X position offset

*Note: This parameter is for advanced users*

X position of the third rangefinder in body frame. Positive X is forward of the origin. Use the zero range datum point if supplied.

- Units: m

## RNGFND3_POS_Y: Y position offset

*Note: This parameter is for advanced users*

Y position of the third rangefinder in body frame. Positive Y is to the right of the origin. Use the zero range datum point if supplied.

- Units: m

## RNGFND3_POS_Z: Z position offset

*Note: This parameter is for advanced users*

Z position of the third rangefinder in body frame. Positive Z is down from the origin. Use the zero range datum point if supplied.

- Units: m

## RNGFND3_ORIENT: Rangefinder 3 orientation

*Note: This parameter is for advanced users*

Orientation of 3rd rangefinder

|Value|Meaning|
|:---:|:---:|
|0|Forward|
| 1|Forward-Right|
| 2|Right|
| 3|Back-Right|
| 4|Back|
| 5|Back-Left|
| 6|Left|
| 7|Forward-Left|
| 24|Up|
| 25|Down|

## RNGFND4_TYPE: Fourth Rangefinder type

*Note: This parameter is for advanced users*

What type of rangefinder device that is connected

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|Analog|
|2|MaxbotixI2C|
|3|LidarLiteV2-I2C|
|5|PX4-PWM|
|6|BBB-PRU|
|7|LightWareI2C|
|8|LightWareSerial|
|9|Bebop|
|10|MAVLink|
|11|uLanding|
|12|LeddarOne|
|13|MaxbotixSerial|
|14|TeraRangerI2C|
|15|LidarLiteV3-I2C|
|16|VL53L0X|
|17|NMEA|
|18|WASP-LRF|
|19|BenewakeTF02|
|20|BenewakeTFmini|
|21|LidarLiteV3HP-I2C|
|25|BenewakeTFMiniPlus|

## RNGFND4_PIN: Rangefinder pin

*Note: This parameter is for advanced users*

Analog pin that rangefinder is connected to. Set this to 0..9 for the APM2 analog pins. Set to 64 on an APM1 for the dedicated 'airspeed' port on the end of the board. Set to 11 on PX4 for the analog 'airspeed' port. Set to 15 on the Pixhawk for the analog 'airspeed' port.

|Value|Meaning|
|:---:|:---:|
|-1|Not Used|
| 0|APM2-A0|
| 1|APM2-A1|
| 2|APM2-A2|
| 3|APM2-A3|
| 4|APM2-A4|
| 5|APM2-A5|
| 6|APM2-A6|
| 7|APM2-A7|
| 8|APM2-A8|
| 9|APM2-A9|
| 11|PX4-airspeed port|
| 15|Pixhawk-airspeed port|
| 64|APM1-airspeed port|

## RNGFND4_SCALING: Rangefinder scaling

*Note: This parameter is for advanced users*

Scaling factor between rangefinder reading and distance. For the linear and inverted functions this is in meters per volt. For the hyperbolic function the units are meterVolts.

- Increment: 0.001

- Units: m/V

## RNGFND4_OFFSET: rangefinder offset

*Note: This parameter is for advanced users*

Offset in volts for zero distance

- Increment: 0.001

- Units: V

## RNGFND4_FUNCTION: Rangefinder function

*Note: This parameter is for advanced users*

Control over what function is used to calculate distance. For a linear function, the distance is (voltage-offset)*scaling. For a inverted function the distance is (offset-voltage)*scaling. For a hyperbolic function the distance is scaling/(voltage-offset). The functions return the distance in meters.

|Value|Meaning|
|:---:|:---:|
|0|Linear|
|1|Inverted|
|2|Hyperbolic|

## RNGFND4_MIN_CM: Rangefinder minimum distance

*Note: This parameter is for advanced users*

Minimum distance in centimeters that rangefinder can reliably read

- Increment: 1

- Units: cm

## RNGFND4_MAX_CM: Rangefinder maximum distance

*Note: This parameter is for advanced users*

Maximum distance in centimeters that rangefinder can reliably read

- Increment: 1

- Units: cm

## RNGFND4_STOP_PIN: Rangefinder stop pin

*Note: This parameter is for advanced users*

Digital pin that enables/disables rangefinder measurement for an analog rangefinder. A value of -1 means no pin. If this is set, then the pin is set to 1 to enable the rangefinder and set to 0 to disable it. This can be used to ensure that multiple sonar rangefinders don't interfere with each other.

|Value|Meaning|
|:---:|:---:|
|-1|Not Used|
|50|Pixhawk AUXOUT1|
|51|Pixhawk AUXOUT2|
|52|Pixhawk AUXOUT3|
|53|Pixhawk AUXOUT4|
|54|Pixhawk AUXOUT5|
|55|Pixhawk AUXOUT6|
|111|PX4 FMU Relay1|
|112|PX4 FMU Relay2|
|113|PX4IO Relay1|
|114|PX4IO Relay2|
|115|PX4IO ACC1|
|116|PX4IO ACC2|

## RNGFND4_SETTLE: Sonar settle time

*Note: This parameter is for advanced users*

The time in milliseconds that the rangefinder reading takes to settle. This is only used when a STOP_PIN is specified. It determines how long we have to wait for the rangefinder to give a reading after we set the STOP_PIN high. For a sonar rangefinder with a range of around 7m this would need to be around 50 milliseconds to allow for the sonar pulse to travel to the target and back again.

- Increment: 1

- Units: ms

## RNGFND4_RMETRIC: Ratiometric

*Note: This parameter is for advanced users*

This parameter sets whether an analog rangefinder is ratiometric. Most analog rangefinders are ratiometric, meaning that their output voltage is influenced by the supply voltage. Some analog rangefinders (such as the SF/02) have their own internal voltage regulators so they are not ratiometric.

|Value|Meaning|
|:---:|:---:|
|0|No|
|1|Yes|

## RNGFND4_GNDCLEAR: Distance (in cm) from the fourth range finder to the ground

*Note: This parameter is for advanced users*

This parameter sets the expected range measurement(in cm) that the fourth range finder should return when the vehicle is on the ground.

- Range: 0 127

- Increment: 1

- Units: cm

## RNGFND4_ADDR: Bus address of fourth rangefinder

*Note: This parameter is for advanced users*

This sets the bus address of the sensor, where applicable. Used for the LightWare I2C sensor to allow for multiple sensors on different addresses. A value of 0 disables the sensor.

- Range: 0 127

- Increment: 1

## RNGFND4_POS_X:  X position offset

*Note: This parameter is for advanced users*

X position of the fourth rangefinder in body frame. Use the zero range datum point if supplied.

- Units: m

## RNGFND4_POS_Y: Y position offset

*Note: This parameter is for advanced users*

Y position of the fourth rangefinder in body frame. Use the zero range datum point if supplied.

- Units: m

## RNGFND4_POS_Z: Z position offset

*Note: This parameter is for advanced users*

Z position of the fourth rangefinder in body frame. Use the zero range datum point if supplied.

- Units: m

## RNGFND4_ORIENT: Rangefinder 4 orientation

*Note: This parameter is for advanced users*

Orientation of 4th range finder

|Value|Meaning|
|:---:|:---:|
|0|Forward|
| 1|Forward-Right|
| 2|Right|
| 3|Back-Right|
| 4|Back|
| 5|Back-Left|
| 6|Left|
| 7|Forward-Left|
| 24|Up|
| 25|Down|

# RNGFND2 Parameters

## RNGFND2_WSP_MAVG: Moving Average Range

*Note: This parameter is for advanced users*

Sets the number of historic range results to use for calculating the current range result. When MAVG is greater than 1, the current range result will be the current measured value averaged with the N-1 previous results

- Range: 0 255

## RNGFND2_WSP_MEDF: Moving Median Filter

*Note: This parameter is for advanced users*

Sets the window size for the real-time median filter. When MEDF is greater than 0 the median filter is active

- Range: 0 255

## RNGFND2_WSP_FRQ: Frequency

*Note: This parameter is for advanced users*

Sets the repetition frequency of the ranging operation in Hertz. Upon entering the desired frequency the system will calculate the nearest frequency that it can handle according to the resolution of internal timers.

- Range: 0 10000

## RNGFND2_WSP_AVG: Multi-pulse averages

*Note: This parameter is for advanced users*

Sets the number of pulses to be used in multi-pulse averaging mode. In this mode, a sequence of rapid fire ranges are taken and then averaged to improve the accuracy of the measurement

- Range: 0 255

## RNGFND2_WSP_THR: Sensitivity threshold

*Note: This parameter is for advanced users*

Sets the system sensitivity. Larger values of THR represent higher sensitivity. The system may limit the maximum value of THR to prevent excessive false alarm rates based on settings made at the factory. Set to -1 for automatic threshold adjustments

- Range: -1 255

## RNGFND2_WSP_BAUD: Baud rate

*Note: This parameter is for advanced users*

Desired baud rate

|Value|Meaning|
|:---:|:---:|
|0|Low Speed|
|1|High Speed|

# RNGFND3 Parameters

## RNGFND3_WSP_MAVG: Moving Average Range

*Note: This parameter is for advanced users*

Sets the number of historic range results to use for calculating the current range result. When MAVG is greater than 1, the current range result will be the current measured value averaged with the N-1 previous results

- Range: 0 255

## RNGFND3_WSP_MEDF: Moving Median Filter

*Note: This parameter is for advanced users*

Sets the window size for the real-time median filter. When MEDF is greater than 0 the median filter is active

- Range: 0 255

## RNGFND3_WSP_FRQ: Frequency

*Note: This parameter is for advanced users*

Sets the repetition frequency of the ranging operation in Hertz. Upon entering the desired frequency the system will calculate the nearest frequency that it can handle according to the resolution of internal timers.

- Range: 0 10000

## RNGFND3_WSP_AVG: Multi-pulse averages

*Note: This parameter is for advanced users*

Sets the number of pulses to be used in multi-pulse averaging mode. In this mode, a sequence of rapid fire ranges are taken and then averaged to improve the accuracy of the measurement

- Range: 0 255

## RNGFND3_WSP_THR: Sensitivity threshold

*Note: This parameter is for advanced users*

Sets the system sensitivity. Larger values of THR represent higher sensitivity. The system may limit the maximum value of THR to prevent excessive false alarm rates based on settings made at the factory. Set to -1 for automatic threshold adjustments

- Range: -1 255

## RNGFND3_WSP_BAUD: Baud rate

*Note: This parameter is for advanced users*

Desired baud rate

|Value|Meaning|
|:---:|:---:|
|0|Low Speed|
|1|High Speed|

# RNGFND4 Parameters

## RNGFND4_WSP_MAVG: Moving Average Range

*Note: This parameter is for advanced users*

Sets the number of historic range results to use for calculating the current range result. When MAVG is greater than 1, the current range result will be the current measured value averaged with the N-1 previous results

- Range: 0 255

## RNGFND4_WSP_MEDF: Moving Median Filter

*Note: This parameter is for advanced users*

Sets the window size for the real-time median filter. When MEDF is greater than 0 the median filter is active

- Range: 0 255

## RNGFND4_WSP_FRQ: Frequency

*Note: This parameter is for advanced users*

Sets the repetition frequency of the ranging operation in Hertz. Upon entering the desired frequency the system will calculate the nearest frequency that it can handle according to the resolution of internal timers.

- Range: 0 10000

## RNGFND4_WSP_AVG: Multi-pulse averages

*Note: This parameter is for advanced users*

Sets the number of pulses to be used in multi-pulse averaging mode. In this mode, a sequence of rapid fire ranges are taken and then averaged to improve the accuracy of the measurement

- Range: 0 255

## RNGFND4_WSP_THR: Sensitivity threshold

*Note: This parameter is for advanced users*

Sets the system sensitivity. Larger values of THR represent higher sensitivity. The system may limit the maximum value of THR to prevent excessive false alarm rates based on settings made at the factory. Set to -1 for automatic threshold adjustments

- Range: -1 255

## RNGFND4_WSP_BAUD: Baud rate

*Note: This parameter is for advanced users*

Desired baud rate

|Value|Meaning|
|:---:|:---:|
|0|Low Speed|
|1|High Speed|

# RNGFND Parameters

## RNGFND_WSP_MAVG: Moving Average Range

*Note: This parameter is for advanced users*

Sets the number of historic range results to use for calculating the current range result. When MAVG is greater than 1, the current range result will be the current measured value averaged with the N-1 previous results

- Range: 0 255

## RNGFND_WSP_MEDF: Moving Median Filter

*Note: This parameter is for advanced users*

Sets the window size for the real-time median filter. When MEDF is greater than 0 the median filter is active

- Range: 0 255

## RNGFND_WSP_FRQ: Frequency

*Note: This parameter is for advanced users*

Sets the repetition frequency of the ranging operation in Hertz. Upon entering the desired frequency the system will calculate the nearest frequency that it can handle according to the resolution of internal timers.

- Range: 0 10000

## RNGFND_WSP_AVG: Multi-pulse averages

*Note: This parameter is for advanced users*

Sets the number of pulses to be used in multi-pulse averaging mode. In this mode, a sequence of rapid fire ranges are taken and then averaged to improve the accuracy of the measurement

- Range: 0 255

## RNGFND_WSP_THR: Sensitivity threshold

*Note: This parameter is for advanced users*

Sets the system sensitivity. Larger values of THR represent higher sensitivity. The system may limit the maximum value of THR to prevent excessive false alarm rates based on settings made at the factory. Set to -1 for automatic threshold adjustments

- Range: -1 255

## RNGFND_WSP_BAUD: Baud rate

*Note: This parameter is for advanced users*

Desired baud rate

|Value|Meaning|
|:---:|:---:|
|0|Low Speed|
|1|High Speed|

# RPM Parameters

## RPM_TYPE: RPM type

What type of RPM sensor is connected

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|PX4-PWM|
|2|AUXPIN|

## RPM_SCALING: RPM scaling

Scaling factor between sensor reading and RPM.

- Increment: 0.001

## RPM_MAX: Maximum RPM

Maximum RPM to report

- Increment: 1

## RPM_MIN: Minimum RPM

Minimum RPM to report

- Increment: 1

## RPM_MIN_QUAL: Minimum Quality

*Note: This parameter is for advanced users*

Minimum data quality to be used

- Increment: 0.1

## RPM_PIN: Input pin number

Which pin to use

|Value|Meaning|
|:---:|:---:|
|-1|Disabled|
|50|PixhawkAUX1|
|51|PixhawkAUX2|
|52|PixhawkAUX3|
|53|PixhawkAUX4|
|54|PixhawkAUX5|
|55|PixhawkAUX6|

## RPM2_TYPE: Second RPM type

*Note: This parameter is for advanced users*

What type of RPM sensor is connected

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|PX4-PWM|
|2|AUXPIN|

## RPM2_SCALING: RPM scaling

*Note: This parameter is for advanced users*

Scaling factor between sensor reading and RPM.

- Increment: 0.001

## RPM2_PIN: RPM2 input pin number

Which pin to use

|Value|Meaning|
|:---:|:---:|
|-1|Disabled|
|50|PixhawkAUX1|
|51|PixhawkAUX2|
|52|PixhawkAUX3|
|53|PixhawkAUX4|
|54|PixhawkAUX5|
|55|PixhawkAUX6|

# RSSI Parameters

## RSSI_TYPE: RSSI Type

Radio Receiver RSSI type. If your radio receiver supports RSSI of some kind, set it here, then set its associated RSSI_XXXXX parameters, if any.

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|AnalogPin|
|2|RCChannelPwmValue|
|3|ReceiverProtocol|
|4|PWMInputPin|

## RSSI_ANA_PIN: Receiver RSSI sensing pin

Pin used to read the RSSI voltage or PWM value

|Value|Meaning|
|:---:|:---:|
|8|V5 Nano|
|11|Pixracer|
|13|Pixhawk ADC4|
|14|Pixhawk ADC3|
|15|Pixhawk ADC6|
|15|Pixhawk2 ADC|
|50|PixhawkAUX1|
|51|PixhawkAUX2|
|52|PixhawkAUX3|
|53|PixhawkAUX4|
|54|PixhawkAUX5|
|55|PixhawkAUX6|
|103|Pixhawk SBUS|

## RSSI_PIN_LOW: RSSI pin's lowest voltage

RSSI pin's voltage received on the RSSI_ANA_PIN when the signal strength is the weakest. Some radio receivers put out inverted values so this value may be higher than RSSI_PIN_HIGH

- Range: 0 5.0

- Increment: 0.01

- Units: V

## RSSI_PIN_HIGH: RSSI pin's highest voltage

RSSI pin's voltage received on the RSSI_ANA_PIN when the signal strength is the strongest. Some radio receivers put out inverted values so this value may be lower than RSSI_PIN_LOW

- Range: 0 5.0

- Increment: 0.01

- Units: V

## RSSI_CHANNEL: Receiver RSSI channel number

The channel number where RSSI will be output by the radio receiver (5 and above).

- Range: 0 16

## RSSI_CHAN_LOW: RSSI PWM low value

PWM value that the radio receiver will put on the RSSI_CHANNEL or RSSI_ANA_PIN when the signal strength is the weakest. Some radio receivers output inverted values so this value may be lower than RSSI_CHAN_HIGH

- Range: 0 2000

- Units: PWM

## RSSI_CHAN_HIGH: Receiver RSSI PWM high value

PWM value that the radio receiver will put on the RSSI_CHANNEL or RSSI_ANA_PIN when the signal strength is the strongest. Some radio receivers output inverted values so this value may be higher than RSSI_CHAN_LOW

- Range: 0 2000

- Units: PWM

# SCHED Parameters

## SCHED_DEBUG: Scheduler debug level

*Note: This parameter is for advanced users*

Set to non-zero to enable scheduler debug messages. When set to show "Slips" the scheduler will display a message whenever a scheduled task is delayed due to too much CPU load. When set to ShowOverruns the scheduled will display a message whenever a task takes longer than the limit promised in the task table.

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|2|ShowSlips|
|3|ShowOverruns|

## SCHED_LOOP_RATE: Scheduling main loop rate

*Note: This parameter is for advanced users*

This controls the rate of the main control loop in Hz. This should only be changed by developers. This only takes effect on restart. Values over 400 are considered highly experimental.

|Value|Meaning|
|:---:|:---:|
|50|50Hz|
|100|100Hz|
|200|200Hz|
|250|250Hz|
|300|300Hz|
|400|400Hz|

- RebootRequired: True

# SERIAL Parameters

## SERIAL0_BAUD: Serial0 baud rate

The baud rate used on the USB console. The APM2 can support all baudrates up to 115, and also can support 500. The PX4 can support rates of up to 1500. If you setup a rate you cannot support on APM2 and then can't connect to your board you should load a firmware from a different vehicle type. That will reset all your parameters to defaults.

|Value|Meaning|
|:---:|:---:|
|1|1200|
|2|2400|
|4|4800|
|9|9600|
|19|19200|
|38|38400|
|57|57600|
|111|111100|
|115|115200|
|460|460800|
|500|500000|
|921|921600|
|1500|1500000|

## SERIAL0_PROTOCOL: Console protocol selection

Control what protocol to use on the console. 

|Value|Meaning|
|:---:|:---:|
|1|MAVlink1|
| 2|MAVLink2|

- RebootRequired: True

## SERIAL1_PROTOCOL: Telem1 protocol selection

Control what protocol to use on the Telem1 port. Note that the Frsky options require external converter hardware. See the wiki for details.

|Value|Meaning|
|:---:|:---:|
|-1|None|
| 1|MAVLink1|
| 2|MAVLink2|
| 3|Frsky D|
| 4|Frsky SPort|
| 5|GPS|
| 7|Alexmos Gimbal Serial|
| 8|SToRM32 Gimbal Serial|
| 9|Rangefinder|
| 10|FrSky SPort Passthrough (OpenTX)|
| 11|Lidar360|
| 13|Beacon|
| 14|Volz servo out|
| 15|SBus servo out|
| 16|ESC Telemetry|
| 17|Devo Telemetry|
| 18|OpticalFlow|

- RebootRequired: True

## SERIAL1_BAUD: Telem1 Baud Rate

The baud rate used on the Telem1 port. The APM2 can support all baudrates up to 115, and also can support 500. The PX4 can support rates of up to 1500. If you setup a rate you cannot support on APM2 and then can't connect to your board you should load a firmware from a different vehicle type. That will reset all your parameters to defaults.

|Value|Meaning|
|:---:|:---:|
|1|1200|
|2|2400|
|4|4800|
|9|9600|
|19|19200|
|38|38400|
|57|57600|
|111|111100|
|115|115200|
|500|500000|
|921|921600|
|1500|1500000|

## SERIAL2_PROTOCOL: Telemetry 2 protocol selection

Control what protocol to use on the Telem2 port. Note that the Frsky options require external converter hardware. See the wiki for details.

|Value|Meaning|
|:---:|:---:|
|-1|None|
| 1|MAVLink1|
| 2|MAVLink2|
| 3|Frsky D|
| 4|Frsky SPort|
| 5|GPS|
| 7|Alexmos Gimbal Serial|
| 8|SToRM32 Gimbal Serial|
| 9|Rangefinder|
| 10|FrSky SPort Passthrough (OpenTX)|
| 11|Lidar360|
| 13|Beacon|
| 14|Volz servo out|
| 15|SBus servo out|
| 16|ESC Telemetry|
| 17|Devo Telemetry|
| 18|OpticalFlow|

- RebootRequired: True

## SERIAL2_BAUD: Telemetry 2 Baud Rate

The baud rate of the Telem2 port. The APM2 can support all baudrates up to 115, and also can support 500. The PX4 can support rates of up to 1500. If you setup a rate you cannot support on APM2 and then can't connect to your board you should load a firmware from a different vehicle type. That will reset all your parameters to defaults.

|Value|Meaning|
|:---:|:---:|
|1|1200|
|2|2400|
|4|4800|
|9|9600|
|19|19200|
|38|38400|
|57|57600|
|111|111100|
|115|115200|
|500|500000|
|921|921600|
|1500|1500000|

## SERIAL3_PROTOCOL: Serial 3 (GPS) protocol selection

Control what protocol Serial 3 (GPS) should be used for. Note that the Frsky options require external converter hardware. See the wiki for details.

|Value|Meaning|
|:---:|:---:|
|-1|None|
| 1|MAVLink1|
| 2|MAVLink2|
| 3|Frsky D|
| 4|Frsky SPort|
| 5|GPS|
| 7|Alexmos Gimbal Serial|
| 8|SToRM32 Gimbal Serial|
| 9|Rangefinder|
| 10|FrSky SPort Passthrough (OpenTX)|
| 11|Lidar360|
| 13|Beacon|
| 14|Volz servo out|
| 15|SBus servo out|
| 16|ESC Telemetry|
| 17|Devo Telemetry|
| 18|OpticalFlow|

- RebootRequired: True

## SERIAL3_BAUD: Serial 3 (GPS) Baud Rate

The baud rate used for the Serial 3 (GPS). The APM2 can support all baudrates up to 115, and also can support 500. The PX4 can support rates of up to 1500. If you setup a rate you cannot support on APM2 and then can't connect to your board you should load a firmware from a different vehicle type. That will reset all your parameters to defaults.

|Value|Meaning|
|:---:|:---:|
|1|1200|
|2|2400|
|4|4800|
|9|9600|
|19|19200|
|38|38400|
|57|57600|
|111|111100|
|115|115200|
|500|500000|
|921|921600|
|1500|1500000|

## SERIAL4_PROTOCOL: Serial4 protocol selection

Control what protocol Serial4 port should be used for. Note that the Frsky options require external converter hardware. See the wiki for details.

|Value|Meaning|
|:---:|:---:|
|-1|None|
| 1|MAVLink1|
| 2|MAVLink2|
| 3|Frsky D|
| 4|Frsky SPort|
| 5|GPS|
| 7|Alexmos Gimbal Serial|
| 8|SToRM32 Gimbal Serial|
| 9|Rangefinder|
| 10|FrSky SPort Passthrough (OpenTX)|
| 11|Lidar360|
| 13|Beacon|
| 14|Volz servo out|
| 15|SBus servo out|
| 16|ESC Telemetry|
| 17|Devo Telemetry|
| 18|OpticalFlow|

- RebootRequired: True

## SERIAL4_BAUD: Serial 4 Baud Rate

The baud rate used for Serial4. The APM2 can support all baudrates up to 115, and also can support 500. The PX4 can support rates of up to 1500. If you setup a rate you cannot support on APM2 and then can't connect to your board you should load a firmware from a different vehicle type. That will reset all your parameters to defaults.

|Value|Meaning|
|:---:|:---:|
|1|1200|
|2|2400|
|4|4800|
|9|9600|
|19|19200|
|38|38400|
|57|57600|
|111|111100|
|115|115200|
|500|500000|
|921|921600|
|1500|1500000|

## SERIAL5_PROTOCOL: Serial5 protocol selection

Control what protocol Serial5 port should be used for. Note that the Frsky options require external converter hardware. See the wiki for details.

|Value|Meaning|
|:---:|:---:|
|-1|None|
| 1|MAVLink1|
| 2|MAVLink2|
| 3|Frsky D|
| 4|Frsky SPort|
| 5|GPS|
| 7|Alexmos Gimbal Serial|
| 8|SToRM32 Gimbal Serial|
| 9|Rangefinder|
| 10|FrSky SPort Passthrough (OpenTX)|
| 11|Lidar360|
| 13|Beacon|
| 14|Volz servo out|
| 15|SBus servo out|
| 16|ESC Telemetry|
| 17|Devo Telemetry|
| 18|OpticalFlow|

- RebootRequired: True

## SERIAL5_BAUD: Serial 5 Baud Rate

The baud rate used for Serial5. The APM2 can support all baudrates up to 115, and also can support 500. The PX4 can support rates of up to 1500. If you setup a rate you cannot support on APM2 and then can't connect to your board you should load a firmware from a different vehicle type. That will reset all your parameters to defaults.

|Value|Meaning|
|:---:|:---:|
|1|1200|
|2|2400|
|4|4800|
|9|9600|
|19|19200|
|38|38400|
|57|57600|
|111|111100|
|115|115200|
|500|500000|
|921|921600|
|1500|1500000|

## SERIAL6_PROTOCOL: Serial6 protocol selection

Control what protocol Serial6 port should be used for. Note that the Frsky options require external converter hardware. See the wiki for details.

|Value|Meaning|
|:---:|:---:|
|-1|None|
| 1|MAVLink1|
| 2|MAVLink2|
| 3|Frsky D|
| 4|Frsky SPort|
| 5|GPS|
| 7|Alexmos Gimbal Serial|
| 8|SToRM32 Gimbal Serial|
| 9|Rangefinder|
| 10|FrSky SPort Passthrough (OpenTX)|
| 11|Lidar360|
| 13|Beacon|
| 14|Volz servo out|
| 15|SBus servo out|
| 16|ESC Telemetry|
| 17|Devo Telemetry|
| 18|OpticalFlow|

- RebootRequired: True

## SERIAL6_BAUD: Serial 6 Baud Rate

The baud rate used for Serial6. The APM2 can support all baudrates up to 115, and also can support 500. The PX4 can support rates of up to 1500. If you setup a rate you cannot support on APM2 and then can't connect to your board you should load a firmware from a different vehicle type. That will reset all your parameters to defaults.

|Value|Meaning|
|:---:|:---:|
|1|1200|
|2|2400|
|4|4800|
|9|9600|
|19|19200|
|38|38400|
|57|57600|
|111|111100|
|115|115200|
|500|500000|
|921|921600|
|1500|1500000|

# SERVO Parameters

## SERVO_AUTO_TRIM: Automatic servo trim

*Note: This parameter is for advanced users*

This enables automatic servo trim in flight. Servos will be trimed in stabilized flight modes when the aircraft is close to level. Changes to servo trim will be saved every 10 seconds and will persist between flights.

|Value|Meaning|
|:---:|:---:|
|0|Disable|
|1|Enable|

## SERVO_RATE: Servo default output rate

*Note: This parameter is for advanced users*

This sets the default output rate in Hz for all outputs.

- Range: 25 400

- Units: Hz

# SERVOn Parameters

## SERVOn_MIN: Minimum PWM

minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.

- Range: 500 2200

- Increment: 1

- Units: PWM

## SERVOn_MAX: Maximum PWM

maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.

- Range: 800 2200

- Increment: 1

- Units: PWM

## SERVOn_TRIM: Trim PWM

Trim PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.

- Range: 800 2200

- Increment: 1

- Units: PWM

## SERVOn_REVERSED: Servo reverse

Reverse servo operation. Set to 0 for normal operation. Set to 1 to reverse this output channel.

|Value|Meaning|
|:---:|:---:|
|0|Normal|
|1|Reversed|

## SERVOn_FUNCTION: Servo output function

Function assigned to this servo. Seeing this to Disabled(0) will setup this output for control by auto missions or MAVLink servo set commands. any other value will enable the corresponding function

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|RCPassThru|
|2|Flap|
|3|Flap_auto|
|4|Aileron|
|6|mount_pan|
|7|mount_tilt|
|8|mount_roll|
|9|mount_open|
|10|camera_trigger|
|11|release|
|12|mount2_pan|
|13|mount2_tilt|
|14|mount2_roll|
|15|mount2_open|
|16|DifferentialSpoilerLeft1|
|17|DifferentialSpoilerRight1|
|86|DifferentialSpoilerLeft2|
|87|DifferentialSpoilerRight2|
|19|Elevator|
|21|Rudder|
|24|FlaperonLeft|
|25|FlaperonRight|
|26|GroundSteering|
|27|Parachute|
|28|EPM|
|29|LandingGear|
|30|EngineRunEnable|
|31|HeliThrottle|
|32|HeliThrottle2|
|33|Motor1|
|34|Motor2|
|35|Motor3|
|36|Motor4|
|37|Motor5|
|38|Motor6|
|39|Motor7|
|40|Motor8|
|41|MotorTilt|
|51|RCIN1|
|52|RCIN2|
|53|RCIN3|
|54|RCIN4|
|55|RCIN5|
|56|RCIN6|
|57|RCIN7|
|58|RCIN8|
|59|RCIN9|
|60|RCIN10|
|61|RCIN11|
|62|RCIN12|
|63|RCIN13|
|64|RCIN14|
|65|RCIN15|
|66|RCIN16|
|67|Ignition|
|68|Choke|
|69|Starter|
|70|Throttle|
|71|TrackerYaw|
|72|TrackerPitch|
|73|ThrottleLeft|
|74|ThrottleRight|
|75|tiltMotorLeft|
|76|tiltMotorRight|
|77|ElevonLeft|
|78|ElevonRight|
|79|VTailLeft|
|80|VTailRight|
|81|BoostThrottle|
|82|Motor9|
|83|Motor10|
|84|Motor11|
|85|Motor12|
|88|Winch|

# SERVOBLH Parameters

## SERVO_BLH_MASK: Channel Bitmask

*Note: This parameter is for advanced users*

Enable of BLHeli pass-thru servo protocol support to specific channels. This mask is in addition to motors enabled using SERVO_BLH_AUTO (if any)

- Bitmask: 0:Channel1,1:Channel2,2:Channel3,3:Channel4,4:Channel5,5:Channel6,6:Channel7,7:Channel8,8:Channel9,9:Channel10,10:Channel11,11:Channel12,12:Channel13,13:Channel14,14:Channel15,15:Channel16

## SERVO_BLH_AUTO: auto-enable for multicopter motors

If set to 1 this auto-enables BLHeli pass-thru support for all multicopter motors

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## SERVO_BLH_TEST: internal test of BLHeli interface

*Note: This parameter is for advanced users*

Setting SERVO_BLH_TEST to a motor number enables an internal test of the BLHeli ESC protocol to the corresponding ESC. The debug output is displayed on the USB console.

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|TestMotor1|
|2|TestMotor2|
|3|TestMotor3|
|4|TestMotor4|
|5|TestMotor5|
|6|TestMotor6|
|7|TestMotor7|
|8|TestMotor8|

## SERVO_BLH_TMOUT: BLHeli protocol timeout

This sets the inactivity timeout for the BLHeli protocol in seconds. If no packets are received in this time normal MAVLink operations are resumed. A value of 0 means no timeout

- Range: 0 300

- Units: s

## SERVO_BLH_TRATE: BLHeli telemetry rate

This sets the rate in Hz for requesting telemetry from ESCs. It is the rate per ESC. Setting to zero disables telemetry requests

- Range: 0 500

- Units: Hz

## SERVO_BLH_DEBUG: BLHeli debug level

When set to 1 this enabled verbose debugging output over MAVLink when the blheli protocol is active. This can be used to diagnose failures.

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## SERVO_BLH_OTYPE: Output type override

*Note: This parameter is for advanced users*

When set to a non-zero value this overrides the output type for the output channels given by SERVO_BLH_MASK. This can be used to enable DShot on outputs that are not part of the multicopter motors group.

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|OneShot|
|2|OneShot125|
|3|Brushed|
|4|DShot150|
|5|DShot300|
|6|DShot600|
|7|DShot1200|

## SERVO_BLH_PORT: Control port

*Note: This parameter is for advanced users*

This sets the telemetry port to use for blheli pass-thru

|Value|Meaning|
|:---:|:---:|
|0|Console|
|1|Telem1|
|2|Telem2|
|3|Telem3|
|4|Telem4|
|5|Telem5|

# SERVOSBUS Parameters

## SERVO_SBUS_RATE: SBUS default output rate

*Note: This parameter is for advanced users*

This sets the SBUS output frame rate in Hz.

- Range: 25 250

- Units: Hz

# SERVOVOLZ Parameters

## SERVO_VOLZ_MASK: Channel Bitmask

Enable of volz servo protocol to specific channels

- Bitmask: 0:Channel1,1:Channel2,2:Channel3,3:Channel4,4:Channel5,5:Channel6,6:Channel7,7:Channel8,8:Channel9,9:Channel10,10:Channel11,11:Channel12,12:Channel13,13:Channel14,14:Channel15,15:Channel16

# SPRAY Parameters

## SPRAY_ENABLE: Sprayer enable/disable

Allows you to enable (1) or disable (0) the sprayer

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|

## SPRAY_PUMP_RATE: Pump speed

Desired pump speed when traveling 1m/s expressed as a percentage

- Range: 0 100

- Units: %

## SPRAY_SPINNER: Spinner rotation speed

Spinner's rotation speed in PWM (a higher rate will disperse the spray over a wider area horizontally)

- Range: 1000 2000

- Units: ms

## SPRAY_SPEED_MIN: Speed minimum

Speed minimum at which we will begin spraying

- Range: 0 1000

- Units: cm/s

## SPRAY_PUMP_MIN: Pump speed minimum

Minimum pump speed expressed as a percentage

- Range: 0 100

- Units: %

# SRn Parameters

## SRn_RAW_SENS: Raw sensor stream rate

*Note: This parameter is for advanced users*

Stream rate of RAW_IMU, SCALED_IMU2, SCALED_IMU3, SCALED_PRESSURE, SCALED_PRESSURE2, SCALED_PRESSURE3 and SENSOR_OFFSETS to ground station

- Range: 0 10

- Increment: 1

- Units: Hz

## SRn_EXT_STAT: Extended status stream rate to ground station

*Note: This parameter is for advanced users*

Stream rate of SYS_STATUS, POWER_STATUS, MEMINFO, CURRENT_WAYPOINT, GPS_RAW_INT, GPS_RTK (if available), GPS2_RAW (if available), GPS2_RTK (if available), NAV_CONTROLLER_OUTPUT, and FENCE_STATUS to ground station

- Range: 0 10

- Increment: 1

- Units: Hz

## SRn_RC_CHAN: RC Channel stream rate to ground station

*Note: This parameter is for advanced users*

Stream rate of SERVO_OUTPUT_RAW and RC_CHANNELS to ground station

- Range: 0 10

- Increment: 1

- Units: Hz

## SRn_RAW_CTRL: Raw Control stream rate to ground station

*Note: This parameter is for advanced users*

Stream rate of RC_CHANNELS_SCALED (HIL only) to ground station

- Range: 0 10

- Increment: 1

- Units: Hz

## SRn_POSITION: Position stream rate to ground station

*Note: This parameter is for advanced users*

Stream rate of GLOBAL_POSITION_INT and LOCAL_POSITION_NED to ground station

- Range: 0 10

- Increment: 1

- Units: Hz

## SRn_EXTRA1: Extra data type 1 stream rate to ground station

*Note: This parameter is for advanced users*

Stream rate of ATTITUDE, SIMSTATE (SITL only), AHRS2 and PID_TUNING to ground station

- Range: 0 10

- Increment: 1

- Units: Hz

## SRn_EXTRA2: Extra data type 2 stream rate to ground station

*Note: This parameter is for advanced users*

Stream rate of VFR_HUD to ground station

- Range: 0 10

- Increment: 1

- Units: Hz

## SRn_EXTRA3: Extra data type 3 stream rate to ground station

*Note: This parameter is for advanced users*

Stream rate of AHRS, HWSTATUS, SYSTEM_TIME, RANGEFINDER, DISTANCE_SENSOR, TERRAIN_REQUEST, BATTERY2, MOUNT_STATUS, OPTICAL_FLOW, GIMBAL_REPORT, MAG_CAL_REPORT, MAG_CAL_PROGRESS, EKF_STATUS_REPORT, VIBRATION and RPM to ground station

- Range: 0 10

- Increment: 1

- Units: Hz

## SRn_PARAMS: Parameter stream rate to ground station

*Note: This parameter is for advanced users*

Stream rate of PARAM_VALUE to ground station

- Range: 0 10

- Increment: 1

- Units: Hz

## SRn_ADSB: ADSB stream rate to ground station

*Note: This parameter is for advanced users*

ADSB stream rate to ground station

- Range: 0 50

- Increment: 1

- Units: Hz

# SRTL Parameters

## SRTL_ACCURACY: SmartRTL accuracy

*Note: This parameter is for advanced users*

SmartRTL accuracy. The minimum distance between points.

- Range: 0 10

- Units: m

## SRTL_POINTS: SmartRTL maximum number of points on path

*Note: This parameter is for advanced users*

SmartRTL maximum number of points on path. Set to 0 to disable SmartRTL.  100 points consumes about 3k of memory.

- Range: 0 500

- RebootRequired: True

# STAT Parameters

## STAT_BOOTCNT: Boot Count

Number of times board has been booted

- ReadOnly: True

## STAT_FLTTIME: Total FlightTime

Total FlightTime (seconds)

- ReadOnly: True

- Units: s

## STAT_RUNTIME: Total RunTime

Total time autopilot has run

- ReadOnly: True

- Units: s

## STAT_RESET: Reset time

Seconds since January 1st 2016 (Unix epoch+1451606400) since reset (set to 0 to reset statistics)

- ReadOnly: True

- Units: s

# TCAL Parameters

## TCALENABLED: Temperature calibration enable

*Note: This parameter is for advanced users*

Enable temperature calibration. Set to 0 to disable. Set to 1 to use learned values. Set to 2 to learn new values and use the values

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|Enabled|
|2|EnableAndLearn|

## TCALTEMP_MIN: Min learned temperature

*Note: This parameter is for advanced users*

Minimum learned temperature. This is automatically set by the learning process

- ReadOnly: True

- Volatile: True

- Units: degC

## TCALTEMP_MIN: Min learned temperature

*Note: This parameter is for advanced users*

Minimum learned temperature. This is automatically set by the learning process

- ReadOnly: True

- Volatile: True

- Units: degC

## TCALTEMP_MAX: Max learned temperature

*Note: This parameter is for advanced users*

Maximum learned temperature. This is automatically set by the learning process

- ReadOnly: True

- Volatile: True

- Units: degC

## TCALBARO_EXP: Barometer exponent

*Note: This parameter is for advanced users*

Learned exponent for barometer temperature correction

- ReadOnly: True

- Volatile: True

# TERRAIN Parameters

## TERRAIN_ENABLE: Terrain data enable

*Note: This parameter is for advanced users*

enable terrain data. This enables the vehicle storing a database of terrain data on the SD card. The terrain data is requested from the ground station as needed, and stored for later use on the SD card. To be useful the ground station must support TERRAIN_REQUEST messages and have access to a terrain database, such as the SRTM database.

|Value|Meaning|
|:---:|:---:|
|0|Disable|
|1|Enable|

## TERRAIN_SPACING: Terrain grid spacing

*Note: This parameter is for advanced users*

Distance between terrain grid points in meters. This controls the horizontal resolution of the terrain data that is stored on te SD card and requested from the ground station. If your GCS is using the worldwide SRTM database then a resolution of 100 meters is appropriate. Some parts of the world may have higher resolution data available, such as 30 meter data available in the SRTM database in the USA. The grid spacing also controls how much data is kept in memory during flight. A larger grid spacing will allow for a larger amount of data in memory. A grid spacing of 100 meters results in the vehicle keeping 12 grid squares in memory with each grid square having a size of 2.7 kilometers by 3.2 kilometers. Any additional grid squares are stored on the SD once they are fetched from the GCS and will be demand loaded as needed.

- Increment: 1

- Units: m

# TMODE Parameters

## TMODE_ENABLE: tmode enable 

*Note: This parameter is for advanced users*

tmode (or "toy" mode) gives a simplified user interface designed for mass market drones. Version1 is for the SkyViper V2450GPS. Version2 is for the F412 based boards

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
|1|EnableVersion1|
|2|EnableVersion2|

## TMODE_MODE1: Tmode first mode

This is the initial mode when the vehicle is first turned on. This mode is assumed to not require GPS

|Value|Meaning|
|:---:|:---:|
|0|Stabilize|
|1|Acro|
|2|AltHold|
|3|Auto|
|4|Guided|
|5|Loiter|
|6|RTL|
|7|Circle|
|9|Land|
|11|Drift|
|13|Sport|
|14|Flip|
|15|AutoTune|
|16|PosHold|
|17|Brake|
|18|Throw|
|19|Avoid_ADSB|
|20|Guided_NoGPS|
|21|FlowHold|

## TMODE_MODE2: Tmode second mode

This is the secondary mode. This mode is assumed to require GPS

|Value|Meaning|
|:---:|:---:|
|0|Stabilize|
|1|Acro|
|2|AltHold|
|3|Auto|
|4|Guided|
|5|Loiter|
|6|RTL|
|7|Circle|
|9|Land|
|11|Drift|
|13|Sport|
|14|Flip|
|15|AutoTune|
|16|PosHold|
|17|Brake|
|18|Throw|
|19|Avoid_ADSB|
|20|Guided_NoGPS|
|21|FlowHold|

## TMODE_ACTION1: Tmode action 1

This is the action taken for the left action button

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|TakePhoto|
|2|ToggleVideo|
|3|ModeAcro|
|4|ModeAltHold|
|5|ModeAuto|
|6|ModeLoiter|
|7|ModeRTL|
|8|ModeCircle|
|9|ModeLand|
|10|ModeDrift|
|11|ModeSport|
|12|ModeAutoTune|
|13|ModePosHold|
|14|ModeBrake|
|15|ModeThrow|
|16|Flip|
|17|ModeStabilize|
|18|Disarm|
|19|ToggleMode|
|20|Arm-Land-RTL|
|21|ToggleSimpleMode|
|22|ToggleSuperSimpleMode|
|23|MotorLoadTest|
|24|ModeFlowHold|

## TMODE_ACTION2: Tmode action 2

This is the action taken for the right action button

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|TakePhoto|
|2|ToggleVideo|
|3|ModeAcro|
|4|ModeAltHold|
|5|ModeAuto|
|6|ModeLoiter|
|7|ModeRTL|
|8|ModeCircle|
|9|ModeLand|
|10|ModeDrift|
|11|ModeSport|
|12|ModeAutoTune|
|13|ModePosHold|
|14|ModeBrake|
|15|ModeThrow|
|16|Flip|
|17|ModeStabilize|
|18|Disarm|
|19|ToggleMode|
|20|Arm-Land-RTL|
|21|ToggleSimpleMode|
|22|ToggleSuperSimpleMode|
|23|MotorLoadTest|
|24|ModeFlowHold|

## TMODE_ACTION3: Tmode action 3

This is the action taken for the power button

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|TakePhoto|
|2|ToggleVideo|
|3|ModeAcro|
|4|ModeAltHold|
|5|ModeAuto|
|6|ModeLoiter|
|7|ModeRTL|
|8|ModeCircle|
|9|ModeLand|
|10|ModeDrift|
|11|ModeSport|
|12|ModeAutoTune|
|13|ModePosHold|
|14|ModeBrake|
|15|ModeThrow|
|16|Flip|
|17|ModeStabilize|
|18|Disarm|
|19|ToggleMode|
|20|Arm-Land-RTL|
|21|ToggleSimpleMode|
|22|ToggleSuperSimpleMode|
|23|MotorLoadTest|
|24|ModeFlowHold|

## TMODE_ACTION4: Tmode action 4

This is the action taken for the left action button while the mode button is pressed

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|TakePhoto|
|2|ToggleVideo|
|3|ModeAcro|
|4|ModeAltHold|
|5|ModeAuto|
|6|ModeLoiter|
|7|ModeRTL|
|8|ModeCircle|
|9|ModeLand|
|10|ModeDrift|
|11|ModeSport|
|12|ModeAutoTune|
|13|ModePosHold|
|14|ModeBrake|
|15|ModeThrow|
|16|Flip|
|17|ModeStabilize|
|18|Disarm|
|19|ToggleMode|
|20|Arm-Land-RTL|
|21|ToggleSimpleMode|
|22|ToggleSuperSimpleMode|
|23|MotorLoadTest|
|24|ModeFlowHold|

## TMODE_ACTION5: Tmode action 5

This is the action taken for the right action button while the mode button is pressed

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|TakePhoto|
|2|ToggleVideo|
|3|ModeAcro|
|4|ModeAltHold|
|5|ModeAuto|
|6|ModeLoiter|
|7|ModeRTL|
|8|ModeCircle|
|9|ModeLand|
|10|ModeDrift|
|11|ModeSport|
|12|ModeAutoTune|
|13|ModePosHold|
|14|ModeBrake|
|15|ModeThrow|
|16|Flip|
|17|ModeStabilize|
|18|Disarm|
|19|ToggleMode|
|20|Arm-Land-RTL|
|21|ToggleSimpleMode|
|22|ToggleSuperSimpleMode|
|23|MotorLoadTest|
|24|ModeFlowHold|

## TMODE_ACTION6: Tmode action 6

This is the action taken for the power button while the mode button is pressed

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|TakePhoto|
|2|ToggleVideo|
|3|ModeAcro|
|4|ModeAltHold|
|5|ModeAuto|
|6|ModeLoiter|
|7|ModeRTL|
|8|ModeCircle|
|9|ModeLand|
|10|ModeDrift|
|11|ModeSport|
|12|ModeAutoTune|
|13|ModePosHold|
|14|ModeBrake|
|15|ModeThrow|
|16|Flip|
|17|ModeStabilize|
|18|Disarm|
|19|ToggleMode|
|20|Arm-Land-RTL|
|21|ToggleSimpleMode|
|22|ToggleSuperSimpleMode|
|23|MotorLoadTest|
|24|ModeFlowHold|

## TMODE_LEFT: Tmode left action

This is the action taken for the left button (mode button) being pressed

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|TakePhoto|
|2|ToggleVideo|
|3|ModeAcro|
|4|ModeAltHold|
|5|ModeAuto|
|6|ModeLoiter|
|7|ModeRTL|
|8|ModeCircle|
|9|ModeLand|
|10|ModeDrift|
|11|ModeSport|
|12|ModeAutoTune|
|13|ModePosHold|
|14|ModeBrake|
|15|ModeThrow|
|16|Flip|
|17|ModeStabilize|
|18|Disarm|
|19|ToggleMode|
|20|Arm-Land-RTL|
|21|ToggleSimpleMode|
|22|ToggleSuperSimpleMode|
|23|MotorLoadTest|
|24|ModeFlowHold|

## TMODE_LEFT_LONG: Tmode left long action

This is the action taken for a long press of the left button (home button)

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|TakePhoto|
|2|ToggleVideo|
|3|ModeAcro|
|4|ModeAltHold|
|5|ModeAuto|
|6|ModeLoiter|
|7|ModeRTL|
|8|ModeCircle|
|9|ModeLand|
|10|ModeDrift|
|11|ModeSport|
|12|ModeAutoTune|
|13|ModePosHold|
|14|ModeBrake|
|15|ModeThrow|
|16|Flip|
|17|ModeStabilize|
|18|Disarm|
|19|ToggleMode|
|20|Arm-Land-RTL|
|21|ToggleSimpleMode|
|22|ToggleSuperSimpleMode|
|23|MotorLoadTest|
|24|ModeFlowHold|

## TMODE_TRIM_AUTO: Stick auto trim limit

This is the amount of automatic stick trim that can be applied when disarmed with sticks not moving. It is a PWM limit value away from 1500

- Range: 0 100

## TMODE_RIGHT: Tmode right action

This is the action taken for the right button (RTL) being pressed

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|TakePhoto|
|2|ToggleVideo|
|3|ModeAcro|
|4|ModeAltHold|
|5|ModeAuto|
|6|ModeLoiter|
|7|ModeRTL|
|8|ModeCircle|
|9|ModeLand|
|10|ModeDrift|
|11|ModeSport|
|12|ModeAutoTune|
|13|ModePosHold|
|14|ModeBrake|
|15|ModeThrow|
|16|Flip|
|17|ModeStabilize|
|18|Disarm|
|19|ToggleMode|
|20|Arm-Land-RTL|
|21|ToggleSimpleMode|
|22|ToggleSuperSimpleMode|
|23|MotorLoadTest|

## TMODE_FLAGS: Tmode flags

Bitmask of flags to change the behaviour of tmode. DisarmOnLowThrottle means to disarm if throttle is held down for 1 second when landed. ArmOnHighThrottle means to arm if throttle is above 80% for 1 second. UpgradeToLoiter means to allow takeoff in LOITER mode by switching to ALT_HOLD, then auto-upgrading to LOITER once GPS is available. RTLStickCancel means that on large stick inputs in RTL mode that LOITER mode is engaged

- Bitmask: 0:DisarmOnLowThrottle,1:ArmOnHighThrottle,2:UpgradeToLoiter,3:RTLStickCancel

## TMODE_VMIN: Min voltage for output limiting

*Note: This parameter is for advanced users*

This is the battery voltage below which no output limiting is done

- Range: 0 5

- Increment: 0.01

## TMODE_VMAX: Max voltage for output limiting

*Note: This parameter is for advanced users*

This is the battery voltage above which thrust min is used

- Range: 0 5

- Increment: 0.01

## TMODE_TMIN: Min thrust multiplier

*Note: This parameter is for advanced users*

This sets the thrust multiplier when voltage is high

- Range: 0 1

- Increment: 0.01

## TMODE_TMAX: Max thrust multiplier

*Note: This parameter is for advanced users*

This sets the thrust multiplier when voltage is low

- Range: 0 1

- Increment: 0.01

## TMODE_LOAD_MUL: Load test multiplier

*Note: This parameter is for advanced users*

This scales the load test output, as a value between 0 and 1

- Range: 0 1

- Increment: 0.01

## TMODE_LOAD_FILT: Load test filter

*Note: This parameter is for advanced users*

This filters the load test output. A value of 1 means no filter. 2 means values are repeated once. 3 means values are repeated 3 times, etc

- Range: 0 100

## TMODE_LOAD_TYPE: Load test type

*Note: This parameter is for advanced users*

This sets the type of load test

|Value|Meaning|
|:---:|:---:|
|0|ConstantThrust|
|1|LogReplay1|
|2|LogReplay2|

# VISO Parameters

## VISO_TYPE: Visual odometry camera connection type

*Note: This parameter is for advanced users*

Visual odometry camera connection type

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|MAV|

## VISO_POS_X: Visual odometry camera X position offset

*Note: This parameter is for advanced users*

X position of the camera in body frame. Positive X is forward of the origin.

- Units: m

## VISO_POS_Y: Visual odometry camera Y position offset

*Note: This parameter is for advanced users*

Y position of the camera in body frame. Positive Y is to the right of the origin.

- Units: m

## VISO_POS_Z: Visual odometry camera Z position offset

*Note: This parameter is for advanced users*

Z position of the camera in body frame. Positive Z is down from the origin.

- Units: m

## VISO_ORIENT: Visual odometery camera orientation

*Note: This parameter is for advanced users*

Visual odometery camera orientation

|Value|Meaning|
|:---:|:---:|
|0|Forward|
| 2|Right|
| 4|Back|
| 6|Left|
| 24|Up|
| 25|Down|

# WENC Parameters

## WENC_TYPE: WheelEncoder type

What type of WheelEncoder is connected

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|Quadrature|

## WENC_CPR: WheelEncoder counts per revolution

WheelEncoder counts per full revolution of the wheel

- Increment: 1

## WENC_RADIUS: Wheel radius in meters

Wheel radius in meters

- Increment: 0.001

## WENC_POS_X: Wheel's X position offset

*Note: This parameter is for advanced users*

X position of the center of the wheel in body frame. Positive X is forward of the origin.

- Increment: 0.01

- Units: m

## WENC_POS_Y: Wheel's Y position offset

*Note: This parameter is for advanced users*

Y position of the center of the wheel in body frame. Positive Y is to the right of the origin.

- Increment: 0.01

- Units: m

## WENC_POS_Z: Wheel's Z position offset

*Note: This parameter is for advanced users*

Z position of the center of the wheel in body frame. Positive Z is down from the origin.

- Increment: 0.01

- Units: m

## WENC_PINA: Input Pin A

Input Pin A

|Value|Meaning|
|:---:|:---:|
|-1|Disabled|
|50|PixhawkAUX1|
|51|PixhawkAUX2|
|52|PixhawkAUX3|
|53|PixhawkAUX4|
|54|PixhawkAUX5|
|55|PixhawkAUX6|

## WENC_PINB: Input Pin B

Input Pin B

|Value|Meaning|
|:---:|:---:|
|-1|Disabled|
|50|PixhawkAUX1|
|51|PixhawkAUX2|
|52|PixhawkAUX3|
|53|PixhawkAUX4|
|54|PixhawkAUX5|
|55|PixhawkAUX6|

## WENC2_TYPE: Second WheelEncoder type

What type of WheelEncoder sensor is connected

|Value|Meaning|
|:---:|:---:|
|0|None|
|1|Quadrature|

## WENC2_CPR: WheelEncoder 2 counts per revolution

WheelEncoder 2 counts per full revolution of the wheel

- Increment: 1

## WENC2_RADIUS: Wheel2's radius in meters

Wheel2's radius in meters

- Increment: 0.001

## WENC2_POS_X: Wheel2's X position offset

*Note: This parameter is for advanced users*

X position of the center of the second wheel in body frame. Positive X is forward of the origin.

- Increment: 0.01

- Units: m

## WENC2_POS_Y: Wheel2's Y position offset

*Note: This parameter is for advanced users*

Y position of the center of the second wheel in body frame. Positive Y is to the right of the origin.

- Increment: 0.01

- Units: m

## WENC2_POS_Z: Wheel2's Z position offset

*Note: This parameter is for advanced users*

Z position of the center of the second wheel in body frame. Positive Z is down from the origin.

- Increment: 0.01

- Units: m

## WENC2_PINA: Second Encoder Input Pin A

Second Encoder Input Pin A

|Value|Meaning|
|:---:|:---:|
|-1|Disabled|
|50|PixhawkAUX1|
|51|PixhawkAUX2|
|52|PixhawkAUX3|
|53|PixhawkAUX4|
|54|PixhawkAUX5|
|55|PixhawkAUX6|

## WENC2_PINB: Second Encoder Input Pin B

Second Encoder Input Pin B

|Value|Meaning|
|:---:|:---:|
|-1|Disabled|
|50|PixhawkAUX1|
|51|PixhawkAUX2|
|52|PixhawkAUX3|
|53|PixhawkAUX4|
|54|PixhawkAUX5|
|55|PixhawkAUX6|

# WINCH Parameters

## WINCH_ENABLE: Winch enable/disable

Winch enable/disable

|Value|Meaning|
|:---:|:---:|
|0|Disabled|
| 1|Enabled|

## WINCH_TYPE: Winch Type

Winch Type

|Value|Meaning|
|:---:|:---:|
|1|Servo with encoder|

## WINCH__RATE_MAX: Winch deploy or retract rate maximum

Winch deploy or retract rate maximum.  Set to maximum rate with no load.

- Range: 0 10

- Units: m/s

## WINCH__POS_P: Winch control position error P gain

Winch control position error P gain

- Range: 0.01 10.0

## WINCH__RATE_P: Winch control rate P gain

Winch control rate P gain.  Converts rate error (in radians/sec) to pwm output (in the range -1 to +1)

- Range: 0.100 2.000

## WINCH__RATE_I: Winch control I gain

Winch control I gain.  Corrects long term error between the desired rate (in rad/s) and actual

- Range: 0.000 2.000

## WINCH__RATE_IMAX: Winch control I gain maximum

Winch control I gain maximum.  Constrains the output (range -1 to +1) that the I term will generate

- Range: 0.000 1.000

## WINCH__RATE_D: Winch control D gain

Winch control D gain.  Compensates for short-term change in desired rate vs actual

- Range: 0.000 0.400

## WINCH__RATE_FILT: Winch control filter frequency

Winch control input filter.  Lower values reduce noise but add delay.

- Range: 1.000 100.000

- Units: Hz

# WPNAV Parameters

## WPNAV_SPEED: Waypoint Horizontal Speed Target

Defines the speed in cm/s which the aircraft will attempt to maintain horizontally during a WP mission

- Range: 20 2000

- Increment: 50

- Units: cm/s

## WPNAV_RADIUS: Waypoint Radius

Defines the distance from a waypoint, that when crossed indicates the wp has been hit.

- Range: 10 1000

- Increment: 1

- Units: cm

## WPNAV_SPEED_UP: Waypoint Climb Speed Target

Defines the speed in cm/s which the aircraft will attempt to maintain while climbing during a WP mission

- Range: 10 1000

- Increment: 50

- Units: cm/s

## WPNAV_SPEED_DN: Waypoint Descent Speed Target

Defines the speed in cm/s which the aircraft will attempt to maintain while descending during a WP mission

- Range: 10 500

- Increment: 10

- Units: cm/s

## WPNAV_ACCEL: Waypoint Acceleration 

Defines the horizontal acceleration in cm/s/s used during missions

- Range: 50 500

- Increment: 10

- Units: cm/s/s

## WPNAV_ACCEL_Z: Waypoint Vertical Acceleration

Defines the vertical acceleration in cm/s/s used during missions

- Range: 50 500

- Increment: 10

- Units: cm/s/s

## WPNAV_RFND_USE: Waypoint missions use rangefinder for terrain following

*Note: This parameter is for advanced users*

This controls if waypoint missions use rangefinder for terrain following

|Value|Meaning|
|:---:|:---:|
|0|Disable|
|1|Enable|