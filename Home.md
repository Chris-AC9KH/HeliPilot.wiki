<!-- Dynamically generated list of documented parameters
This page was generated using Tools/autotest/param_metadata/param_parse.py

DO NOT EDIT
-->


<h3 style="text-align: center">Complete Parameter List</h3>
<hr />

<p>This is a complete list of the parameters which can be set via the MAVLink protocol in the EEPROM of your APM to control vehicle behaviour. This list is automatically generated from the latest ardupilot source code, and so may contain parameters which are not yet in the stable released versions of the code.</p>

<!-- add auto-generated table of contents with "Table of Contents Plus" plugin -->
[toc exclude="Complete Parameter List"]



<h1>Helicopter Parameters</h1>


<h2>Eeprom format version number (Helicopter:SYSID_SW_MREV)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This value is incremented when changes are made to the eeprom format</p>
<ul>
<li>ReadOnly: True</li>
</ul>


<h2>MAVLink system ID of this vehicle (Helicopter:SYSID_THISMAV)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Allows setting an individual MAVLink system id for this vehicle to distinguish it from others on the same network</p>
<ul>
<li>Range: 1 255</li>
</ul>


<h2>My ground station number (Helicopter:SYSID_MYGCS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Allows restricting radio overrides to only come from my ground station</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>255</td><td>Mission Planner and DroidPlanner</td></tr>
<tr><td> 252</td><td> AP Planner 2</td></tr>
</table>
</ul>


<h2>Throttle filter cutoff (Helicopter:PILOT_THR_FILT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Throttle filter cutoff (Hz) - active whenever altitude control is inactive - 0 to disable</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: .5</li>
<li>Units: hertz</li>
</ul>


<h2>Pilot takeoff altitude (Helicopter:PILOT_TKOFF_ALT)</h2>

<p>Altitude that altitude control modes will climb to when a takeoff is triggered with the throttle stick.</p>
<ul>
<li>Range: 0.0 1000.0</li>
<li>Increment: 10</li>
<li>Units: centimeters</li>
</ul>


<h2>Takeoff trigger deadzone (Helicopter:PILOT_TKOFF_DZ)</h2>

<p>Offset from mid stick at which takeoff is triggered</p>
<ul>
<li>Range: 0 500</li>
<li>Increment: 10</li>
</ul>


<h2>Throttle stick behavior (Helicopter:PILOT_THR_BHV)</h2>

<p>Bitmask containing various throttle stick options. Add up the values for options that you want.</p>
<ul>
<li>Bitmask: 0:Feedback from mid stick,1:High throttle cancels landing,2:Disarm on land detection</li>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>Feedback from mid stick</td></tr>
<tr><td>2</td><td>High throttle cancels landing</td></tr>
<tr><td>4</td><td>Disarm on land detection</td></tr>
</table>
</ul>


<h2>Telemetry startup delay (Helicopter:TELEM_DELAY)</h2><em>Note: This parameter is for advanced users</em><br>

<p>The amount of time (in seconds) to delay radio telemetry to prevent an Xbee bricking on power up</p>
<ul>
<li>Range: 0 30</li>
<li>Increment: 1</li>
<li>Units: seconds</li>
</ul>


<h2>GCS PID tuning mask (Helicopter:GCS_PID_MASK)</h2><em>Note: This parameter is for advanced users</em><br>

<p>bitmask of PIDs to send MAVLink PID_TUNING messages for</p>
<ul>
<li>Bitmask: 0:Roll,1:Pitch,2:Yaw</li>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>Roll</td></tr>
<tr><td>2</td><td>Pitch</td></tr>
<tr><td>4</td><td>Yaw</td></tr>
</table>
</ul>


<h2>RTL Altitude (Helicopter:RTL_ALT)</h2>

<p>The minimum alt above home the vehicle will climb to before returning.  If the vehicle is flying higher than this value it will return at its current altitude.</p>
<ul>
<li>Range: 200 8000</li>
<li>Increment: 1</li>
<li>Units: centimeters</li>
</ul>


<h2>RTL cone slope (Helicopter:RTL_CONE_SLOPE)</h2>

<p>Defines a cone above home which determines maximum climb</p>
<ul>
<li>Range: 0.5 10.0</li>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Shallow</td></tr>
<tr><td>3</td><td>Steep</td></tr>
</table>
<li>Increment: .1</li>
</ul>


<h2>RTL speed (Helicopter:RTL_SPEED)</h2>

<p>Defines the speed in cm/s which the aircraft will attempt to maintain horizontally while flying home. If this is set to zero, WPNAV_SPEED will be used instead.</p>
<ul>
<li>Range: 0 2000</li>
<li>Increment: 50</li>
<li>Units: centimeters per second</li>
</ul>


<h2>RTL Final Altitude (Helicopter:RTL_ALT_FINAL)</h2>

<p>This is the altitude the vehicle will move to as the final stage of Returning to Launch or after completing a mission.  Set to zero to land.</p>
<ul>
<li>Range: -1 1000</li>
<li>Increment: 1</li>
<li>Units: centimeters</li>
</ul>


<h2>RTL minimum climb (Helicopter:RTL_CLIMB_MIN)</h2>

<p>The vehicle will climb this many cm during the initial climb portion of the RTL</p>
<ul>
<li>Range: 0 3000</li>
<li>Increment: 10</li>
<li>Units: centimeters</li>
</ul>


<h2>RTL loiter time (Helicopter:RTL_LOIT_TIME)</h2>

<p>Time (in milliseconds) to loiter above home before beginning final descent</p>
<ul>
<li>Range: 0 60000</li>
<li>Increment: 1000</li>
<li>Units: milliseconds</li>
</ul>


<h2>Rangefinder gain (Helicopter:RNGFND_GAIN)</h2>

<p>Used to adjust the speed with which the target altitude is changed when objects are sensed below the copter</p>
<ul>
<li>Range: 0.01 2.0</li>
<li>Increment: 0.01</li>
</ul>


<h2>Ground Station Failsafe Enable (Helicopter:FS_GCS_ENABLE)</h2>

<p>Controls whether failsafe will be invoked (and what action to take) when connection with Ground station is lost for at least 5 seconds. NB. The GCS Failsafe is only active when RC_OVERRIDE is being used to control the vehicle.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled always RTL</td></tr>
<tr><td>2</td><td>Enabled Continue with Mission in Auto Mode</td></tr>
<tr><td>3</td><td>Enabled always SmartRTL or RTL</td></tr>
<tr><td>4</td><td>Enabled always SmartRTL or Land</td></tr>
</table>
</ul>


<h2>GPS Hdop Good (Helicopter:GPS_HDOP_GOOD)</h2><em>Note: This parameter is for advanced users</em><br>

<p>GPS Hdop value at or below this value represent a good position.  Used for pre-arm checks</p>
<ul>
<li>Range: 100 900</li>
</ul>


<h2>Compass enable/disable (Helicopter:MAG_ENABLE)</h2>

<p>Setting this to Enabled(1) will enable the compass. Setting this to Disabled(0) will disable the compass</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Super Simple Mode (Helicopter:SUPER_SIMPLE)</h2>

<p>Bitmask to enable Super Simple mode for some flight modes. Setting this to Disabled(0) will disable Super Simple Mode</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Mode1</td></tr>
<tr><td>2</td><td>Mode2</td></tr>
<tr><td>3</td><td>Mode1+2</td></tr>
<tr><td>4</td><td>Mode3</td></tr>
<tr><td>5</td><td>Mode1+3</td></tr>
<tr><td>6</td><td>Mode2+3</td></tr>
<tr><td>7</td><td>Mode1+2+3</td></tr>
<tr><td>8</td><td>Mode4</td></tr>
<tr><td>9</td><td>Mode1+4</td></tr>
<tr><td>10</td><td>Mode2+4</td></tr>
<tr><td>11</td><td>Mode1+2+4</td></tr>
<tr><td>12</td><td>Mode3+4</td></tr>
<tr><td>13</td><td>Mode1+3+4</td></tr>
<tr><td>14</td><td>Mode2+3+4</td></tr>
<tr><td>15</td><td>Mode1+2+3+4</td></tr>
<tr><td>16</td><td>Mode5</td></tr>
<tr><td>17</td><td>Mode1+5</td></tr>
<tr><td>18</td><td>Mode2+5</td></tr>
<tr><td>19</td><td>Mode1+2+5</td></tr>
<tr><td>20</td><td>Mode3+5</td></tr>
<tr><td>21</td><td>Mode1+3+5</td></tr>
<tr><td>22</td><td>Mode2+3+5</td></tr>
<tr><td>23</td><td>Mode1+2+3+5</td></tr>
<tr><td>24</td><td>Mode4+5</td></tr>
<tr><td>25</td><td>Mode1+4+5</td></tr>
<tr><td>26</td><td>Mode2+4+5</td></tr>
<tr><td>27</td><td>Mode1+2+4+5</td></tr>
<tr><td>28</td><td>Mode3+4+5</td></tr>
<tr><td>29</td><td>Mode1+3+4+5</td></tr>
<tr><td>30</td><td>Mode2+3+4+5</td></tr>
<tr><td>31</td><td>Mode1+2+3+4+5</td></tr>
<tr><td>32</td><td>Mode6</td></tr>
<tr><td>33</td><td>Mode1+6</td></tr>
<tr><td>34</td><td>Mode2+6</td></tr>
<tr><td>35</td><td>Mode1+2+6</td></tr>
<tr><td>36</td><td>Mode3+6</td></tr>
<tr><td>37</td><td>Mode1+3+6</td></tr>
<tr><td>38</td><td>Mode2+3+6</td></tr>
<tr><td>39</td><td>Mode1+2+3+6</td></tr>
<tr><td>40</td><td>Mode4+6</td></tr>
<tr><td>41</td><td>Mode1+4+6</td></tr>
<tr><td>42</td><td>Mode2+4+6</td></tr>
<tr><td>43</td><td>Mode1+2+4+6</td></tr>
<tr><td>44</td><td>Mode3+4+6</td></tr>
<tr><td>45</td><td>Mode1+3+4+6</td></tr>
<tr><td>46</td><td>Mode2+3+4+6</td></tr>
<tr><td>47</td><td>Mode1+2+3+4+6</td></tr>
<tr><td>48</td><td>Mode5+6</td></tr>
<tr><td>49</td><td>Mode1+5+6</td></tr>
<tr><td>50</td><td>Mode2+5+6</td></tr>
<tr><td>51</td><td>Mode1+2+5+6</td></tr>
<tr><td>52</td><td>Mode3+5+6</td></tr>
<tr><td>53</td><td>Mode1+3+5+6</td></tr>
<tr><td>54</td><td>Mode2+3+5+6</td></tr>
<tr><td>55</td><td>Mode1+2+3+5+6</td></tr>
<tr><td>56</td><td>Mode4+5+6</td></tr>
<tr><td>57</td><td>Mode1+4+5+6</td></tr>
<tr><td>58</td><td>Mode2+4+5+6</td></tr>
<tr><td>59</td><td>Mode1+2+4+5+6</td></tr>
<tr><td>60</td><td>Mode3+4+5+6</td></tr>
<tr><td>61</td><td>Mode1+3+4+5+6</td></tr>
<tr><td>62</td><td>Mode2+3+4+5+6</td></tr>
<tr><td>63</td><td>Mode1+2+3+4+5+6</td></tr>
</table>
</ul>


<h2>Yaw behaviour during missions (Helicopter:WP_YAW_BEHAVIOR)</h2>

<p>Determines how the autopilot controls the yaw during missions and RTL</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Never change yaw</td></tr>
<tr><td> 1</td><td>Face next waypoint</td></tr>
<tr><td> 2</td><td>Face next waypoint except RTL</td></tr>
<tr><td> 3</td><td>Face along GPS course</td></tr>
</table>
</ul>


<h2>Land speed (Helicopter:LAND_SPEED)</h2>

<p>The descent speed for the final stage of landing in cm/s</p>
<ul>
<li>Range: 30 200</li>
<li>Increment: 10</li>
<li>Units: centimeters per second</li>
</ul>


<h2>Land speed high (Helicopter:LAND_SPEED_HIGH)</h2>

<p>The descent speed for the first stage of landing in cm/s. If this is zero then WPNAV_SPEED_DN is used</p>
<ul>
<li>Range: 0 500</li>
<li>Increment: 10</li>
<li>Units: centimeters per second</li>
</ul>


<h2>Pilot maximum vertical speed ascending (Helicopter:PILOT_SPEED_UP)</h2>

<p>The maximum vertical ascending velocity the pilot may request in cm/s</p>
<ul>
<li>Range: 50 500</li>
<li>Increment: 10</li>
<li>Units: centimeters per second</li>
</ul>


<h2>Pilot vertical acceleration (Helicopter:PILOT_ACCEL_Z)</h2>

<p>The vertical acceleration used when pilot is controlling the altitude</p>
<ul>
<li>Range: 50 500</li>
<li>Increment: 10</li>
<li>Units: centimeters per square second</li>
</ul>


<h2>Throttle Failsafe Enable (Helicopter:FS_THR_ENABLE)</h2>

<p>The throttle failsafe allows you to configure a software failsafe activated by a setting on the throttle input channel</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled always RTL</td></tr>
<tr><td>2</td><td>Enabled Continue with Mission in Auto Mode</td></tr>
<tr><td>3</td><td>Enabled always Land</td></tr>
<tr><td>4</td><td>Enabled always SmartRTL or RTL</td></tr>
<tr><td>5</td><td>Enabled always SmartRTL or Land</td></tr>
</table>
</ul>


<h2>Throttle Failsafe Value (Helicopter:FS_THR_VALUE)</h2>

<p>The PWM level in microseconds on channel 3 below which throttle failsafe triggers</p>
<ul>
<li>Range: 925 1100</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Throttle deadzone (Helicopter:THR_DZ)</h2>

<p>The deadzone above and below mid throttle in PWM microseconds. Used in AltHold, Loiter, PosHold flight modes</p>
<ul>
<li>Range: 0 300</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Flight Mode 1 (Helicopter:FLTMODE1)</h2>

<p>Flight mode when Channel 5 pwm is &lt;= 1230</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Stabilize</td></tr>
<tr><td>1</td><td>Acro</td></tr>
<tr><td>2</td><td>AltHold</td></tr>
<tr><td>3</td><td>Auto</td></tr>
<tr><td>4</td><td>Guided</td></tr>
<tr><td>5</td><td>Loiter</td></tr>
<tr><td>6</td><td>RTL</td></tr>
<tr><td>7</td><td>Circle</td></tr>
<tr><td>9</td><td>Land</td></tr>
<tr><td>11</td><td>Drift</td></tr>
<tr><td>13</td><td>Sport</td></tr>
<tr><td>14</td><td>Flip</td></tr>
<tr><td>15</td><td>AutoTune</td></tr>
<tr><td>16</td><td>PosHold</td></tr>
<tr><td>17</td><td>Brake</td></tr>
<tr><td>18</td><td>Throw</td></tr>
<tr><td>19</td><td>Avoid_ADSB</td></tr>
<tr><td>20</td><td>Guided_NoGPS</td></tr>
<tr><td>21</td><td>Smart_RTL</td></tr>
<tr><td>22</td><td>FlowHold</td></tr>
<tr><td>23</td><td>Follow</td></tr>
</table>
</ul>


<h2>Flight Mode 2 (Helicopter:FLTMODE2)</h2>

<p>Flight mode when Channel 5 pwm is &gt;1230, &lt;= 1360</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Stabilize</td></tr>
<tr><td>1</td><td>Acro</td></tr>
<tr><td>2</td><td>AltHold</td></tr>
<tr><td>3</td><td>Auto</td></tr>
<tr><td>4</td><td>Guided</td></tr>
<tr><td>5</td><td>Loiter</td></tr>
<tr><td>6</td><td>RTL</td></tr>
<tr><td>7</td><td>Circle</td></tr>
<tr><td>9</td><td>Land</td></tr>
<tr><td>11</td><td>Drift</td></tr>
<tr><td>13</td><td>Sport</td></tr>
<tr><td>14</td><td>Flip</td></tr>
<tr><td>15</td><td>AutoTune</td></tr>
<tr><td>16</td><td>PosHold</td></tr>
<tr><td>17</td><td>Brake</td></tr>
<tr><td>18</td><td>Throw</td></tr>
<tr><td>19</td><td>Avoid_ADSB</td></tr>
<tr><td>20</td><td>Guided_NoGPS</td></tr>
<tr><td>21</td><td>Smart_RTL</td></tr>
<tr><td>22</td><td>FlowHold</td></tr>
<tr><td>23</td><td>Follow</td></tr>
</table>
</ul>


<h2>Flight Mode 3 (Helicopter:FLTMODE3)</h2>

<p>Flight mode when Channel 5 pwm is &gt;1360, &lt;= 1490</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Stabilize</td></tr>
<tr><td>1</td><td>Acro</td></tr>
<tr><td>2</td><td>AltHold</td></tr>
<tr><td>3</td><td>Auto</td></tr>
<tr><td>4</td><td>Guided</td></tr>
<tr><td>5</td><td>Loiter</td></tr>
<tr><td>6</td><td>RTL</td></tr>
<tr><td>7</td><td>Circle</td></tr>
<tr><td>9</td><td>Land</td></tr>
<tr><td>11</td><td>Drift</td></tr>
<tr><td>13</td><td>Sport</td></tr>
<tr><td>14</td><td>Flip</td></tr>
<tr><td>15</td><td>AutoTune</td></tr>
<tr><td>16</td><td>PosHold</td></tr>
<tr><td>17</td><td>Brake</td></tr>
<tr><td>18</td><td>Throw</td></tr>
<tr><td>19</td><td>Avoid_ADSB</td></tr>
<tr><td>20</td><td>Guided_NoGPS</td></tr>
<tr><td>21</td><td>Smart_RTL</td></tr>
<tr><td>22</td><td>FlowHold</td></tr>
<tr><td>23</td><td>Follow</td></tr>
</table>
</ul>


<h2>Flight Mode 4 (Helicopter:FLTMODE4)</h2>

<p>Flight mode when Channel 5 pwm is &gt;1490, &lt;= 1620</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Stabilize</td></tr>
<tr><td>1</td><td>Acro</td></tr>
<tr><td>2</td><td>AltHold</td></tr>
<tr><td>3</td><td>Auto</td></tr>
<tr><td>4</td><td>Guided</td></tr>
<tr><td>5</td><td>Loiter</td></tr>
<tr><td>6</td><td>RTL</td></tr>
<tr><td>7</td><td>Circle</td></tr>
<tr><td>9</td><td>Land</td></tr>
<tr><td>11</td><td>Drift</td></tr>
<tr><td>13</td><td>Sport</td></tr>
<tr><td>14</td><td>Flip</td></tr>
<tr><td>15</td><td>AutoTune</td></tr>
<tr><td>16</td><td>PosHold</td></tr>
<tr><td>17</td><td>Brake</td></tr>
<tr><td>18</td><td>Throw</td></tr>
<tr><td>19</td><td>Avoid_ADSB</td></tr>
<tr><td>20</td><td>Guided_NoGPS</td></tr>
<tr><td>21</td><td>Smart_RTL</td></tr>
<tr><td>22</td><td>FlowHold</td></tr>
<tr><td>23</td><td>Follow</td></tr>
</table>
</ul>


<h2>Flight Mode 5 (Helicopter:FLTMODE5)</h2>

<p>Flight mode when Channel 5 pwm is &gt;1620, &lt;= 1749</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Stabilize</td></tr>
<tr><td>1</td><td>Acro</td></tr>
<tr><td>2</td><td>AltHold</td></tr>
<tr><td>3</td><td>Auto</td></tr>
<tr><td>4</td><td>Guided</td></tr>
<tr><td>5</td><td>Loiter</td></tr>
<tr><td>6</td><td>RTL</td></tr>
<tr><td>7</td><td>Circle</td></tr>
<tr><td>9</td><td>Land</td></tr>
<tr><td>11</td><td>Drift</td></tr>
<tr><td>13</td><td>Sport</td></tr>
<tr><td>14</td><td>Flip</td></tr>
<tr><td>15</td><td>AutoTune</td></tr>
<tr><td>16</td><td>PosHold</td></tr>
<tr><td>17</td><td>Brake</td></tr>
<tr><td>18</td><td>Throw</td></tr>
<tr><td>19</td><td>Avoid_ADSB</td></tr>
<tr><td>20</td><td>Guided_NoGPS</td></tr>
<tr><td>21</td><td>Smart_RTL</td></tr>
<tr><td>22</td><td>FlowHold</td></tr>
<tr><td>23</td><td>Follow</td></tr>
</table>
</ul>


<h2>Flight Mode 6 (Helicopter:FLTMODE6)</h2>

<p>Flight mode when Channel 5 pwm is &gt;=1750</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Stabilize</td></tr>
<tr><td>1</td><td>Acro</td></tr>
<tr><td>2</td><td>AltHold</td></tr>
<tr><td>3</td><td>Auto</td></tr>
<tr><td>4</td><td>Guided</td></tr>
<tr><td>5</td><td>Loiter</td></tr>
<tr><td>6</td><td>RTL</td></tr>
<tr><td>7</td><td>Circle</td></tr>
<tr><td>9</td><td>Land</td></tr>
<tr><td>11</td><td>Drift</td></tr>
<tr><td>13</td><td>Sport</td></tr>
<tr><td>14</td><td>Flip</td></tr>
<tr><td>15</td><td>AutoTune</td></tr>
<tr><td>16</td><td>PosHold</td></tr>
<tr><td>17</td><td>Brake</td></tr>
<tr><td>18</td><td>Throw</td></tr>
<tr><td>19</td><td>Avoid_ADSB</td></tr>
<tr><td>20</td><td>Guided_NoGPS</td></tr>
<tr><td>21</td><td>Smart_RTL</td></tr>
<tr><td>22</td><td>FlowHold</td></tr>
<tr><td>23</td><td>Follow</td></tr>
</table>
</ul>


<h2>Flightmode channel (Helicopter:FLTMODE_CH)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC Channel to use for flight mode control</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>5</td><td>Channel5</td></tr>
<tr><td>6</td><td>Channel6</td></tr>
<tr><td>7</td><td>Channel7</td></tr>
<tr><td>8</td><td>Channel8</td></tr>
</table>
</ul>


<h2>Simple mode bitmask (Helicopter:SIMPLE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Bitmask which holds which flight modes use simple heading mode (eg bit 0 = 1 means Flight Mode 0 uses simple mode)</p>
<ul>
</ul>


<h2>Log bitmask (Helicopter:LOG_BITMASK)</h2>

<p>4 byte bitmap of log types to enable</p>
<ul>
<li>Bitmask: 0:ATTITUDE_FAST,1:ATTITUDE_MED,2:GPS,3:PM,4:CTUN,5:NTUN,6:RCIN,7:IMU,8:CMD,9:CURRENT,10:RCOUT,11:OPTFLOW,12:PID,13:COMPASS,14:INAV,15:CAMERA,17:MOTBATT,18:IMU_FAST,19:IMU_RAW</li>
<table><th>Value</th><th>Meaning</th>
<tr><td>830</td><td>Default</td></tr>
<tr><td>894</td><td>Default+RCIN</td></tr>
<tr><td>958</td><td>Default+IMU</td></tr>
<tr><td>1854</td><td>Default+Motors</td></tr>
<tr><td>-6146</td><td>NearlyAll-AC315</td></tr>
<tr><td>45054</td><td>NearlyAll</td></tr>
<tr><td>131071</td><td>All+FastATT</td></tr>
<tr><td>262142</td><td>All+MotBatt</td></tr>
<tr><td>393214</td><td>All+FastIMU</td></tr>
<tr><td>397310</td><td>All+FastIMU+PID</td></tr>
<tr><td>655358</td><td>All+FullIMU</td></tr>
<tr><td>0</td><td>Disabled</td></tr>
</table>
</ul>


<h2>ESC Calibration (Helicopter:ESC_CALIBRATION)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Controls whether ArduCopter will enter ESC calibration on the next restart.  Do not adjust this parameter manually.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal Start-up</td></tr>
<tr><td> 1</td><td>Start-up in ESC Calibration mode if throttle high</td></tr>
<tr><td> 2</td><td>Start-up in ESC Calibration mode regardless of throttle</td></tr>
<tr><td> 3</td><td>Start-up and automatically calibrate ESCs</td></tr>
<tr><td> 9</td><td>Disabled</td></tr>
</table>
</ul>


<h2>Channel 6 Tuning (Helicopter:TUNE)</h2>

<p>Controls which parameters (normally PID gains) are being tuned with transmitter's channel 6 knob</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>Stab Roll/Pitch kP</td></tr>
<tr><td>4</td><td>Rate Roll/Pitch kP</td></tr>
<tr><td>5</td><td>Rate Roll/Pitch kI</td></tr>
<tr><td>21</td><td>Rate Roll/Pitch kD</td></tr>
<tr><td>3</td><td>Stab Yaw kP</td></tr>
<tr><td>6</td><td>Rate Yaw kP</td></tr>
<tr><td>26</td><td>Rate Yaw kD</td></tr>
<tr><td>56</td><td>Rate Yaw Filter</td></tr>
<tr><td>55</td><td>Motor Yaw Headroom</td></tr>
<tr><td>14</td><td>AltHold kP</td></tr>
<tr><td>7</td><td>Throttle Rate kP</td></tr>
<tr><td>34</td><td>Throttle Accel kP</td></tr>
<tr><td>35</td><td>Throttle Accel kI</td></tr>
<tr><td>36</td><td>Throttle Accel kD</td></tr>
<tr><td>12</td><td>Loiter Pos kP</td></tr>
<tr><td>22</td><td>Velocity XY kP</td></tr>
<tr><td>28</td><td>Velocity XY kI</td></tr>
<tr><td>10</td><td>WP Speed</td></tr>
<tr><td>25</td><td>Acro RollPitch kP</td></tr>
<tr><td>40</td><td>Acro Yaw kP</td></tr>
<tr><td>45</td><td>RC Feel</td></tr>
<tr><td>13</td><td>Heli Ext Gyro</td></tr>
<tr><td>38</td><td>Declination</td></tr>
<tr><td>39</td><td>Circle Rate</td></tr>
<tr><td>41</td><td>RangeFinder Gain</td></tr>
<tr><td>46</td><td>Rate Pitch kP</td></tr>
<tr><td>47</td><td>Rate Pitch kI</td></tr>
<tr><td>48</td><td>Rate Pitch kD</td></tr>
<tr><td>49</td><td>Rate Roll kP</td></tr>
<tr><td>50</td><td>Rate Roll kI</td></tr>
<tr><td>51</td><td>Rate Roll kD</td></tr>
<tr><td>52</td><td>Rate Pitch FF</td></tr>
<tr><td>53</td><td>Rate Roll FF</td></tr>
<tr><td>54</td><td>Rate Yaw FF</td></tr>
<tr><td>57</td><td>Winch</td></tr>
</table>
</ul>


<h2>Tuning minimum (Helicopter:TUNE_LOW)</h2>

<p>The minimum value that will be applied to the parameter currently being tuned with the transmitter's channel 6 knob</p>
<ul>
<li>Range: 0 32767</li>
</ul>


<h2>Tuning maximum (Helicopter:TUNE_HIGH)</h2>

<p>The maximum value that will be applied to the parameter currently being tuned with the transmitter's channel 6 knob</p>
<ul>
<li>Range: 0 32767</li>
</ul>


<h2>Frame Type (+, X, V, etc) (Helicopter:FRAME_TYPE)</h2>

<p>Controls motor mixing for multicopters.  Not used for Tri or Traditional Helicopters.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Plus</td></tr>
<tr><td> 1</td><td>X</td></tr>
<tr><td> 2</td><td>V</td></tr>
<tr><td> 3</td><td>H</td></tr>
<tr><td> 4</td><td>V-Tail</td></tr>
<tr><td> 5</td><td>A-Tail</td></tr>
<tr><td> 10</td><td>Y6B</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Channel 7 option (Helicopter:CH7_OPT)</h2>

<p>Select which function is performed when CH7 is above 1800 pwm</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Do Nothing</td></tr>
<tr><td> 2</td><td>Flip</td></tr>
<tr><td> 3</td><td>Simple Mode</td></tr>
<tr><td> 4</td><td>RTL</td></tr>
<tr><td> 5</td><td>Save Trim</td></tr>
<tr><td> 7</td><td>Save WP</td></tr>
<tr><td> 9</td><td>Camera Trigger</td></tr>
<tr><td> 10</td><td>RangeFinder</td></tr>
<tr><td> 11</td><td>Fence</td></tr>
<tr><td> 13</td><td>Super Simple Mode</td></tr>
<tr><td> 14</td><td>Acro Trainer</td></tr>
<tr><td> 15</td><td>Sprayer</td></tr>
<tr><td> 16</td><td>Auto</td></tr>
<tr><td> 17</td><td>AutoTune</td></tr>
<tr><td> 18</td><td>Land</td></tr>
<tr><td> 19</td><td>Gripper</td></tr>
<tr><td> 21</td><td>Parachute Enable</td></tr>
<tr><td> 22</td><td>Parachute Release</td></tr>
<tr><td> 23</td><td>Parachute 3pos</td></tr>
<tr><td> 24</td><td>Auto Mission Reset</td></tr>
<tr><td> 25</td><td>AttCon Feed Forward</td></tr>
<tr><td> 26</td><td>AttCon Accel Limits</td></tr>
<tr><td> 27</td><td>Retract Mount</td></tr>
<tr><td> 28</td><td>Relay On/Off</td></tr>
<tr><td> 34</td><td>Relay2 On/Off</td></tr>
<tr><td> 35</td><td>Relay3 On/Off</td></tr>
<tr><td> 36</td><td>Relay4 On/Off</td></tr>
<tr><td> 29</td><td>Landing Gear</td></tr>
<tr><td> 30</td><td>Lost Copter Sound</td></tr>
<tr><td> 31</td><td>Motor Emergency Stop</td></tr>
<tr><td> 32</td><td>Motor Interlock</td></tr>
<tr><td> 33</td><td>Brake</td></tr>
<tr><td> 37</td><td>Throw</td></tr>
<tr><td> 38</td><td>ADSB-Avoidance</td></tr>
<tr><td> 39</td><td>PrecLoiter</td></tr>
<tr><td> 40</td><td>Object Avoidance</td></tr>
<tr><td> 41</td><td>ArmDisarm</td></tr>
<tr><td> 42</td><td>SmartRTL</td></tr>
<tr><td> 43</td><td>Governor</td></tr>
<tr><td> 44</td><td>Winch Enable</td></tr>
<tr><td> 45</td><td>WinchControl</td></tr>
<tr><td> 100</td><td> KillIMU1</td></tr>
<tr><td> 101</td><td> KillIMU2</td></tr>
</table>
</ul>


<h2>Channel 8 option (Helicopter:CH8_OPT)</h2>

<p>Select which function is performed when CH8 is above 1800 pwm</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Do Nothing</td></tr>
<tr><td> 2</td><td>Flip</td></tr>
<tr><td> 3</td><td>Simple Mode</td></tr>
<tr><td> 4</td><td>RTL</td></tr>
<tr><td> 5</td><td>Save Trim</td></tr>
<tr><td> 7</td><td>Save WP</td></tr>
<tr><td> 9</td><td>Camera Trigger</td></tr>
<tr><td> 10</td><td>RangeFinder</td></tr>
<tr><td> 11</td><td>Fence</td></tr>
<tr><td> 13</td><td>Super Simple Mode</td></tr>
<tr><td> 14</td><td>Acro Trainer</td></tr>
<tr><td> 15</td><td>Sprayer</td></tr>
<tr><td> 16</td><td>Auto</td></tr>
<tr><td> 17</td><td>AutoTune</td></tr>
<tr><td> 18</td><td>Land</td></tr>
<tr><td> 19</td><td>Gripper</td></tr>
<tr><td> 21</td><td>Parachute Enable</td></tr>
<tr><td> 22</td><td>Parachute Release</td></tr>
<tr><td> 23</td><td>Parachute 3pos</td></tr>
<tr><td> 24</td><td>Auto Mission Reset</td></tr>
<tr><td> 25</td><td>AttCon Feed Forward</td></tr>
<tr><td> 26</td><td>AttCon Accel Limits</td></tr>
<tr><td> 27</td><td>Retract Mount</td></tr>
<tr><td> 28</td><td>Relay On/Off</td></tr>
<tr><td> 34</td><td>Relay2 On/Off</td></tr>
<tr><td> 35</td><td>Relay3 On/Off</td></tr>
<tr><td> 36</td><td>Relay4 On/Off</td></tr>
<tr><td> 29</td><td>Landing Gear</td></tr>
<tr><td> 30</td><td>Lost Copter Sound</td></tr>
<tr><td> 31</td><td>Motor Emergency Stop</td></tr>
<tr><td> 32</td><td>Motor Interlock</td></tr>
<tr><td> 33</td><td>Brake</td></tr>
<tr><td> 37</td><td>Throw</td></tr>
<tr><td> 38</td><td>ADSB-Avoidance</td></tr>
<tr><td> 39</td><td>PrecLoiter</td></tr>
<tr><td> 40</td><td>Object Avoidance</td></tr>
<tr><td> 41</td><td>ArmDisarm</td></tr>
<tr><td> 42</td><td>SmartRTL</td></tr>
<tr><td> 43</td><td>Governor</td></tr>
<tr><td> 44</td><td>Winch Enable</td></tr>
<tr><td> 45</td><td>WinchControl</td></tr>
<tr><td> 100</td><td> KillIMU1</td></tr>
<tr><td> 101</td><td> KillIMU2</td></tr>
</table>
</ul>


<h2>Channel 9 option (Helicopter:CH9_OPT)</h2>

<p>Select which function is performed when CH9 is above 1800 pwm</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Do Nothing</td></tr>
<tr><td> 2</td><td>Flip</td></tr>
<tr><td> 3</td><td>Simple Mode</td></tr>
<tr><td> 4</td><td>RTL</td></tr>
<tr><td> 5</td><td>Save Trim</td></tr>
<tr><td> 7</td><td>Save WP</td></tr>
<tr><td> 9</td><td>Camera Trigger</td></tr>
<tr><td> 10</td><td>RangeFinder</td></tr>
<tr><td> 11</td><td>Fence</td></tr>
<tr><td> 13</td><td>Super Simple Mode</td></tr>
<tr><td> 14</td><td>Acro Trainer</td></tr>
<tr><td> 15</td><td>Sprayer</td></tr>
<tr><td> 16</td><td>Auto</td></tr>
<tr><td> 17</td><td>AutoTune</td></tr>
<tr><td> 18</td><td>Land</td></tr>
<tr><td> 19</td><td>Gripper</td></tr>
<tr><td> 21</td><td>Parachute Enable</td></tr>
<tr><td> 22</td><td>Parachute Release</td></tr>
<tr><td> 23</td><td>Parachute 3pos</td></tr>
<tr><td> 24</td><td>Auto Mission Reset</td></tr>
<tr><td> 25</td><td>AttCon Feed Forward</td></tr>
<tr><td> 26</td><td>AttCon Accel Limits</td></tr>
<tr><td> 27</td><td>Retract Mount</td></tr>
<tr><td> 28</td><td>Relay On/Off</td></tr>
<tr><td> 34</td><td>Relay2 On/Off</td></tr>
<tr><td> 35</td><td>Relay3 On/Off</td></tr>
<tr><td> 36</td><td>Relay4 On/Off</td></tr>
<tr><td> 29</td><td>Landing Gear</td></tr>
<tr><td> 30</td><td>Lost Copter Sound</td></tr>
<tr><td> 31</td><td>Motor Emergency Stop</td></tr>
<tr><td> 32</td><td>Motor Interlock</td></tr>
<tr><td> 33</td><td>Brake</td></tr>
<tr><td> 37</td><td>Throw</td></tr>
<tr><td> 38</td><td>ADSB-Avoidance</td></tr>
<tr><td> 39</td><td>PrecLoiter</td></tr>
<tr><td> 40</td><td>Object Avoidance</td></tr>
<tr><td> 41</td><td>ArmDisarm</td></tr>
<tr><td> 42</td><td>SmartRTL</td></tr>
<tr><td> 43</td><td>Governor</td></tr>
<tr><td> 44</td><td>Winch Enable</td></tr>
<tr><td> 45</td><td>WinchControl</td></tr>
<tr><td> 100</td><td> KillIMU1</td></tr>
<tr><td> 101</td><td> KillIMU2</td></tr>
</table>
</ul>


<h2>Channel 10 option (Helicopter:CH10_OPT)</h2>

<p>Select which function is performed when CH10 is above 1800 pwm</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Do Nothing</td></tr>
<tr><td> 2</td><td>Flip</td></tr>
<tr><td> 3</td><td>Simple Mode</td></tr>
<tr><td> 4</td><td>RTL</td></tr>
<tr><td> 5</td><td>Save Trim</td></tr>
<tr><td> 7</td><td>Save WP</td></tr>
<tr><td> 9</td><td>Camera Trigger</td></tr>
<tr><td> 10</td><td>RangeFinder</td></tr>
<tr><td> 11</td><td>Fence</td></tr>
<tr><td> 13</td><td>Super Simple Mode</td></tr>
<tr><td> 14</td><td>Acro Trainer</td></tr>
<tr><td> 15</td><td>Sprayer</td></tr>
<tr><td> 16</td><td>Auto</td></tr>
<tr><td> 17</td><td>AutoTune</td></tr>
<tr><td> 18</td><td>Land</td></tr>
<tr><td> 19</td><td>Gripper</td></tr>
<tr><td> 21</td><td>Parachute Enable</td></tr>
<tr><td> 22</td><td>Parachute Release</td></tr>
<tr><td> 23</td><td>Parachute 3pos</td></tr>
<tr><td> 24</td><td>Auto Mission Reset</td></tr>
<tr><td> 25</td><td>AttCon Feed Forward</td></tr>
<tr><td> 26</td><td>AttCon Accel Limits</td></tr>
<tr><td> 27</td><td>Retract Mount</td></tr>
<tr><td> 28</td><td>Relay On/Off</td></tr>
<tr><td> 34</td><td>Relay2 On/Off</td></tr>
<tr><td> 35</td><td>Relay3 On/Off</td></tr>
<tr><td> 36</td><td>Relay4 On/Off</td></tr>
<tr><td> 29</td><td>Landing Gear</td></tr>
<tr><td> 30</td><td>Lost Copter Sound</td></tr>
<tr><td> 31</td><td>Motor Emergency Stop</td></tr>
<tr><td> 32</td><td>Motor Interlock</td></tr>
<tr><td> 33</td><td>Brake</td></tr>
<tr><td> 37</td><td>Throw</td></tr>
<tr><td> 38</td><td>ADSB-Avoidance</td></tr>
<tr><td> 39</td><td>PrecLoiter</td></tr>
<tr><td> 40</td><td>Object Avoidance</td></tr>
<tr><td> 41</td><td>ArmDisarm</td></tr>
<tr><td> 42</td><td>SmartRTL</td></tr>
<tr><td> 43</td><td>Governor</td></tr>
<tr><td> 44</td><td>Winch Enable</td></tr>
<tr><td> 45</td><td>WinchControl</td></tr>
<tr><td> 100</td><td> KillIMU1</td></tr>
<tr><td> 101</td><td> KillIMU2</td></tr>
</table>
</ul>


<h2>Channel 11 option (Helicopter:CH11_OPT)</h2>

<p>Select which function is performed when CH11 is above 1800 pwm</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Do Nothing</td></tr>
<tr><td> 2</td><td>Flip</td></tr>
<tr><td> 3</td><td>Simple Mode</td></tr>
<tr><td> 4</td><td>RTL</td></tr>
<tr><td> 5</td><td>Save Trim</td></tr>
<tr><td> 7</td><td>Save WP</td></tr>
<tr><td> 9</td><td>Camera Trigger</td></tr>
<tr><td> 10</td><td>RangeFinder</td></tr>
<tr><td> 11</td><td>Fence</td></tr>
<tr><td> 13</td><td>Super Simple Mode</td></tr>
<tr><td> 14</td><td>Acro Trainer</td></tr>
<tr><td> 15</td><td>Sprayer</td></tr>
<tr><td> 16</td><td>Auto</td></tr>
<tr><td> 17</td><td>AutoTune</td></tr>
<tr><td> 18</td><td>Land</td></tr>
<tr><td> 19</td><td>Gripper</td></tr>
<tr><td> 21</td><td>Parachute Enable</td></tr>
<tr><td> 22</td><td>Parachute Release</td></tr>
<tr><td> 23</td><td>Parachute 3pos</td></tr>
<tr><td> 24</td><td>Auto Mission Reset</td></tr>
<tr><td> 25</td><td>AttCon Feed Forward</td></tr>
<tr><td> 26</td><td>AttCon Accel Limits</td></tr>
<tr><td> 27</td><td>Retract Mount</td></tr>
<tr><td> 28</td><td>Relay On/Off</td></tr>
<tr><td> 34</td><td>Relay2 On/Off</td></tr>
<tr><td> 35</td><td>Relay3 On/Off</td></tr>
<tr><td> 36</td><td>Relay4 On/Off</td></tr>
<tr><td> 29</td><td>Landing Gear</td></tr>
<tr><td> 30</td><td>Lost Copter Sound</td></tr>
<tr><td> 31</td><td>Motor Emergency Stop</td></tr>
<tr><td> 32</td><td>Motor Interlock</td></tr>
<tr><td> 33</td><td>Brake</td></tr>
<tr><td> 37</td><td>Throw</td></tr>
<tr><td> 38</td><td>ADSB-Avoidance</td></tr>
<tr><td> 39</td><td>PrecLoiter</td></tr>
<tr><td> 40</td><td>Object Avoidance</td></tr>
<tr><td> 41</td><td>ArmDisarm</td></tr>
<tr><td> 42</td><td>SmartRTL</td></tr>
<tr><td> 43</td><td>Governor</td></tr>
<tr><td> 44</td><td>Winch Enable</td></tr>
<tr><td> 45</td><td>WinchControl</td></tr>
<tr><td> 100</td><td> KillIMU1</td></tr>
<tr><td> 101</td><td> KillIMU2</td></tr>
</table>
</ul>


<h2>Channel 12 option (Helicopter:CH12_OPT)</h2>

<p>Select which function is performed when CH12 is above 1800 pwm</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Do Nothing</td></tr>
<tr><td> 2</td><td>Flip</td></tr>
<tr><td> 3</td><td>Simple Mode</td></tr>
<tr><td> 4</td><td>RTL</td></tr>
<tr><td> 5</td><td>Save Trim</td></tr>
<tr><td> 7</td><td>Save WP</td></tr>
<tr><td> 9</td><td>Camera Trigger</td></tr>
<tr><td> 10</td><td>RangeFinder</td></tr>
<tr><td> 11</td><td>Fence</td></tr>
<tr><td> 13</td><td>Super Simple Mode</td></tr>
<tr><td> 14</td><td>Acro Trainer</td></tr>
<tr><td> 15</td><td>Sprayer</td></tr>
<tr><td> 16</td><td>Auto</td></tr>
<tr><td> 17</td><td>AutoTune</td></tr>
<tr><td> 18</td><td>Land</td></tr>
<tr><td> 19</td><td>Gripper</td></tr>
<tr><td> 21</td><td>Parachute Enable</td></tr>
<tr><td> 22</td><td>Parachute Release</td></tr>
<tr><td> 23</td><td>Parachute 3pos</td></tr>
<tr><td> 24</td><td>Auto Mission Reset</td></tr>
<tr><td> 25</td><td>AttCon Feed Forward</td></tr>
<tr><td> 26</td><td>AttCon Accel Limits</td></tr>
<tr><td> 27</td><td>Retract Mount</td></tr>
<tr><td> 28</td><td>Relay On/Off</td></tr>
<tr><td> 34</td><td>Relay2 On/Off</td></tr>
<tr><td> 35</td><td>Relay3 On/Off</td></tr>
<tr><td> 36</td><td>Relay4 On/Off</td></tr>
<tr><td> 29</td><td>Landing Gear</td></tr>
<tr><td> 30</td><td>Lost Copter Sound</td></tr>
<tr><td> 31</td><td>Motor Emergency Stop</td></tr>
<tr><td> 32</td><td>Motor Interlock</td></tr>
<tr><td> 33</td><td>Brake</td></tr>
<tr><td> 37</td><td>Throw</td></tr>
<tr><td> 38</td><td>ADSB-Avoidance</td></tr>
<tr><td> 39</td><td>PrecLoiter</td></tr>
<tr><td> 40</td><td>Object Avoidance</td></tr>
<tr><td> 41</td><td>ArmDisarm</td></tr>
<tr><td> 42</td><td>SmartRTL</td></tr>
<tr><td> 43</td><td>Governor</td></tr>
<tr><td> 44</td><td>Winch Enable</td></tr>
<tr><td> 45</td><td>WinchControl</td></tr>
<tr><td> 100</td><td> KillIMU1</td></tr>
<tr><td> 101</td><td> KillIMU2</td></tr>
</table>
</ul>


<h2>Disarm delay (Helicopter:DISARM_DELAY)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Delay before automatic disarm in seconds. A value of zero disables auto disarm.</p>
<ul>
<li>Range: 0 127</li>
<li>Units: seconds</li>
</ul>


<h2>Angle Max (Helicopter:ANGLE_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Maximum lean angle in all flight modes</p>
<ul>
<li>Range: 1000 8000</li>
<li>Units: centidegrees</li>
</ul>


<h2>PosHold braking rate (Helicopter:PHLD_BRAKE_RATE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>PosHold flight mode's rotation rate during braking in deg/sec</p>
<ul>
<li>Range: 4 12</li>
<li>Units: degrees per second</li>
</ul>


<h2>PosHold braking angle max (Helicopter:PHLD_BRAKE_ANGLE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>PosHold flight mode's max lean angle during braking in centi-degrees</p>
<ul>
<li>Range: 2000 4500</li>
<li>Units: centidegrees</li>
</ul>


<h2>Land repositioning (Helicopter:LAND_REPOSITION)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Enables user input during LAND mode, the landing phase of RTL, and auto mode landings.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>No repositioning</td></tr>
<tr><td> 1</td><td>Repositioning</td></tr>
</table>
</ul>


<h2>EKF Failsafe Action (Helicopter:FS_EKF_ACTION)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Controls the action that will be taken when an EKF failsafe is invoked</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>1</td><td>Land</td></tr>
<tr><td> 2</td><td>AltHold</td></tr>
<tr><td> 3</td><td>Land even in Stabilize</td></tr>
</table>
</ul>


<h2>EKF failsafe variance threshold (Helicopter:FS_EKF_THRESH)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Allows setting the maximum acceptable compass and velocity variance</p>
<ul>
<li>Values: 0.6:Strict, 0.8:Default, 1.0:Relaxed</li>
</ul>


<h2>Crash check enable (Helicopter:FS_CRASH_CHECK)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This enables automatic crash checking. When enabled the motors will disarm if a crash is detected.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td> 1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>ESC Update Speed (Helicopter:RC_SPEED)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the speed in Hertz that your ESCs will receive updates</p>
<ul>
<li>Range: 50 490</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Acro Roll and Pitch P gain (Helicopter:ACRO_RP_P)</h2>

<p>Converts pilot roll and pitch into a desired rate of rotation in ACRO and SPORT mode.  Higher values mean faster rate of rotation.</p>
<ul>
<li>Range: 1 10</li>
</ul>


<h2>Acro Yaw P gain (Helicopter:ACRO_YAW_P)</h2>

<p>Converts pilot yaw input into a desired rate of rotation.  Higher values mean faster rate of rotation.</p>
<ul>
<li>Range: 1 10</li>
</ul>


<h2>Acro Balance Roll (Helicopter:ACRO_BAL_ROLL)</h2><em>Note: This parameter is for advanced users</em><br>

<p>rate at which roll angle returns to level in acro and sport mode.  A higher value causes the vehicle to return to level faster.</p>
<ul>
<li>Range: 0 3</li>
<li>Increment: 0.1</li>
</ul>


<h2>Acro Balance Pitch (Helicopter:ACRO_BAL_PITCH)</h2><em>Note: This parameter is for advanced users</em><br>

<p>rate at which pitch angle returns to level in acro and sport mode.  A higher value causes the vehicle to return to level faster.</p>
<ul>
<li>Range: 0 3</li>
<li>Increment: 0.1</li>
</ul>


<h2>Acro Trainer (Helicopter:ACRO_TRAINER)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Type of trainer used in acro mode</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Leveling</td></tr>
<tr><td>2</td><td>Leveling and Limited</td></tr>
</table>
</ul>


<h2>Acro Roll/Pitch Expo (Helicopter:ACRO_RP_EXPO)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Acro roll/pitch Expo to allow faster rotation when stick at edges</p>
<ul>
<li>Range: -0.5 1.0</li>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>0.1</td><td>Very Low</td></tr>
<tr><td>0.2</td><td>Low</td></tr>
<tr><td>0.3</td><td>Medium</td></tr>
<tr><td>0.4</td><td>High</td></tr>
<tr><td>0.5</td><td>Very High</td></tr>
</table>
</ul>


<h2>Autotune axis bitmask (Helicopter:AUTOTUNE_AXES)</h2>

<p>1-byte bitmap of axes to autotune</p>
<ul>
<li>Bitmask: 0:Roll,1:Pitch,2:Yaw</li>
<table><th>Value</th><th>Meaning</th>
<tr><td>7</td><td>All</td></tr>
<tr><td>1</td><td>Roll Only</td></tr>
<tr><td>2</td><td>Pitch Only</td></tr>
<tr><td>4</td><td>Yaw Only</td></tr>
<tr><td>3</td><td>Roll and Pitch</td></tr>
<tr><td>5</td><td>Roll and Yaw</td></tr>
<tr><td>6</td><td>Pitch and Yaw</td></tr>
</table>
</ul>


<h2>Autotune aggressiveness (Helicopter:AUTOTUNE_AGGR)</h2>

<p>Autotune aggressiveness. Defines the bounce back used to detect size of the D term.</p>
<ul>
<li>Range: 0.05 0.10</li>
</ul>


<h2>AutoTune minimum D (Helicopter:AUTOTUNE_MIN_D)</h2>

<p>Defines the minimum D gain</p>
<ul>
<li>Range: 0.001 0.006</li>
</ul>


<h2>Start motors before throwing is detected (Helicopter:THROW_MOT_START)</h2>

<p>Used by THROW mode. Controls whether motors will run at the speed set by THR_MIN or will be stopped when armed and waiting for the throw.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Stopped</td></tr>
<tr><td>1</td><td>Running</td></tr>
</table>
</ul>


<h2>Terrain Following use control (Helicopter:TERRAIN_FOLLOW)</h2>

<p>This enables terrain following for RTL and LAND flight modes. To use this option TERRAIN_ENABLE must be 1 and the GCS must  support sending terrain data to the aircraft.  In RTL the RTL_ALT will be considered a height above the terrain.  In LAND mode the vehicle will slow to LAND_SPEED 10m above terrain (instead of 10m above home).  This parameter does not affect AUTO and Guided which use a per-command flag to determine if the height is above-home, absolute or above-terrain.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Do Not Use in RTL and Land</td></tr>
<tr><td>1</td><td>Use in RTL and Land</td></tr>
</table>
</ul>


<h2>Minimum navigation altitude (Helicopter:WP_NAVALT_MIN)</h2>

<p>This is the altitude in meters above which for navigation can begin. This applies in auto takeoff and auto landing.</p>
<ul>
<li>Range: 0 5</li>
</ul>


<h2>Throw mode's follow up mode (Helicopter:THROW_NEXTMODE)</h2>

<p>Vehicle will switch to this mode after the throw is successfully completed.  Default is to stay in throw mode (18)</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>3</td><td>Auto</td></tr>
<tr><td>4</td><td>Guided</td></tr>
<tr><td>5</td><td>LOITER</td></tr>
<tr><td>6</td><td>RTL</td></tr>
<tr><td>9</td><td>Land</td></tr>
<tr><td>17</td><td>Brake</td></tr>
<tr><td>18</td><td>Throw</td></tr>
</table>
</ul>


<h2>Type of Type (Helicopter:THROW_TYPE)</h2>

<p>Used by THROW mode. Specifies whether Copter is thrown upward or dropped.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Upward Throw</td></tr>
<tr><td>1</td><td>Drop</td></tr>
</table>
</ul>


<h2>Ground Effect Compensation Enable/Disable (Helicopter:GND_EFFECT_COMP)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Ground Effect Compensation Enable/Disable</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Development options (Helicopter:DEV_OPTIONS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Bitmask of developer options. The meanings of the bit fields in this parameter may vary at any time. Developers should check the source code for current meaning</p>
<ul>
<li>Bitmask: 0:ADSBMavlinkProcessing,1:DevOptionVFR_HUDRelativeAlt</li>
</ul>


<h2>Acro Yaw Expo (Helicopter:ACRO_Y_EXPO)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Acro yaw expo to allow faster rotation when stick at edges</p>
<ul>
<li>Range: -0.5 1.0</li>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>0.1</td><td>Very Low</td></tr>
<tr><td>0.2</td><td>Low</td></tr>
<tr><td>0.3</td><td>Medium</td></tr>
<tr><td>0.4</td><td>High</td></tr>
<tr><td>0.5</td><td>Very High</td></tr>
</table>
</ul>


<h2>Acro Thr Mid (Helicopter:ACRO_THR_MID)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Acro Throttle Mid</p>
<ul>
<li>Range: 0 1</li>
</ul>


<h2>GCS sysid enforcement (Helicopter:SYSID_ENFORCE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This controls whether packets from other than the expected GCS system ID will be accepted</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>NotEnforced</td></tr>
<tr><td>1</td><td>Enforced</td></tr>
</table>
</ul>


<h2>Frame Class (Helicopter:FRAME_CLASS)</h2>

<p>Controls major frame class for multicopter component</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Undefined</td></tr>
<tr><td> 1</td><td>Quad</td></tr>
<tr><td> 2</td><td>Hexa</td></tr>
<tr><td> 3</td><td>Octa</td></tr>
<tr><td> 4</td><td>OctaQuad</td></tr>
<tr><td> 5</td><td>Y6</td></tr>
<tr><td> 6</td><td>Heli</td></tr>
<tr><td> 7</td><td>Tri</td></tr>
<tr><td> 8</td><td>SingleCopter</td></tr>
<tr><td> 9</td><td>CoaxCopter</td></tr>
<tr><td> 12</td><td>DodecaHexa</td></tr>
<tr><td> 13</td><td>HeliQuad</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Pilot maximum vertical speed descending (Helicopter:PILOT_SPEED_DN)</h2>

<p>The maximum vertical descending velocity the pilot may request in cm/s</p>
<ul>
<li>Range: 50 500</li>
<li>Increment: 10</li>
<li>Units: centimeters per second</li>
</ul>


<h2>Land alt low (Helicopter:LAND_ALT_LOW)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Altitude during Landing at which vehicle slows to LAND_SPEED</p>
<ul>
<li>Range: 100 10000</li>
<li>Increment: 10</li>
<li>Units: centimeters</li>
</ul>


<h1>ADSB_ Parameters</h1>


<h2>Enable ADSB (ADSB_ENABLE)</h2>

<p>Enable ADS-B</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>ADSB vehicle list size (ADSB_LIST_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>ADSB list size of nearest vehicles. Longer lists take longer to refresh with lower SRx_ADSB values.</p>
<ul>
<li>Range: 1 100</li>
</ul>


<h2>ADSB vehicle list radius filter (ADSB_LIST_RADIUS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>ADSB vehicle list radius filter. Vehicles detected outside this radius will be completely ignored. They will not show up in the SRx_ADSB stream to the GCS and will not be considered in any avoidance calculations.</p>
<ul>
<li>Range: 1 100000</li>
</ul>


<h2>ICAO_ID vehicle identification number (ADSB_ICAO_ID)</h2><em>Note: This parameter is for advanced users</em><br>

<p>ICAO_ID unique vehicle identification number of this aircraft. This is a integer limited to 24bits. If set to 0 then one will be randomly generated. If set to -1 then static information is not sent, transceiver is assumed pre-programmed.</p>
<ul>
<li>Range: -1 16777215</li>
</ul>


<h2>Emitter type (ADSB_EMIT_TYPE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>ADSB classification for the type of vehicle emitting the transponder signal. Default value is 14 (UAV).</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>NoInfo</td></tr>
<tr><td>1</td><td>Light</td></tr>
<tr><td>2</td><td>Small</td></tr>
<tr><td>3</td><td>Large</td></tr>
<tr><td>4</td><td>HighVortexlarge</td></tr>
<tr><td>5</td><td>Heavy</td></tr>
<tr><td>6</td><td>HighlyManuv</td></tr>
<tr><td>7</td><td>Rotocraft</td></tr>
<tr><td>8</td><td>RESERVED</td></tr>
<tr><td>9</td><td>Glider</td></tr>
<tr><td>10</td><td>LightAir</td></tr>
<tr><td>11</td><td>Parachute</td></tr>
<tr><td>12</td><td>UltraLight</td></tr>
<tr><td>13</td><td>RESERVED</td></tr>
<tr><td>14</td><td>UAV</td></tr>
<tr><td>15</td><td>Space</td></tr>
<tr><td>16</td><td>RESERVED</td></tr>
<tr><td>17</td><td>EmergencySurface</td></tr>
<tr><td>18</td><td>ServiceSurface</td></tr>
<tr><td>19</td><td>PointObstacle</td></tr>
</table>
</ul>


<h2>Aircraft length and width (ADSB_LEN_WIDTH)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Aircraft length and width dimension options in Length and Width in meters. In most cases, use a value of 1 for smallest size.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>NO_DATA</td></tr>
<tr><td>1</td><td>L15W23</td></tr>
<tr><td>2</td><td>L25W28P5</td></tr>
<tr><td>3</td><td>L25W34</td></tr>
<tr><td>4</td><td>L35W33</td></tr>
<tr><td>5</td><td>L35W38</td></tr>
<tr><td>6</td><td>L45W39P5</td></tr>
<tr><td>7</td><td>L45W45</td></tr>
<tr><td>8</td><td>L55W45</td></tr>
<tr><td>9</td><td>L55W52</td></tr>
<tr><td>10</td><td>L65W59P5</td></tr>
<tr><td>11</td><td>L65W67</td></tr>
<tr><td>12</td><td>L75W72P5</td></tr>
<tr><td>13</td><td>L75W80</td></tr>
<tr><td>14</td><td>L85W80</td></tr>
<tr><td>15</td><td>L85W90</td></tr>
</table>
</ul>


<h2>GPS antenna lateral offset (ADSB_OFFSET_LAT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>GPS antenna lateral offset. This describes the physical location offest from center of the GPS antenna on the aircraft.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>NoData</td></tr>
<tr><td>1</td><td>Left2m</td></tr>
<tr><td>2</td><td>Left4m</td></tr>
<tr><td>3</td><td>Left6m</td></tr>
<tr><td>4</td><td>Center</td></tr>
<tr><td>5</td><td>Right2m</td></tr>
<tr><td>6</td><td>Right4m</td></tr>
<tr><td>7</td><td>Right6m</td></tr>
</table>
</ul>


<h2>GPS antenna longitudinal offset (ADSB_OFFSET_LON)</h2><em>Note: This parameter is for advanced users</em><br>

<p>GPS antenna longitudinal offset. This is usually set to 1, Applied By Sensor</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>NO_DATA</td></tr>
<tr><td>1</td><td>AppliedBySensor</td></tr>
</table>
</ul>


<h2>Transceiver RF selection (ADSB_RF_SELECT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Transceiver RF selection for Rx enable and/or Tx enable. This only effects devices that can Tx and Rx. Rx-only devices override this to always be Rx-only.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Rx-Only</td></tr>
<tr><td>2</td><td>Tx-Only</td></tr>
<tr><td>3</td><td>Rx and Tx Enabled</td></tr>
</table>
</ul>


<h2>Squawk code (ADSB_SQUAWK)</h2><em>Note: This parameter is for advanced users</em><br>

<p>VFR squawk (Mode 3/A) code is a pre-programmed default code when the pilot is flying VFR and not in contact with ATC. In the USA, the VFR squawk code is octal 1200 (hex 0x280, decimal 640) and in most parts of Europe the VFR squawk code is octal 7000. If an invalid octal number is set then it will be reset to 1200.</p>
<ul>
<li>Units: octal</li>
</ul>


<h2>RF capabilities (ADSB_RF_CAPABLE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Describes your hardware RF In/Out capabilities.</p>
<ul>
<li>Bitmask: 0:UAT_in,1:1090ES_in,2:UAT_out,3:1090ES_out</li>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Unknown</td></tr>
<tr><td>1</td><td>Rx UAT only</td></tr>
<tr><td>3</td><td>Rx UAT and 1090ES</td></tr>
<tr><td>7</td><td>Rx&Tx UAT and 1090ES</td></tr>
</table>
</ul>


<h1>AFS_ Parameters</h1>


<h2>Enable Advanced Failsafe (AFS_ENABLE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This enables the advanced failsafe system. If this is set to zero (disable) then all the other AFS options have no effect</p>
<ul>
</ul>


<h2>Manual Pin (AFS_MAN_PIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets a digital output pin to set high when in manual mode</p>
<ul>
</ul>


<h2>Heartbeat Pin (AFS_HB_PIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets a digital output pin which is cycled at 10Hz when termination is not activated. Note that if a FS_TERM_PIN is set then the heartbeat pin will continue to cycle at 10Hz when termination is activated, to allow the termination board to distinguish between autopilot crash and termination.</p>
<ul>
</ul>


<h2>Comms Waypoint (AFS_WP_COMMS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Waypoint number to navigate to on comms loss</p>
<ul>
</ul>


<h2>GPS Loss Waypoint (AFS_GPS_LOSS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Waypoint number to navigate to on GPS lock loss</p>
<ul>
</ul>


<h2>Force Terminate (AFS_TERMINATE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Can be set in flight to force termination of the heartbeat signal</p>
<ul>
</ul>


<h2>Terminate action (AFS_TERM_ACTION)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This can be used to force an action on flight termination. Normally this is handled by an external failsafe board, but you can setup APM to handle it here. Please consult the wiki for more information on the possible values of the parameter</p>
<ul>
</ul>


<h2>Terminate Pin (AFS_TERM_PIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets a digital output pin to set high on flight termination</p>
<ul>
</ul>


<h2>AMSL limit (AFS_AMSL_LIMIT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the AMSL (above mean sea level) altitude limit. If the pressure altitude determined by QNH exceeds this limit then flight termination will be forced. Note that this limit is in meters, whereas pressure altitude limits are often quoted in feet. A value of zero disables the pressure altitude limit.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Error margin for GPS based AMSL limit (AFS_AMSL_ERR_GPS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets margin for error in GPS derived altitude limit. This error margin is only used if the barometer has failed. If the barometer fails then the GPS will be used to enforce the AMSL_LIMIT, but this margin will be subtracted from the AMSL_LIMIT first, to ensure that even with the given amount of GPS altitude error the pressure altitude is not breached. OBC users should set this to comply with their D2 safety case. A value of -1 will mean that barometer failure will lead to immediate termination.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>QNH pressure (AFS_QNH_PRESSURE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the QNH pressure in millibars to be used for pressure altitude in the altitude limit. A value of zero disables the altitude limit.</p>
<ul>
<li>Units: millibar</li>
</ul>


<h2>Maximum number of GPS loss events (AFS_MAX_GPS_LOSS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Maximum number of GPS loss events before the aircraft stops returning to mission on GPS recovery. Use zero to allow for any number of GPS loss events.</p>
<ul>
</ul>


<h2>Maximum number of comms loss events (AFS_MAX_COM_LOSS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Maximum number of comms loss events before the aircraft stops returning to mission on comms recovery. Use zero to allow for any number of comms loss events.</p>
<ul>
</ul>


<h2>Enable geofence Advanced Failsafe (AFS_GEOFENCE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This enables the geofence part of the AFS. Will only be in effect if AFS_ENABLE is also 1</p>
<ul>
</ul>


<h2>Enable RC Advanced Failsafe (AFS_RC)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This enables the RC part of the AFS. Will only be in effect if AFS_ENABLE is also 1</p>
<ul>
</ul>


<h2>Enable RC Termination only in manual control modes (AFS_RC_MAN_ONLY)</h2><em>Note: This parameter is for advanced users</em><br>

<p>If this parameter is set to 1, then an RC loss will only cause the plane to terminate in manual control modes. If it is 0, then the plane will terminate in any flight mode.</p>
<ul>
</ul>


<h2>Enable dual loss terminate due to failure of both GCS and GPS simultaneously (AFS_DUAL_LOSS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This enables the dual loss termination part of the AFS system. If this parameter is 1 and both GPS and the ground control station fail simultaneously, this will be considered a "dual loss" and cause termination.</p>
<ul>
</ul>


<h2>RC failure time (AFS_RC_FAIL_TIME)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the time in seconds in manual mode that failsafe termination will activate if RC input is lost. For the OBC rules this should be (1.5). Use 0 to disable.</p>
<ul>
<li>Units: seconds</li>
</ul>


<h1>AHRS_ Parameters</h1>


<h2>AHRS GPS gain (AHRS_GPS_GAIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This controls how much to use the GPS to correct the attitude. This should never be set to zero for a plane as it would result in the plane losing control in turns. For a plane please use the default value of 1.0.</p>
<ul>
<li>Range: 0.0 1.0</li>
<li>Increment: .01</li>
</ul>


<h2>AHRS use GPS for navigation (AHRS_GPS_USE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This controls whether to use dead-reckoning or GPS based navigation. If set to 0 then the GPS won't be used for navigation, and only dead reckoning will be used. A value of zero should never be used for normal flight. Currently this affects only the DCM-based AHRS: the EKF uses GPS whenever it is available.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Yaw P (AHRS_YAW_P)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This controls the weight the compass or GPS has on the heading. A higher value means the heading will track the yaw source (GPS or compass) more rapidly.</p>
<ul>
<li>Range: 0.1 0.4</li>
<li>Increment: .01</li>
</ul>


<h2>AHRS RP_P (AHRS_RP_P)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This controls how fast the accelerometers correct the attitude</p>
<ul>
<li>Range: 0.1 0.4</li>
<li>Increment: .01</li>
</ul>


<h2>Maximum wind (AHRS_WIND_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the maximum allowable difference between ground speed and airspeed. This allows the plane to cope with a failing airspeed sensor. A value of zero means to use the airspeed as is.</p>
<ul>
<li>Range: 0 127</li>
<li>Increment: 1</li>
<li>Units: meters per second</li>
</ul>


<h2>AHRS Trim Roll (AHRS_TRIM_X)</h2>

<p>Compensates for the roll angle difference between the control board and the frame. Positive values make the vehicle roll right.</p>
<ul>
<li>Range: -0.1745 +0.1745</li>
<li>Increment: 0.01</li>
<li>Units: radians</li>
</ul>


<h2>AHRS Trim Pitch (AHRS_TRIM_Y)</h2>

<p>Compensates for the pitch angle difference between the control board and the frame. Positive values make the vehicle pitch up/back.</p>
<ul>
<li>Range: -0.1745 +0.1745</li>
<li>Increment: 0.01</li>
<li>Units: radians</li>
</ul>


<h2>AHRS Trim Yaw (AHRS_TRIM_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Not Used</p>
<ul>
<li>Range: -0.1745 +0.1745</li>
<li>Increment: 0.01</li>
<li>Units: radians</li>
</ul>


<h2>Board Orientation (AHRS_ORIENTATION)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Overall board orientation relative to the standard orientation for the board type. This rotates the IMU and compass readings to allow the board to be oriented in your vehicle at any 90 or 45 degree angle. This option takes affect on next boot. After changing you will need to re-level your vehicle.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>Yaw45</td></tr>
<tr><td>2</td><td>Yaw90</td></tr>
<tr><td>3</td><td>Yaw135</td></tr>
<tr><td>4</td><td>Yaw180</td></tr>
<tr><td>5</td><td>Yaw225</td></tr>
<tr><td>6</td><td>Yaw270</td></tr>
<tr><td>7</td><td>Yaw315</td></tr>
<tr><td>8</td><td>Roll180</td></tr>
<tr><td>9</td><td>Roll180Yaw45</td></tr>
<tr><td>10</td><td>Roll180Yaw90</td></tr>
<tr><td>11</td><td>Roll180Yaw135</td></tr>
<tr><td>12</td><td>Pitch180</td></tr>
<tr><td>13</td><td>Roll180Yaw225</td></tr>
<tr><td>14</td><td>Roll180Yaw270</td></tr>
<tr><td>15</td><td>Roll180Yaw315</td></tr>
<tr><td>16</td><td>Roll90</td></tr>
<tr><td>17</td><td>Roll90Yaw45</td></tr>
<tr><td>18</td><td>Roll90Yaw90</td></tr>
<tr><td>19</td><td>Roll90Yaw135</td></tr>
<tr><td>20</td><td>Roll270</td></tr>
<tr><td>21</td><td>Roll270Yaw45</td></tr>
<tr><td>22</td><td>Roll270Yaw90</td></tr>
<tr><td>23</td><td>Roll270Yaw135</td></tr>
<tr><td>24</td><td>Pitch90</td></tr>
<tr><td>25</td><td>Pitch270</td></tr>
<tr><td>26</td><td>Pitch180Yaw90</td></tr>
<tr><td>27</td><td>Pitch180Yaw270</td></tr>
<tr><td>28</td><td>Roll90Pitch90</td></tr>
<tr><td>29</td><td>Roll180Pitch90</td></tr>
<tr><td>30</td><td>Roll270Pitch90</td></tr>
<tr><td>31</td><td>Roll90Pitch180</td></tr>
<tr><td>32</td><td>Roll270Pitch180</td></tr>
<tr><td>33</td><td>Roll90Pitch270</td></tr>
<tr><td>34</td><td>Roll180Pitch270</td></tr>
<tr><td>35</td><td>Roll270Pitch270</td></tr>
<tr><td>36</td><td>Roll90Pitch180Yaw90</td></tr>
<tr><td>37</td><td>Roll90Yaw270</td></tr>
<tr><td>38</td><td>Yaw293Pitch68Roll180</td></tr>
<tr><td>39</td><td>Pitch315</td></tr>
<tr><td>40</td><td>Roll90Pitch315</td></tr>
<tr><td>100</td><td>Custom</td></tr>
</table>
</ul>


<h2>AHRS Velocity Complementary Filter Beta Coefficient (AHRS_COMP_BETA)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This controls the time constant for the cross-over frequency used to fuse AHRS (airspeed and heading) and GPS data to estimate ground velocity. Time constant is 0.1/beta. A larger time constant will use GPS data less and a small time constant will use air data less.</p>
<ul>
<li>Range: 0.001 0.5</li>
<li>Increment: .01</li>
</ul>


<h2>AHRS GPS Minimum satellites (AHRS_GPS_MINSATS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Minimum number of satellites visible to use GPS for velocity based corrections attitude correction. This defaults to 6, which is about the point at which the velocity numbers from a GPS become too unreliable for accurate correction of the accelerometers.</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
</ul>


<h2>Use NavEKF Kalman filter for attitude and position estimation (AHRS_EKF_TYPE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This controls which NavEKF Kalman filter version is used for attitude and position estimation</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>2</td><td>Enable EKF2</td></tr>
<tr><td>3</td><td>Enable EKF3</td></tr>
</table>
</ul>


<h2>Board orientation roll offset (AHRS_CUSTOM_ROLL)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Autopilot mounting position roll offset. Positive values = roll right, negative values = roll left. This parameter is only used when AHRS_ORIENTATION is set to CUSTOM.</p>
<ul>
<li>Range: -180 180</li>
<li>Increment: 1</li>
<li>Units: degrees</li>
</ul>


<h2>Board orientation pitch offset (AHRS_CUSTOM_PIT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Autopilot mounting position pitch offset. Positive values = pitch up, negative values = pitch down. This parameter is only used when AHRS_ORIENTATION is set to CUSTOM.</p>
<ul>
<li>Range: -180 180</li>
<li>Increment: 1</li>
<li>Units: degrees</li>
</ul>


<h2>Board orientation yaw offset (AHRS_CUSTOM_YAW)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Autopilot mounting position yaw offset. Positive values = yaw right, negative values = yaw left. This parameter is only used when AHRS_ORIENTATION is set to CUSTOM.</p>
<ul>
<li>Range: -180 180</li>
<li>Increment: 1</li>
<li>Units: degrees</li>
</ul>


<h1>ARMING_ Parameters</h1>


<h2>Require Arming Motors  (ARMING_REQUIRE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Arming disabled until some requirements are met. If 0, there are no requirements (arm immediately).  If 1, require rudder stick or GCS arming before arming motors and sends the minimum throttle PWM value to the throttle channel when disarmed.  If 2, require rudder stick or GCS arming and send 0 PWM to throttle channel when disarmed. See the ARMING_CHECK_* parameters to see what checks are done before arming. Note, if setting this parameter to 0 a reboot is required to arm the plane.  Also note, even with this parameter at 0, if ARMING_CHECK parameter is not also zero the plane may fail to arm throttle at boot due to a pre-arm check failure.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>THR_MIN PWM when disarmed</td></tr>
<tr><td>2</td><td>0 PWM when disarmed</td></tr>
</table>
</ul>


<h2>Arm Checks to Peform (bitmask) (ARMING_CHECK)</h2>

<p>Checks prior to arming motor. This is a bitmask of checks that will be performed before allowing arming. The default is no checks, allowing arming at any time. You can select whatever checks you prefer by adding together the values of each check type to set this parameter. For example, to only allow arming when you have GPS lock and no RC failsafe you would set ARMING_CHECK to 72. For most users it is recommended that you set this to 1 to enable all checks.</p>
<ul>
<li>Bitmask: 0:All,1:Barometer,2:Compass,3:GPS lock,4:INS,5:Parameters,6:RC Channels,7:Board voltage,8:Battery Level,10:Logging Available,11:Hardware safety switch,12:GPS Configuration</li>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>All</td></tr>
<tr><td>2</td><td>Barometer</td></tr>
<tr><td>4</td><td>Compass</td></tr>
<tr><td>8</td><td>GPS Lock</td></tr>
<tr><td>16</td><td>INS(INertial Sensors - accels & gyros)</td></tr>
<tr><td>32</td><td>Parameters(unused)</td></tr>
<tr><td>64</td><td>RC Channels</td></tr>
<tr><td>128</td><td>Board voltage</td></tr>
<tr><td>256</td><td>Battery Level</td></tr>
<tr><td>1024</td><td>LoggingAvailable</td></tr>
<tr><td>2048</td><td>Hardware safety switch</td></tr>
<tr><td>4096</td><td>GPS configuration</td></tr>
</table>
</ul>


<h2>Accelerometer error threshold (ARMING_ACCTHRESH)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Accelerometer error threshold used to determine inconsistent accelerometers. Compares this error range to other accelerometers to detect a hardware or calibration error. Lower value means tighter check and harder to pass arming check. Not all accelerometers are created equal.</p>
<ul>
<li>Range: 0.25 3.0</li>
<li>Units: meters per square second</li>
</ul>


<h2>Arming voltage minimum on the first battery (ARMING_VOLT_MIN)</h2>

<p>The minimum voltage of the first battery required to arm, 0 disables the check</p>
<ul>
<li>Increment: 0.1 </li>
<li>Units: volt</li>
</ul>


<h2>Arming voltage minimum on the second battery (ARMING_VOLT2_MIN)</h2>

<p>The minimum voltage of the second battery required to arm, 0 disables the check</p>
<ul>
<li>Increment: 0.1 </li>
<li>Units: volt</li>
</ul>


<h2>Arming with Rudder enable/disable (ARMING_RUDDER)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Allow arm/disarm by rudder input. When enabled arming can be done with right rudder, disarming with left rudder. Rudder arming only works in manual throttle modes with throttle at zero +- deadzone (RCx_DZ)</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>ArmingOnly</td></tr>
<tr><td>2</td><td>ArmOrDisarm</td></tr>
</table>
</ul>


<h1>ATC_ Parameters</h1>


<h2>Yaw target slew rate (ATC_SLEW_YAW)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Maximum rate the yaw target can be updated in Loiter, RTL, Auto flight modes</p>
<ul>
<li>Range: 500 18000</li>
<li>Increment: 100</li>
<li>Units: centidegrees per second</li>
</ul>


<h2>Acceleration Max for Yaw (ATC_ACCEL_Y_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Maximum acceleration in yaw axis</p>
<ul>
<li>Range: 0 72000</li>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td> 9000</td><td>VerySlow</td></tr>
<tr><td> 18000</td><td>Slow</td></tr>
<tr><td> 36000</td><td>Medium</td></tr>
<tr><td> 54000</td><td>Fast</td></tr>
</table>
<li>Increment: 1000</li>
<li>Units: centidegrees per square second</li>
</ul>


<h2>Rate Feedforward Enable (ATC_RATE_FF_ENAB)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Controls whether body-frame rate feedfoward is enabled or disabled</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td> 1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Acceleration Max for Roll (ATC_ACCEL_R_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Maximum acceleration in roll axis</p>
<ul>
<li>Range: 0 180000</li>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td> 30000</td><td>VerySlow</td></tr>
<tr><td> 72000</td><td>Slow</td></tr>
<tr><td> 108000</td><td>Medium</td></tr>
<tr><td> 162000</td><td>Fast</td></tr>
</table>
<li>Increment: 1000</li>
<li>Units: centidegrees per square second</li>
</ul>


<h2>Acceleration Max for Pitch (ATC_ACCEL_P_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Maximum acceleration in pitch axis</p>
<ul>
<li>Range: 0 180000</li>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td> 30000</td><td>VerySlow</td></tr>
<tr><td> 72000</td><td>Slow</td></tr>
<tr><td> 108000</td><td>Medium</td></tr>
<tr><td> 162000</td><td>Fast</td></tr>
</table>
<li>Increment: 1000</li>
<li>Units: centidegrees per square second</li>
</ul>


<h2>Angle Boost (ATC_ANGLE_BOOST)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Angle Boost increases output throttle as the vehicle leans to reduce loss of altitude</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td> 1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Roll axis angle controller P gain (ATC_ANG_RLL_P)</h2>

<p>Roll axis angle controller P gain.  Converts the error between the desired roll angle and actual angle to a desired roll rate</p>
<ul>
<li>Range: 3.000 12.000</li>
</ul>


<h2>Pitch axis angle controller P gain (ATC_ANG_PIT_P)</h2>

<p>Pitch axis angle controller P gain.  Converts the error between the desired pitch angle and actual angle to a desired pitch rate</p>
<ul>
<li>Range: 3.000 12.000</li>
</ul>


<h2>Yaw axis angle controller P gain (ATC_ANG_YAW_P)</h2>

<p>Yaw axis angle controller P gain.  Converts the error between the desired yaw angle and actual angle to a desired yaw rate</p>
<ul>
<li>Range: 3.000 6.000</li>
</ul>


<h2>Angle Limit (to maintain altitude) Time Constant (ATC_ANG_LIM_TC)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Angle Limit (to maintain altitude) Time Constant</p>
<ul>
<li>Range: 0.5 10.0</li>
</ul>


<h2>Angular Velocity Max for Roll (ATC_RATE_R_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Maximum angular velocity in roll axis</p>
<ul>
<li>Range: 0 1080</li>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td> 360</td><td>Slow</td></tr>
<tr><td> 720</td><td>Medium</td></tr>
<tr><td> 1080</td><td>Fast</td></tr>
</table>
<li>Increment: 1</li>
<li>Units: degrees per second</li>
</ul>


<h2>Angular Velocity Max for Pitch (ATC_RATE_P_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Maximum angular velocity in pitch axis</p>
<ul>
<li>Range: 0 1080</li>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td> 360</td><td>Slow</td></tr>
<tr><td> 720</td><td>Medium</td></tr>
<tr><td> 1080</td><td>Fast</td></tr>
</table>
<li>Increment: 1</li>
<li>Units: degrees per second</li>
</ul>


<h2>Angular Velocity Max for Pitch (ATC_RATE_Y_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Maximum angular velocity in pitch axis</p>
<ul>
<li>Range: 0 1080</li>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td> 360</td><td>Slow</td></tr>
<tr><td> 720</td><td>Medium</td></tr>
<tr><td> 1080</td><td>Fast</td></tr>
</table>
<li>Increment: 1</li>
<li>Units: degrees per second</li>
</ul>


<h2>Attitude control input time constant (aka smoothing) (ATC_INPUT_TC)</h2>

<p>Attitude control input time constant.  Low numbers lead to sharper response, higher numbers to softer response</p>
<ul>
<li>Range: 0 1</li>
<li>Values: 0.5:Very Soft, 0.2:Soft, 0.15:Medium, 0.1:Crisp, 0.05:Very Crisp</li>
<li>Increment: 0.01</li>
<li>Units: seconds</li>
</ul>


<h2>Roll axis rate controller P gain (ATC_RAT_RLL_P)</h2>

<p>Roll axis rate controller P gain.  Converts the difference between desired roll rate and actual roll rate into a motor speed output</p>
<ul>
<li>Range: 0.05 0.5</li>
<li>Increment: 0.005</li>
</ul>


<h2>Roll axis rate controller I gain (ATC_RAT_RLL_I)</h2>

<p>Roll axis rate controller I gain.  Corrects long-term difference in desired roll rate vs actual roll rate</p>
<ul>
<li>Range: 0.01 2.0</li>
<li>Increment: 0.01</li>
</ul>


<h2>Roll axis rate controller I gain maximum (ATC_RAT_RLL_IMAX)</h2>

<p>Roll axis rate controller I gain maximum.  Constrains the maximum motor output that the I gain will output</p>
<ul>
<li>Range: 0 1</li>
<li>Increment: 0.01</li>
<li>Units: percent</li>
</ul>


<h2>Roll axis rate controller D gain (ATC_RAT_RLL_D)</h2>

<p>Roll axis rate controller D gain.  Compensates for short-term change in desired roll rate vs actual roll rate</p>
<ul>
<li>Range: 0.0 0.02</li>
<li>Increment: 0.001</li>
</ul>


<h2>Roll axis rate controller feed forward (ATC_RAT_RLL_FF)</h2>

<p>Roll axis rate controller feed forward</p>
<ul>
<li>Range: 0 0.5</li>
<li>Increment: 0.001</li>
</ul>


<h2>Roll axis rate controller input frequency in Hz (ATC_RAT_RLL_FILT)</h2>

<p>Roll axis rate controller input frequency in Hz</p>
<ul>
<li>Range: 1 100</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Pitch axis rate controller P gain (ATC_RAT_PIT_P)</h2>

<p>Pitch axis rate controller P gain.  Converts the difference between desired pitch rate and actual pitch rate into a motor speed output</p>
<ul>
<li>Range: 0.05 0.50</li>
<li>Increment: 0.005</li>
</ul>


<h2>Pitch axis rate controller I gain (ATC_RAT_PIT_I)</h2>

<p>Pitch axis rate controller I gain.  Corrects long-term difference in desired pitch rate vs actual pitch rate</p>
<ul>
<li>Range: 0.01 2.0</li>
<li>Increment: 0.01</li>
</ul>


<h2>Pitch axis rate controller I gain maximum (ATC_RAT_PIT_IMAX)</h2>

<p>Pitch axis rate controller I gain maximum.  Constrains the maximum motor output that the I gain will output</p>
<ul>
<li>Range: 0 1</li>
<li>Increment: 0.01</li>
<li>Units: percent</li>
</ul>


<h2>Pitch axis rate controller D gain (ATC_RAT_PIT_D)</h2>

<p>Pitch axis rate controller D gain.  Compensates for short-term change in desired pitch rate vs actual pitch rate</p>
<ul>
<li>Range: 0.0 0.02</li>
<li>Increment: 0.001</li>
</ul>


<h2>Pitch axis rate controller feed forward (ATC_RAT_PIT_FF)</h2>

<p>Pitch axis rate controller feed forward</p>
<ul>
<li>Range: 0 0.5</li>
<li>Increment: 0.001</li>
</ul>


<h2>Pitch axis rate controller input frequency in Hz (ATC_RAT_PIT_FILT)</h2>

<p>Pitch axis rate controller input frequency in Hz</p>
<ul>
<li>Range: 1 100</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Yaw axis rate controller P gain (ATC_RAT_YAW_P)</h2>

<p>Yaw axis rate controller P gain.  Converts the difference between desired yaw rate and actual yaw rate into a motor speed output</p>
<ul>
<li>Range: 0.10 2.50</li>
<li>Increment: 0.005</li>
</ul>


<h2>Yaw axis rate controller I gain (ATC_RAT_YAW_I)</h2>

<p>Yaw axis rate controller I gain.  Corrects long-term difference in desired yaw rate vs actual yaw rate</p>
<ul>
<li>Range: 0.010 1.0</li>
<li>Increment: 0.01</li>
</ul>


<h2>Yaw axis rate controller I gain maximum (ATC_RAT_YAW_IMAX)</h2>

<p>Yaw axis rate controller I gain maximum.  Constrains the maximum motor output that the I gain will output</p>
<ul>
<li>Range: 0 1</li>
<li>Increment: 0.01</li>
<li>Units: percent</li>
</ul>


<h2>Yaw axis rate controller D gain (ATC_RAT_YAW_D)</h2>

<p>Yaw axis rate controller D gain.  Compensates for short-term change in desired yaw rate vs actual yaw rate</p>
<ul>
<li>Range: 0.000 0.02</li>
<li>Increment: 0.001</li>
</ul>


<h2>Yaw axis rate controller feed forward (ATC_RAT_YAW_FF)</h2>

<p>Yaw axis rate controller feed forward</p>
<ul>
<li>Range: 0 0.5</li>
<li>Increment: 0.001</li>
</ul>


<h2>Yaw axis rate controller input frequency in Hz (ATC_RAT_YAW_FILT)</h2>

<p>Yaw axis rate controller input frequency in Hz</p>
<ul>
<li>Range: 1 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Throttle Mix Minimum (ATC_THR_MIX_MIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Throttle vs attitude control prioritisation used when landing (higher values mean we prioritise attitude control over throttle)</p>
<ul>
<li>Range: 0.1 0.25</li>
</ul>


<h2>Throttle Mix Maximum (ATC_THR_MIX_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Throttle vs attitude control prioritisation used during active flight (higher values mean we prioritise attitude control over throttle)</p>
<ul>
<li>Range: 0.5 0.9</li>
</ul>


<h2>Throttle Mix Manual (ATC_THR_MIX_MAN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Throttle vs attitude control prioritisation used during manual flight (higher values mean we prioritise attitude control over throttle)</p>
<ul>
<li>Range: 0.1 0.9</li>
</ul>


<h2>Hover Roll Trim (ATC_HOVR_ROL_TRM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Trim the hover roll angle to counter tail rotor thrust in a hover</p>
<ul>
<li>Range: 0 1000</li>
<li>Units: centidegrees</li>
</ul>


<h2>Roll axis rate controller P gain (ATC_RAT_RLL_P)</h2>

<p>Roll axis rate controller P gain.  Converts the difference between desired roll rate and actual roll rate into a motor speed output</p>
<ul>
<li>Range: 0.08 0.35</li>
<li>Increment: 0.005</li>
</ul>


<h2>Roll axis rate controller I gain (ATC_RAT_RLL_I)</h2>

<p>Roll axis rate controller I gain.  Corrects long-term difference in desired roll rate vs actual roll rate</p>
<ul>
<li>Range: 0.01 0.6</li>
<li>Increment: 0.01</li>
</ul>


<h2>Roll axis rate controller I gain maximum (ATC_RAT_RLL_IMAX)</h2>

<p>Roll axis rate controller I gain maximum.  Constrains the maximum motor output that the I gain will output</p>
<ul>
<li>Range: 0 1</li>
<li>Increment: 0.01</li>
</ul>


<h2>Roll axis rate controller D gain (ATC_RAT_RLL_D)</h2>

<p>Roll axis rate controller D gain.  Compensates for short-term change in desired roll rate vs actual roll rate</p>
<ul>
<li>Range: 0.001 0.03</li>
<li>Increment: 0.001</li>
</ul>


<h2>Roll axis rate controller feed forward (ATC_RAT_RLL_FF)</h2>

<p>Roll axis rate controller feed forward</p>
<ul>
<li>Range: 0 0.5</li>
<li>Increment: 0.001</li>
</ul>


<h2>Roll axis rate controller input frequency in Hz (ATC_RAT_RLL_FILT)</h2>

<p>Roll axis rate controller input frequency in Hz</p>
<ul>
<li>Range: 1 20</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Pitch axis rate controller P gain (ATC_RAT_PIT_P)</h2>

<p>Pitch axis rate controller P gain.  Converts the difference between desired pitch rate and actual pitch rate into a motor speed output</p>
<ul>
<li>Range: 0.08 0.35</li>
<li>Increment: 0.005</li>
</ul>


<h2>Pitch axis rate controller I gain (ATC_RAT_PIT_I)</h2>

<p>Pitch axis rate controller I gain.  Corrects long-term difference in desired pitch rate vs actual pitch rate</p>
<ul>
<li>Range: 0.01 0.6</li>
<li>Increment: 0.01</li>
</ul>


<h2>Pitch axis rate controller I gain maximum (ATC_RAT_PIT_IMAX)</h2>

<p>Pitch axis rate controller I gain maximum.  Constrains the maximum motor output that the I gain will output</p>
<ul>
<li>Range: 0 1</li>
<li>Increment: 0.01</li>
</ul>


<h2>Pitch axis rate controller D gain (ATC_RAT_PIT_D)</h2>

<p>Pitch axis rate controller D gain.  Compensates for short-term change in desired pitch rate vs actual pitch rate</p>
<ul>
<li>Range: 0.001 0.03</li>
<li>Increment: 0.001</li>
</ul>


<h2>Pitch axis rate controller feed forward (ATC_RAT_PIT_FF)</h2>

<p>Pitch axis rate controller feed forward</p>
<ul>
<li>Range: 0 0.5</li>
<li>Increment: 0.001</li>
</ul>


<h2>Pitch axis rate controller input frequency in Hz (ATC_RAT_PIT_FILT)</h2>

<p>Pitch axis rate controller input frequency in Hz</p>
<ul>
<li>Range: 1 20</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Yaw axis rate controller P gain (ATC_RAT_YAW_P)</h2>

<p>Yaw axis rate controller P gain.  Converts the difference between desired yaw rate and actual yaw rate into a motor speed output</p>
<ul>
<li>Range: 0.180 0.60</li>
<li>Increment: 0.005</li>
</ul>


<h2>Yaw axis rate controller I gain (ATC_RAT_YAW_I)</h2>

<p>Yaw axis rate controller I gain.  Corrects long-term difference in desired yaw rate vs actual yaw rate</p>
<ul>
<li>Range: 0.01 0.06</li>
<li>Increment: 0.01</li>
</ul>


<h2>Yaw axis rate controller I gain maximum (ATC_RAT_YAW_IMAX)</h2>

<p>Yaw axis rate controller I gain maximum.  Constrains the maximum motor output that the I gain will output</p>
<ul>
<li>Range: 0 1</li>
<li>Increment: 0.01</li>
</ul>


<h2>Yaw axis rate controller D gain (ATC_RAT_YAW_D)</h2>

<p>Yaw axis rate controller D gain.  Compensates for short-term change in desired yaw rate vs actual yaw rate</p>
<ul>
<li>Range: 0.000 0.02</li>
<li>Increment: 0.001</li>
</ul>


<h2>Yaw axis rate controller feed forward (ATC_RAT_YAW_FF)</h2>

<p>Yaw axis rate controller feed forward</p>
<ul>
<li>Range: 0 0.5</li>
<li>Increment: 0.001</li>
</ul>


<h2>Yaw axis rate controller input frequency in Hz (ATC_RAT_YAW_FILT)</h2>

<p>Yaw axis rate controller input frequency in Hz</p>
<ul>
<li>Range: 1 20</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Piro Comp Enable (ATC_PIRO_COMP)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Pirouette compensation enabled</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h1>AVD_ Parameters</h1>


<h2>Enable Avoidance using ADSB (AVD_ENABLE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Enable Avoidance using ADSB</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Recovery behaviour after a fail event (AVD_F_RCVRY)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Determines what the aircraft will do after a fail event is resolved</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Remain in AVOID_ADSB</td></tr>
<tr><td>1</td><td>Resume previous flight mode</td></tr>
<tr><td>2</td><td>RTL</td></tr>
<tr><td>3</td><td>Resume if AUTO else Loiter</td></tr>
</table>
</ul>


<h2>Maximum number of obstacles to track (AVD_OBS_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Maximum number of obstacles to track</p>
<ul>
</ul>


<h2>Time Horizon Warn (AVD_W_TIME)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Aircraft velocity vectors are multiplied by this time to determine closest approach.  If this results in an approach closer than W_DIST_XY or W_DIST_Z then W_ACTION is undertaken (assuming F_ACTION is not undertaken)</p>
<ul>
<li>Units: seconds</li>
</ul>


<h2>Time Horizon Fail (AVD_F_TIME)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Aircraft velocity vectors are multiplied by this time to determine closest approach.  If this results in an approach closer than F_DIST_XY or F_DIST_Z then F_ACTION is undertaken</p>
<ul>
<li>Units: seconds</li>
</ul>


<h2>Distance Warn XY (AVD_W_DIST_XY)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Closest allowed projected distance before W_ACTION is undertaken</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Distance Fail XY (AVD_F_DIST_XY)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Closest allowed projected distance before F_ACTION is undertaken</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Distance Warn Z (AVD_W_DIST_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Closest allowed projected distance before BEHAVIOUR_W is undertaken</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Distance Fail Z (AVD_F_DIST_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Closest allowed projected distance before BEHAVIOUR_F is undertaken</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>ADS-B avoidance minimum altitude (AVD_F_ALT_MIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Minimum altitude for ADS-B avoidance. If the vehicle is below this altitude, no avoidance action will take place. Useful to prevent ADS-B avoidance from activating while below the tree line or around structures. Default of 0 is no minimum.</p>
<ul>
<li>Units: meters</li>
</ul>


<h1>AVOID_ Parameters</h1>


<h2>Avoidance control enable/disable (AVOID_ENABLE)</h2>

<p>Enabled/disable stopping at fence</p>
<ul>
<li>Bitmask: 0:StopAtFence,1:UseProximitySensor,2:StopAtBeaconFence</li>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>StopAtFence</td></tr>
<tr><td>2</td><td>UseProximitySensor</td></tr>
<tr><td>3</td><td>StopAtFence and UseProximitySensor</td></tr>
<tr><td>4</td><td>StopAtBeaconFence</td></tr>
<tr><td>7</td><td>All</td></tr>
</table>
</ul>


<h2>Avoidance max lean angle in non-GPS flight modes (AVOID_ANGLE_MAX)</h2>

<p>Max lean angle used to avoid obstacles while in non-GPS modes</p>
<ul>
<li>Range: 0 4500</li>
<li>Units: centidegrees</li>
</ul>


<h2>Avoidance distance maximum in non-GPS flight modes (AVOID_DIST_MAX)</h2>

<p>Distance from object at which obstacle avoidance will begin in non-GPS modes</p>
<ul>
<li>Range: 1 30</li>
<li>Units: meters</li>
</ul>


<h2>Avoidance distance margin in GPS modes (AVOID_MARGIN)</h2>

<p>Vehicle will attempt to stay at least this distance (in meters) from objects while in GPS modes</p>
<ul>
<li>Range: 1 10</li>
<li>Units: meters</li>
</ul>


<h2>Avoidance behaviour (AVOID_BEHAVE)</h2>

<p>Avoidance behaviour (slide or stop)</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Slide</td></tr>
<tr><td>1</td><td>Stop</td></tr>
</table>
</ul>


<h1>BATT2_ Parameters</h1>


<h2>Battery monitoring (BATT2_MONITOR)</h2>

<p>Controls enabling monitoring of the battery's voltage and current</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>3</td><td>Analog Voltage Only</td></tr>
<tr><td>4</td><td>Analog Voltage and Current</td></tr>
<tr><td>5</td><td>Solo</td></tr>
<tr><td>6</td><td>Bebop</td></tr>
<tr><td>7</td><td>SMBus-Maxell</td></tr>
<tr><td>8</td><td>UAVCAN-BatteryInfo</td></tr>
<tr><td>9</td><td>BLHeli ESC</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Battery Voltage sensing pin (BATT2_VOLT_PIN)</h2>

<p>Setting this to 0 ~ 13 will enable battery voltage sensing on pins A0 ~ A13. On the PX4-v1 it should be set to 100. On the Pixhawk, Pixracer and NAVIO boards it should be set to 2, Pixhawk2 Power2 is 13.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>Disabled</td></tr>
<tr><td> 0</td><td>A0</td></tr>
<tr><td> 1</td><td>A1</td></tr>
<tr><td> 2</td><td>Pixhawk/Pixracer/Navio2/Pixhawk2_PM1</td></tr>
<tr><td> 13</td><td>Pixhawk2_PM2</td></tr>
<tr><td> 100</td><td>PX4-v1</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Battery Current sensing pin (BATT2_CURR_PIN)</h2>

<p>Setting this to 0 ~ 13 will enable battery current sensing on pins A0 ~ A13. On the PX4-v1 it should be set to 101. On the Pixhawk, Pixracer and NAVIO boards it should be set to 3, Pixhawk2 Power2 is 14.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>Disabled</td></tr>
<tr><td> 1</td><td>A1</td></tr>
<tr><td> 2</td><td>A2</td></tr>
<tr><td> 3</td><td>Pixhawk/Pixracer/Navio2/Pixhawk2_PM1</td></tr>
<tr><td> 14</td><td>Pixhawk2_PM2</td></tr>
<tr><td> 101</td><td>PX4-v1</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Voltage Multiplier (BATT2_VOLT_MULT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Used to convert the voltage of the voltage sensing pin (BATT2_VOLT_PIN) to the actual battery's voltage (pin_voltage * VOLT_MULT). For the 3DR Power brick on APM2 or Pixhawk, this should be set to 10.1. For the Pixhawk with the 3DR 4in1 ESC this should be 12.02. For the PX using the PX4IO power supply this should be set to 1.</p>
<ul>
</ul>


<h2>Amps per volt (BATT2_AMP_PERVLT)</h2>

<p>Number of amps that a 1V reading on the current sensor corresponds to. On the APM2 or Pixhawk using the 3DR Power brick this should be set to 17. For the Pixhawk with the 3DR 4in1 ESC this should be 17.</p>
<ul>
<li>Units: ampere per volt</li>
</ul>


<h2>AMP offset (BATT2_AMP_OFFSET)</h2>

<p>Voltage offset at zero current on current sensor</p>
<ul>
<li>Units: volt</li>
</ul>


<h2>Battery capacity (BATT2_CAPACITY)</h2>

<p>Capacity of the battery in mAh when full</p>
<ul>
<li>Increment: 50</li>
<li>Units: milliampere hour</li>
</ul>


<h2>Maximum allowed power (Watts) (BATT2_WATT_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>If battery wattage (voltage * current) exceeds this value then the system will reduce max throttle (THR_MAX, TKOFF_THR_MAX and THR_MIN for reverse thrust) to satisfy this limit. This helps limit high current to low C rated batteries regardless of battery voltage. The max throttle will slowly grow back to THR_MAX (or TKOFF_THR_MAX ) and THR_MIN if demanding the current max and under the watt max. Use 0 to disable.</p>
<ul>
<li>Increment: 1</li>
<li>Units: watt</li>
</ul>


<h2>Battery serial number (BATT2_SERIAL_NUM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Battery serial number, automatically filled in for SMBus batteries, otherwise will be -1. With UAVCAN it is the battery_id.</p>
<ul>
</ul>


<h2>Low voltage timeout (BATT2_LOW_TIMER)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the timeout in seconds before a low voltage event will be triggered. For aircraft with low C batteries it may be necessary to raise this in order to cope with low voltage on long takeoffs. A value of zero disables low voltage errors.</p>
<ul>
<li>Range: 0 120</li>
<li>Increment: 1</li>
<li>Units: seconds</li>
</ul>


<h2>Failsafe voltage source (BATT2_FS_VOLTSRC)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Voltage type used for detection of low voltage event</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Raw Voltage</td></tr>
<tr><td> 1</td><td>Sag Compensated Voltage</td></tr>
</table>
</ul>


<h2>Low battery voltage (BATT2_LOW_VOLT)</h2>

<p>Battery voltage that triggers a low battery failsafe. Set to 0 to disable. If the battery voltage drops below this voltage continuously for more then the period specified by the BATT2_LOW_TIMER parameter then the vehicle will perform the failsafe specified by the BATT2_FS_LOW_ACT parameter.</p>
<ul>
<li>Increment: 0.1</li>
<li>Units: volt</li>
</ul>


<h2>Low battery capacity (BATT2_LOW_MAH)</h2>

<p>Battery capacity at which the low battery failsafe is triggered. Set to 0 to disable battery remaining failsafe. If the battery capacity drops below this level the vehicle will perform the failsafe specified by the BATT2_FS_LOW_ACT parameter.</p>
<ul>
<li>Increment: 50</li>
<li>Units: milliampere hour</li>
</ul>


<h2>Critical battery voltage (BATT2_CRT_VOLT)</h2>

<p>Battery voltage that triggers a critical battery failsafe. Set to 0 to disable. If the battery voltage drops below this voltage continuously for more then the period specified by the BATT2_LOW_TIMER parameter then the vehicle will perform the failsafe specified by the BATT2_FS_CRT_ACT parameter.</p>
<ul>
<li>Increment: 0.1</li>
<li>Units: volt</li>
</ul>


<h2>Battery critical capacity (BATT2_CRT_MAH)</h2>

<p>Battery capacity at which the critical battery failsafe is triggered. Set to 0 to disable battery remaining failsafe. If the battery capacity drops below this level the vehicle will perform the failsafe specified by the BATT2__FS_CRT_ACT parameter.</p>
<ul>
<li>Increment: 50</li>
<li>Units: milliampere hour</li>
</ul>


<h2>Low battery failsafe action (BATT2_FS_LOW_ACT)</h2>

<p>What action the vehicle should perform if it hits a low battery failsafe</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>Land</td></tr>
<tr><td>2</td><td>RTL</td></tr>
<tr><td>3</td><td>SmartRTL</td></tr>
<tr><td>4</td><td>SmartRTL or Land</td></tr>
<tr><td>5</td><td>Terminate</td></tr>
</table>
</ul>


<h2>Critical battery failsafe action (BATT2_FS_CRT_ACT)</h2>

<p>What action the vehicle should perform if it hits a critical battery failsafe</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>Land</td></tr>
<tr><td>2</td><td>RTL</td></tr>
<tr><td>3</td><td>SmartRTL</td></tr>
<tr><td>4</td><td>SmartRTL or Land</td></tr>
<tr><td>5</td><td>Terminate</td></tr>
</table>
</ul>


<h1>BATT_ Parameters</h1>


<h2>Battery monitoring (BATT_MONITOR)</h2>

<p>Controls enabling monitoring of the battery's voltage and current</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>3</td><td>Analog Voltage Only</td></tr>
<tr><td>4</td><td>Analog Voltage and Current</td></tr>
<tr><td>5</td><td>Solo</td></tr>
<tr><td>6</td><td>Bebop</td></tr>
<tr><td>7</td><td>SMBus-Maxell</td></tr>
<tr><td>8</td><td>UAVCAN-BatteryInfo</td></tr>
<tr><td>9</td><td>BLHeli ESC</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Battery Voltage sensing pin (BATT_VOLT_PIN)</h2>

<p>Setting this to 0 ~ 13 will enable battery voltage sensing on pins A0 ~ A13. On the PX4-v1 it should be set to 100. On the Pixhawk, Pixracer and NAVIO boards it should be set to 2, Pixhawk2 Power2 is 13.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>Disabled</td></tr>
<tr><td> 0</td><td>A0</td></tr>
<tr><td> 1</td><td>A1</td></tr>
<tr><td> 2</td><td>Pixhawk/Pixracer/Navio2/Pixhawk2_PM1</td></tr>
<tr><td> 13</td><td>Pixhawk2_PM2</td></tr>
<tr><td> 100</td><td>PX4-v1</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Battery Current sensing pin (BATT_CURR_PIN)</h2>

<p>Setting this to 0 ~ 13 will enable battery current sensing on pins A0 ~ A13. On the PX4-v1 it should be set to 101. On the Pixhawk, Pixracer and NAVIO boards it should be set to 3, Pixhawk2 Power2 is 14.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>Disabled</td></tr>
<tr><td> 1</td><td>A1</td></tr>
<tr><td> 2</td><td>A2</td></tr>
<tr><td> 3</td><td>Pixhawk/Pixracer/Navio2/Pixhawk2_PM1</td></tr>
<tr><td> 14</td><td>Pixhawk2_PM2</td></tr>
<tr><td> 101</td><td>PX4-v1</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Voltage Multiplier (BATT_VOLT_MULT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Used to convert the voltage of the voltage sensing pin (BATT_VOLT_PIN) to the actual battery's voltage (pin_voltage * VOLT_MULT). For the 3DR Power brick on APM2 or Pixhawk, this should be set to 10.1. For the Pixhawk with the 3DR 4in1 ESC this should be 12.02. For the PX using the PX4IO power supply this should be set to 1.</p>
<ul>
</ul>


<h2>Amps per volt (BATT_AMP_PERVLT)</h2>

<p>Number of amps that a 1V reading on the current sensor corresponds to. On the APM2 or Pixhawk using the 3DR Power brick this should be set to 17. For the Pixhawk with the 3DR 4in1 ESC this should be 17.</p>
<ul>
<li>Units: ampere per volt</li>
</ul>


<h2>AMP offset (BATT_AMP_OFFSET)</h2>

<p>Voltage offset at zero current on current sensor</p>
<ul>
<li>Units: volt</li>
</ul>


<h2>Battery capacity (BATT_CAPACITY)</h2>

<p>Capacity of the battery in mAh when full</p>
<ul>
<li>Increment: 50</li>
<li>Units: milliampere hour</li>
</ul>


<h2>Maximum allowed power (Watts) (BATT_WATT_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>If battery wattage (voltage * current) exceeds this value then the system will reduce max throttle (THR_MAX, TKOFF_THR_MAX and THR_MIN for reverse thrust) to satisfy this limit. This helps limit high current to low C rated batteries regardless of battery voltage. The max throttle will slowly grow back to THR_MAX (or TKOFF_THR_MAX ) and THR_MIN if demanding the current max and under the watt max. Use 0 to disable.</p>
<ul>
<li>Increment: 1</li>
<li>Units: watt</li>
</ul>


<h2>Battery serial number (BATT_SERIAL_NUM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Battery serial number, automatically filled in for SMBus batteries, otherwise will be -1. With UAVCAN it is the battery_id.</p>
<ul>
</ul>


<h2>Low voltage timeout (BATT_LOW_TIMER)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the timeout in seconds before a low voltage event will be triggered. For aircraft with low C batteries it may be necessary to raise this in order to cope with low voltage on long takeoffs. A value of zero disables low voltage errors.</p>
<ul>
<li>Range: 0 120</li>
<li>Increment: 1</li>
<li>Units: seconds</li>
</ul>


<h2>Failsafe voltage source (BATT_FS_VOLTSRC)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Voltage type used for detection of low voltage event</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Raw Voltage</td></tr>
<tr><td> 1</td><td>Sag Compensated Voltage</td></tr>
</table>
</ul>


<h2>Low battery voltage (BATT_LOW_VOLT)</h2>

<p>Battery voltage that triggers a low battery failsafe. Set to 0 to disable. If the battery voltage drops below this voltage continuously for more then the period specified by the BATT_LOW_TIMER parameter then the vehicle will perform the failsafe specified by the BATT_FS_LOW_ACT parameter.</p>
<ul>
<li>Increment: 0.1</li>
<li>Units: volt</li>
</ul>


<h2>Low battery capacity (BATT_LOW_MAH)</h2>

<p>Battery capacity at which the low battery failsafe is triggered. Set to 0 to disable battery remaining failsafe. If the battery capacity drops below this level the vehicle will perform the failsafe specified by the BATT_FS_LOW_ACT parameter.</p>
<ul>
<li>Increment: 50</li>
<li>Units: milliampere hour</li>
</ul>


<h2>Critical battery voltage (BATT_CRT_VOLT)</h2>

<p>Battery voltage that triggers a critical battery failsafe. Set to 0 to disable. If the battery voltage drops below this voltage continuously for more then the period specified by the BATT_LOW_TIMER parameter then the vehicle will perform the failsafe specified by the BATT_FS_CRT_ACT parameter.</p>
<ul>
<li>Increment: 0.1</li>
<li>Units: volt</li>
</ul>


<h2>Battery critical capacity (BATT_CRT_MAH)</h2>

<p>Battery capacity at which the critical battery failsafe is triggered. Set to 0 to disable battery remaining failsafe. If the battery capacity drops below this level the vehicle will perform the failsafe specified by the BATT__FS_CRT_ACT parameter.</p>
<ul>
<li>Increment: 50</li>
<li>Units: milliampere hour</li>
</ul>


<h2>Low battery failsafe action (BATT_FS_LOW_ACT)</h2>

<p>What action the vehicle should perform if it hits a low battery failsafe</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>Land</td></tr>
<tr><td>2</td><td>RTL</td></tr>
<tr><td>3</td><td>SmartRTL</td></tr>
<tr><td>4</td><td>SmartRTL or Land</td></tr>
<tr><td>5</td><td>Terminate</td></tr>
</table>
</ul>


<h2>Critical battery failsafe action (BATT_FS_CRT_ACT)</h2>

<p>What action the vehicle should perform if it hits a critical battery failsafe</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>Land</td></tr>
<tr><td>2</td><td>RTL</td></tr>
<tr><td>3</td><td>SmartRTL</td></tr>
<tr><td>4</td><td>SmartRTL or Land</td></tr>
<tr><td>5</td><td>Terminate</td></tr>
</table>
</ul>


<h1>BCN Parameters</h1>


<h2>Beacon based position estimation device type (BCN_TYPE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>What type of beacon based position estimation device is connected</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>Pozyx</td></tr>
<tr><td>2</td><td>Marvelmind</td></tr>
</table>
</ul>


<h2>Beacon origin's latitude (BCN_LATITUDE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Beacon origin's latitude</p>
<ul>
<li>Range: -90 90</li>
<li>Increment: 0.000001</li>
<li>Units: degrees</li>
</ul>


<h2>Beacon origin's longitude (BCN_LONGITUDE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Beacon origin's longitude</p>
<ul>
<li>Range: -180 180</li>
<li>Increment: 0.000001</li>
<li>Units: degrees</li>
</ul>


<h2>Beacon origin's altitude above sealevel in meters (BCN_ALT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Beacon origin's altitude above sealevel in meters</p>
<ul>
<li>Range: 0 10000</li>
<li>Increment: 1</li>
<li>Units: meters</li>
</ul>


<h2>Beacon systems rotation from north in degrees (BCN_ORIENT_YAW)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Beacon systems rotation from north in degrees</p>
<ul>
<li>Range: -180 +180</li>
<li>Increment: 1</li>
<li>Units: degrees</li>
</ul>


<h1>BRD_ Parameters</h1>


<h2>Auxiliary pin config (BRD_PWM_COUNT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Control assigning of FMU pins to PWM output, timer capture and GPIO. All unassigned pins can be used for GPIO</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>No PWMs</td></tr>
<tr><td>2</td><td>Two PWMs</td></tr>
<tr><td>4</td><td>Four PWMs</td></tr>
<tr><td>6</td><td>Six PWMs</td></tr>
<tr><td>7</td><td>Three PWMs and One Capture</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Serial 1 flow control (BRD_SER1_RTSCTS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Enable flow control on serial 1 (telemetry 1) on Pixhawk. You must have the RTS and CTS pins connected to your radio. The standard DF13 6 pin connector for a 3DR radio does have those pins connected. If this is set to 2 then flow control will be auto-detected by checking for the output buffer filling on startup. Note that the PX4v1 does not have hardware flow control pins on this port, so you should leave this disabled.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
<tr><td>2</td><td>Auto</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Serial 2 flow control (BRD_SER2_RTSCTS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Enable flow control on serial 2 (telemetry 2) on Pixhawk and STATE. You must have the RTS and CTS pins connected to your radio. The standard DF13 6 pin connector for a 3DR radio does have those pins connected. If this is set to 2 then flow control will be auto-detected by checking for the output buffer filling on startup.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
<tr><td>2</td><td>Auto</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Enable use of safety arming switch (BRD_SAFETYENABLE)</h2>

<p>This controls the default state of the safety switch at startup. When set to 1 the safety switch will start in the safe state (flashing) at boot. When set to zero the safety switch will start in the unsafe state (solid) at startup. Note that if a safety switch is fitted the user can still control the safety state after startup using the switch. The safety state can also be controlled in software using a MAVLink message.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2> SBUS output rate (BRD_SBUS_OUT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the SBUS output frame rate in Hz</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>50Hz</td></tr>
<tr><td>2</td><td>75Hz</td></tr>
<tr><td>3</td><td>100Hz</td></tr>
<tr><td>4</td><td>150Hz</td></tr>
<tr><td>5</td><td>200Hz</td></tr>
<tr><td>6</td><td>250Hz</td></tr>
<tr><td>7</td><td>300Hz</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>User-defined serial number (BRD_SERIAL_NUM)</h2>

<p>User-defined serial number of this vehicle, it can be any arbitrary number you want and has no effect on the autopilot</p>
<ul>
<li>Range: -32768 32767</li>
</ul>


<h2>Channels to which ignore the safety switch state (BRD_SAFETY_MASK)</h2><em>Note: This parameter is for advanced users</em><br>

<p>A bitmask which controls what channels can move while the safety switch has not been pressed</p>
<ul>
<li>Bitmask: 0:Ch1,1:Ch2,2:Ch3,3:Ch4,4:Ch5,5:Ch6,6:Ch7,7:Ch8,8:Ch9,9:Ch10,10:Ch11,11:Ch12,12:Ch13,13:Ch14</li>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Target IMU temperature (BRD_IMU_TARGTEMP)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the target IMU temperature for boards with controllable IMU heating units. DO NOT SET -1 on The Cube. A value of -1 sets PH1 behaviour </p>
<ul>
<li>Range: -1 80</li>
<li>Units: degrees Celsius</li>
</ul>


<h2>Board type (BRD_TYPE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This allows selection of a PX4 or VRBRAIN board type. If set to zero then the board type is auto-detected (PX4)</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>AUTO</td></tr>
<tr><td>1</td><td>PX4V1</td></tr>
<tr><td>2</td><td>Pixhawk</td></tr>
<tr><td>3</td><td>Cube/Pixhawk2</td></tr>
<tr><td>4</td><td>Pixracer</td></tr>
<tr><td>5</td><td>PixhawkMini</td></tr>
<tr><td>6</td><td>Pixhawk2Slim</td></tr>
<tr><td>7</td><td>VRBrain 5.1</td></tr>
<tr><td>8</td><td>VRBrain 5.2</td></tr>
<tr><td>9</td><td>VR Micro Brain 5.1</td></tr>
<tr><td>10</td><td>VR Micro Brain 5.2</td></tr>
<tr><td>11</td><td>VRBrain Core 1.0</td></tr>
<tr><td>12</td><td>VRBrain 5.4</td></tr>
<tr><td>13</td><td>Intel Aero FC</td></tr>
<tr><td>20</td><td>AUAV2.1</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Enable IO co-processor (BRD_IO_ENABLE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This allows for the IO co-processor on FMUv1 and FMUv2 to be disabled</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Options for safety button behavior (BRD_SAFETYOPTION)</h2>

<p>This controls the activation of the safety button. It allows you to control if the safety button can be used for safety enable and/or disable, and whether the button is only active when disarmed</p>
<ul>
<li>Bitmask: 0:ActiveForSafetyEnable,1:ActiveForSafetyDisable,2:ActiveWhenArmed</li>
</ul>


<h2>microSD slowdown (BRD_SD_SLOWDOWN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is a scaling factor to slow down microSD operation. It can be used on flight board and microSD card combinations where full speed is not reliable. For normal full speed operation a value of 0 should be used.</p>
<ul>
<li>Range: 0 32</li>
<li>Increment: 1</li>
</ul>


<h2>Board options (BRD_OPTIONS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Board specific option flags</p>
<ul>
<li>Bitmask: 0:Enable hardware watchdog</li>
</ul>


<h1>BRD_RADIO Parameters</h1>


<h2>Set type of direct attached radio (BRD_RADIO_TYPE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This enables support for direct attached radio receivers</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>CYRF6936</td></tr>
</table>
</ul>


<h2>protocol (BRD_RADIO_PROT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Select air protocol</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Auto</td></tr>
<tr><td>1</td><td>DSM2</td></tr>
<tr><td>2</td><td>DSMX</td></tr>
</table>
</ul>


<h2>debug level (BRD_RADIO_DEBUG)</h2><em>Note: This parameter is for advanced users</em><br>

<p>radio debug level</p>
<ul>
<li>Range: 0 4</li>
</ul>


<h2>disable receive CRC (BRD_RADIO_DISCRC)</h2><em>Note: This parameter is for advanced users</em><br>

<p>disable receive CRC (for debug)</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>NotDisabled</td></tr>
<tr><td>1</td><td>Disabled</td></tr>
</table>
</ul>


<h2>RSSI signal strength (BRD_RADIO_SIGCH)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Channel to show receive RSSI signal strength, or zero for disabled</p>
<ul>
<li>Range: 0 16</li>
</ul>


<h2>Packet rate channel (BRD_RADIO_PPSCH)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Channel to show received packet-per-second rate, or zero for disabled</p>
<ul>
<li>Range: 0 16</li>
</ul>


<h2>Enable telemetry (BRD_RADIO_TELEM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>If this is non-zero then telemetry packets will be sent over DSM</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Telemetry Transmit power (BRD_RADIO_TXPOW)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Set telemetry transmit power. This is the power level (from 1 to 8) for telemetry packets sent from the RX to the TX</p>
<ul>
<li>Range: 1 8</li>
</ul>


<h2>Put radio into FCC test mode (BRD_RADIO_FCCTST)</h2><em>Note: This parameter is for advanced users</em><br>

<p>If this is enabled then the radio will continuously transmit as required for FCC testing. The transmit channel is set by the value of the parameter. The radio will not work for RC input while this is enabled</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>MinChannel</td></tr>
<tr><td>2</td><td>MidChannel</td></tr>
<tr><td>3</td><td>MaxChannel</td></tr>
<tr><td>4</td><td>MinChannelCW</td></tr>
<tr><td>5</td><td>MidChannelCW</td></tr>
<tr><td>6</td><td>MaxChannelCW</td></tr>
</table>
</ul>


<h2>Stick input mode (BRD_RADIO_STKMD)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This selects between different stick input modes. The default is mode2, which has throttle on the left stick and pitch on the right stick. You can instead set mode1, which has throttle on the right stick and pitch on the left stick.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>1</td><td>Mode1</td></tr>
<tr><td>2</td><td>Mode2</td></tr>
</table>
</ul>


<h2>Set radio to factory test channel (BRD_RADIO_TESTCH)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the radio to a fixed test channel for factory testing. Using a fixed channel avoids the need for binding in factory testing.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>TestChan1</td></tr>
<tr><td>2</td><td>TestChan2</td></tr>
<tr><td>3</td><td>TestChan3</td></tr>
<tr><td>4</td><td>TestChan4</td></tr>
<tr><td>5</td><td>TestChan5</td></tr>
<tr><td>6</td><td>TestChan6</td></tr>
<tr><td>7</td><td>TestChan7</td></tr>
<tr><td>8</td><td>TestChan8</td></tr>
</table>
</ul>


<h2>RSSI value channel for telemetry data on transmitter (BRD_RADIO_TSIGCH)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Channel to show telemetry RSSI value as received by TX</p>
<ul>
<li>Range: 0 16</li>
</ul>


<h2>Telemetry PPS channel (BRD_RADIO_TPPSCH)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Channel to show telemetry packets-per-second value, as received at TX</p>
<ul>
<li>Range: 0 16</li>
</ul>


<h2>Transmitter transmit power (BRD_RADIO_TXMAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Set transmitter maximum transmit power (from 1 to 8)</p>
<ul>
<li>Range: 1 8</li>
</ul>


<h2>Transmitter buzzer adjustment (BRD_RADIO_BZOFS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Set transmitter buzzer note adjustment (adjust frequency up)</p>
<ul>
<li>Range: 0 40</li>
</ul>


<h2>Auto-bind time (BRD_RADIO_ABTIME)</h2><em>Note: This parameter is for advanced users</em><br>

<p>When non-zero this sets the time with no transmitter packets before we start looking for auto-bind packets.</p>
<ul>
<li>Range: 0 120</li>
</ul>


<h2>Auto-bind level (BRD_RADIO_ABLVL)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the minimum RSSI of an auto-bind packet for it to be accepted. This should be set so that auto-bind will only happen at short range to minimise the change of an auto-bind happening accidentially</p>
<ul>
<li>Range: 0 31</li>
</ul>


<h1>BRD_RTC Parameters</h1>


<h2>Allowed sources of RTC time (BRD_RTC_TYPES)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Specifies which sources of UTC time will be accepted</p>
<ul>
<li>Bitmask: 0:GPS,1:MAVLINK_SYSTEM_TIME,2:HW</li>
</ul>


<h1>BTN_ Parameters</h1>


<h2>Enable button reporting (BTN_ENABLE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This enables the button checking module. When this is disabled the parameters for setting button inputs are not visible</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td> 1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>First button Pin (BTN_PIN1)</h2>

<p>Digital pin number for first button input. </p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>Disabled</td></tr>
<tr><td>50</td><td>Pixhawk AUXOUT1</td></tr>
<tr><td>51</td><td>Pixhawk AUXOUT2</td></tr>
<tr><td>52</td><td>Pixhawk AUXOUT3</td></tr>
<tr><td>53</td><td>Pixhawk AUXOUT4</td></tr>
<tr><td>54</td><td>Pixhawk AUXOUT5</td></tr>
<tr><td>55</td><td>Pixhawk AUXOUT6</td></tr>
<tr><td>111</td><td>PX4 FMU Relay1</td></tr>
<tr><td>112</td><td>PX4 FMU Relay2</td></tr>
<tr><td>113</td><td>PX4IO Relay1</td></tr>
<tr><td>114</td><td>PX4IO Relay2</td></tr>
<tr><td>115</td><td>PX4IO ACC1</td></tr>
<tr><td>116</td><td>PX4IO ACC2</td></tr>
</table>
</ul>


<h2>Second button Pin (BTN_PIN2)</h2>

<p>Digital pin number for second button input. </p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>Disabled</td></tr>
<tr><td>50</td><td>Pixhawk AUXOUT1</td></tr>
<tr><td>51</td><td>Pixhawk AUXOUT2</td></tr>
<tr><td>52</td><td>Pixhawk AUXOUT3</td></tr>
<tr><td>53</td><td>Pixhawk AUXOUT4</td></tr>
<tr><td>54</td><td>Pixhawk AUXOUT5</td></tr>
<tr><td>55</td><td>Pixhawk AUXOUT6</td></tr>
<tr><td>111</td><td>PX4 FMU Relay1</td></tr>
<tr><td>112</td><td>PX4 FMU Relay2</td></tr>
<tr><td>113</td><td>PX4IO Relay1</td></tr>
<tr><td>114</td><td>PX4IO Relay2</td></tr>
<tr><td>115</td><td>PX4IO ACC1</td></tr>
<tr><td>116</td><td>PX4IO ACC2</td></tr>
</table>
</ul>


<h2>Third button Pin (BTN_PIN3)</h2>

<p>Digital pin number for third button input. </p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>Disabled</td></tr>
<tr><td>50</td><td>Pixhawk AUXOUT1</td></tr>
<tr><td>51</td><td>Pixhawk AUXOUT2</td></tr>
<tr><td>52</td><td>Pixhawk AUXOUT3</td></tr>
<tr><td>53</td><td>Pixhawk AUXOUT4</td></tr>
<tr><td>54</td><td>Pixhawk AUXOUT5</td></tr>
<tr><td>55</td><td>Pixhawk AUXOUT6</td></tr>
<tr><td>111</td><td>PX4 FMU Relay1</td></tr>
<tr><td>112</td><td>PX4 FMU Relay2</td></tr>
<tr><td>113</td><td>PX4IO Relay1</td></tr>
<tr><td>114</td><td>PX4IO Relay2</td></tr>
<tr><td>115</td><td>PX4IO ACC1</td></tr>
<tr><td>116</td><td>PX4IO ACC2</td></tr>
</table>
</ul>


<h2>Fourth button Pin (BTN_PIN4)</h2>

<p>Digital pin number for fourth button input. </p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>Disabled</td></tr>
<tr><td>50</td><td>Pixhawk AUXOUT1</td></tr>
<tr><td>51</td><td>Pixhawk AUXOUT2</td></tr>
<tr><td>52</td><td>Pixhawk AUXOUT3</td></tr>
<tr><td>53</td><td>Pixhawk AUXOUT4</td></tr>
<tr><td>54</td><td>Pixhawk AUXOUT5</td></tr>
<tr><td>55</td><td>Pixhawk AUXOUT6</td></tr>
<tr><td>111</td><td>PX4 FMU Relay1</td></tr>
<tr><td>112</td><td>PX4 FMU Relay2</td></tr>
<tr><td>113</td><td>PX4IO Relay1</td></tr>
<tr><td>114</td><td>PX4IO Relay2</td></tr>
<tr><td>115</td><td>PX4IO ACC1</td></tr>
<tr><td>116</td><td>PX4IO ACC2</td></tr>
</table>
</ul>


<h2>Report send time (BTN_REPORT_SEND)</h2>

<p>The duration in seconds that a BUTTON_CHANGE report is repeatedly sent to the GCS regarding a button changing state. Note that the BUTTON_CHANGE message is MAVLink2 only.</p>
<ul>
<li>Range: 0 3600</li>
</ul>


<h1>CAM_ Parameters</h1>


<h2>Camera shutter (trigger) type (CAM_TRIGG_TYPE)</h2>

<p>how to trigger the camera to take a picture</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Servo</td></tr>
<tr><td>1</td><td>Relay</td></tr>
</table>
</ul>


<h2>Duration that shutter is held open (CAM_DURATION)</h2>

<p>How long the shutter will be held open in 10ths of a second (i.e. enter 10 for 1second, 50 for 5seconds)</p>
<ul>
<li>Range: 0 50</li>
<li>Units: deciseconds</li>
</ul>


<h2>Servo ON PWM value (CAM_SERVO_ON)</h2>

<p>PWM value in microseconds to move servo to when shutter is activated</p>
<ul>
<li>Range: 1000 2000</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Servo OFF PWM value (CAM_SERVO_OFF)</h2>

<p>PWM value in microseconds to move servo to when shutter is deactivated</p>
<ul>
<li>Range: 1000 2000</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Camera trigger distance (CAM_TRIGG_DIST)</h2>

<p>Distance in meters between camera triggers. If this value is non-zero then the camera will trigger whenever the GPS position changes by this number of meters regardless of what mode the APM is in. Note that this parameter can also be set in an auto mission using the DO_SET_CAM_TRIGG_DIST command, allowing you to enable/disable the triggering of the camera during the flight.</p>
<ul>
<li>Range: 0 1000</li>
<li>Units: meters</li>
</ul>


<h2>Relay ON value (CAM_RELAY_ON)</h2>

<p>This sets whether the relay goes high or low when it triggers. Note that you should also set RELAY_DEFAULT appropriately for your camera</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Low</td></tr>
<tr><td>1</td><td>High</td></tr>
</table>
</ul>


<h2>Minimum time between photos (CAM_MIN_INTERVAL)</h2>

<p>Postpone shooting if previous picture was taken less than preset time(ms) ago.</p>
<ul>
<li>Range: 0 10000</li>
<li>Units: milliseconds</li>
</ul>


<h2>Maximum photo roll angle. (CAM_MAX_ROLL)</h2>

<p>Postpone shooting if roll is greater than limit. (0=Disable, will shoot regardless of roll).</p>
<ul>
<li>Range: 0 180</li>
<li>Units: degrees</li>
</ul>


<h2>Camera feedback pin (CAM_FEEDBACK_PIN)</h2>

<p>pin number to use for save accurate camera feedback messages. If set to -1 then don't use a pin flag for this, otherwise this is a pin number which if held high after a picture trigger order, will save camera messages when camera really takes a picture. A universal camera hot shoe is needed. The pin should be held high for at least 2 milliseconds for reliable trigger detection. See also the CAM_FEEDBACK_POL option. If using AUX4 pin on a Pixhawk then a fast capture method is used that allows for the trigger time to be as short as one microsecond.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>Disabled</td></tr>
<tr><td>50</td><td>PX4 AUX1</td></tr>
<tr><td>51</td><td>PX4 AUX2</td></tr>
<tr><td>52</td><td>PX4 AUX3</td></tr>
<tr><td>53</td><td>PX4 AUX4(fast capture)</td></tr>
<tr><td>54</td><td>PX4 AUX5</td></tr>
<tr><td>55</td><td>PX4 AUX6</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Camera feedback pin polarity (CAM_FEEDBACK_POL)</h2>

<p>Polarity for feedback pin. If this is 1 then the feedback pin should go high on trigger. If set to 0 then it should go low</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>TriggerLow</td></tr>
<tr><td>1</td><td>TriggerHigh</td></tr>
</table>
</ul>


<h2>Distance-trigging in AUTO mode only (CAM_AUTO_ONLY)</h2>

<p>When enabled, trigging by distance is done in AUTO mode only.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Always</td></tr>
<tr><td>1</td><td>Only when in AUTO</td></tr>
</table>
</ul>


<h1>CAN_D1_ Parameters</h1>


<h2>Enable use of specific protocol over virtual driver (CAN_D1_PROTOCOL)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Enabling this option starts selected protocol that will use this virtual driver</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>UAVCAN</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h1>CAN_D1_UC_ Parameters</h1>


<h2>UAVCAN node that is used for this network (CAN_D1_UC_NODE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>UAVCAN node should be set implicitly</p>
<ul>
<li>Range: 1 250</li>
</ul>


<h2>RC Out channels to be transmitted as servo over UAVCAN (CAN_D1_UC_SRV_BM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Bitmask with one set for channel to be transmitted as a servo command over UAVCAN</p>
<ul>
<li>Bitmask: 0: Servo 1, 1: Servo 2, 2: Servo 3, 3: Servo 4, 4: Servo 5, 5: Servo 6, 6: Servo 7, 7: Servo 8, 8: Servo 9, 9: Servo 10, 10: Servo 11, 11: Servo 12, 12: Servo 13, 13: Servo 14, 14: Servo 15</li>
</ul>


<h2>RC Out channels to be transmitted as ESC over UAVCAN (CAN_D1_UC_ESC_BM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Bitmask with one set for channel to be transmitted as a ESC command over UAVCAN</p>
<ul>
<li>Bitmask: 0: ESC 1, 1: ESC 2, 2: ESC 3, 3: ESC 4, 4: ESC 5, 5: ESC 6, 6: ESC 7, 7: ESC 8, 8: ESC 9, 9: ESC 10, 10: ESC 11, 11: ESC 12, 12: ESC 13, 13: ESC 14, 14: ESC 15, 15: ESC 16</li>
</ul>


<h2>Servo output rate (CAN_D1_UC_SRV_RT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Maximum transmit rate for servo outputs</p>
<ul>
<li>Range: 1 200</li>
<li>Units: hertz</li>
</ul>


<h1>CAN_D2_ Parameters</h1>


<h2>Enable use of specific protocol over virtual driver (CAN_D2_PROTOCOL)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Enabling this option starts selected protocol that will use this virtual driver</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>UAVCAN</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h1>CAN_D2_UC_ Parameters</h1>


<h2>UAVCAN node that is used for this network (CAN_D2_UC_NODE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>UAVCAN node should be set implicitly</p>
<ul>
<li>Range: 1 250</li>
</ul>


<h2>RC Out channels to be transmitted as servo over UAVCAN (CAN_D2_UC_SRV_BM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Bitmask with one set for channel to be transmitted as a servo command over UAVCAN</p>
<ul>
<li>Bitmask: 0: Servo 1, 1: Servo 2, 2: Servo 3, 3: Servo 4, 4: Servo 5, 5: Servo 6, 6: Servo 7, 7: Servo 8, 8: Servo 9, 9: Servo 10, 10: Servo 11, 11: Servo 12, 12: Servo 13, 13: Servo 14, 14: Servo 15</li>
</ul>


<h2>RC Out channels to be transmitted as ESC over UAVCAN (CAN_D2_UC_ESC_BM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Bitmask with one set for channel to be transmitted as a ESC command over UAVCAN</p>
<ul>
<li>Bitmask: 0: ESC 1, 1: ESC 2, 2: ESC 3, 3: ESC 4, 4: ESC 5, 5: ESC 6, 6: ESC 7, 7: ESC 8, 8: ESC 9, 9: ESC 10, 10: ESC 11, 11: ESC 12, 12: ESC 13, 13: ESC 14, 14: ESC 15, 15: ESC 16</li>
</ul>


<h2>Servo output rate (CAN_D2_UC_SRV_RT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Maximum transmit rate for servo outputs</p>
<ul>
<li>Range: 1 200</li>
<li>Units: hertz</li>
</ul>


<h1>CAN_D3_ Parameters</h1>


<h2>Enable use of specific protocol over virtual driver (CAN_D3_PROTOCOL)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Enabling this option starts selected protocol that will use this virtual driver</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>UAVCAN</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h1>CAN_D3_UC_ Parameters</h1>


<h2>UAVCAN node that is used for this network (CAN_D3_UC_NODE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>UAVCAN node should be set implicitly</p>
<ul>
<li>Range: 1 250</li>
</ul>


<h2>RC Out channels to be transmitted as servo over UAVCAN (CAN_D3_UC_SRV_BM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Bitmask with one set for channel to be transmitted as a servo command over UAVCAN</p>
<ul>
<li>Bitmask: 0: Servo 1, 1: Servo 2, 2: Servo 3, 3: Servo 4, 4: Servo 5, 5: Servo 6, 6: Servo 7, 7: Servo 8, 8: Servo 9, 9: Servo 10, 10: Servo 11, 11: Servo 12, 12: Servo 13, 13: Servo 14, 14: Servo 15</li>
</ul>


<h2>RC Out channels to be transmitted as ESC over UAVCAN (CAN_D3_UC_ESC_BM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Bitmask with one set for channel to be transmitted as a ESC command over UAVCAN</p>
<ul>
<li>Bitmask: 0: ESC 1, 1: ESC 2, 2: ESC 3, 3: ESC 4, 4: ESC 5, 5: ESC 6, 6: ESC 7, 7: ESC 8, 8: ESC 9, 9: ESC 10, 10: ESC 11, 11: ESC 12, 12: ESC 13, 13: ESC 14, 14: ESC 15, 15: ESC 16</li>
</ul>


<h2>Servo output rate (CAN_D3_UC_SRV_RT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Maximum transmit rate for servo outputs</p>
<ul>
<li>Range: 1 200</li>
<li>Units: hertz</li>
</ul>


<h1>CAN_P1_ Parameters</h1>


<h2>Index of virtual driver to be used with physical CAN interface (CAN_P1_DRIVER)</h2>

<p>Enabling this option enables use of CAN buses.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>First driver</td></tr>
<tr><td>2</td><td>Second driver</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Bitrate of CAN interface (CAN_P1_BITRATE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Bit rate can be set up to from 10000 to 1000000</p>
<ul>
<li>Range: 10000 1000000</li>
</ul>


<h2>Level of debug for CAN devices (CAN_P1_DEBUG)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Enabling this option will provide debug messages</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Major messages</td></tr>
<tr><td>2</td><td>All messages</td></tr>
</table>
</ul>


<h1>CAN_P2_ Parameters</h1>


<h2>Index of virtual driver to be used with physical CAN interface (CAN_P2_DRIVER)</h2>

<p>Enabling this option enables use of CAN buses.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>First driver</td></tr>
<tr><td>2</td><td>Second driver</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Bitrate of CAN interface (CAN_P2_BITRATE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Bit rate can be set up to from 10000 to 1000000</p>
<ul>
<li>Range: 10000 1000000</li>
</ul>


<h2>Level of debug for CAN devices (CAN_P2_DEBUG)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Enabling this option will provide debug messages</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Major messages</td></tr>
<tr><td>2</td><td>All messages</td></tr>
</table>
</ul>


<h1>CAN_P3_ Parameters</h1>


<h2>Index of virtual driver to be used with physical CAN interface (CAN_P3_DRIVER)</h2>

<p>Enabling this option enables use of CAN buses.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>First driver</td></tr>
<tr><td>2</td><td>Second driver</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Bitrate of CAN interface (CAN_P3_BITRATE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Bit rate can be set up to from 10000 to 1000000</p>
<ul>
<li>Range: 10000 1000000</li>
</ul>


<h2>Level of debug for CAN devices (CAN_P3_DEBUG)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Enabling this option will provide debug messages</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Major messages</td></tr>
<tr><td>2</td><td>All messages</td></tr>
</table>
</ul>


<h1>CHUTE_ Parameters</h1>


<h2>Parachute release enabled or disabled (CHUTE_ENABLED)</h2>

<p>Parachute release enabled or disabled</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Parachute release mechanism type (relay or servo) (CHUTE_TYPE)</h2>

<p>Parachute release mechanism type (relay or servo)</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>First Relay</td></tr>
<tr><td>1</td><td>Second Relay</td></tr>
<tr><td>2</td><td>Third Relay</td></tr>
<tr><td>3</td><td>Fourth Relay</td></tr>
<tr><td>10</td><td>Servo</td></tr>
</table>
</ul>


<h2>Parachute Servo ON PWM value (CHUTE_SERVO_ON)</h2>

<p>Parachute Servo PWM value in microseconds when parachute is released</p>
<ul>
<li>Range: 1000 2000</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Servo OFF PWM value (CHUTE_SERVO_OFF)</h2>

<p>Parachute Servo PWM value in microseconds when parachute is not released</p>
<ul>
<li>Range: 1000 2000</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Parachute min altitude in meters above home (CHUTE_ALT_MIN)</h2>

<p>Parachute min altitude above home.  Parachute will not be released below this altitude.  0 to disable alt check.</p>
<ul>
<li>Range: 0 32000</li>
<li>Increment: 1</li>
<li>Units: meters</li>
</ul>


<h2>Parachute release delay (CHUTE_DELAY_MS)</h2>

<p>Delay in millseconds between motor stop and chute release</p>
<ul>
<li>Range: 0 5000</li>
<li>Increment: 1</li>
<li>Units: milliseconds</li>
</ul>


<h1>CIRCLE_ Parameters</h1>


<h2>Circle Radius (CIRCLE_RADIUS)</h2>

<p>Defines the radius of the circle the vehicle will fly when in Circle flight mode</p>
<ul>
<li>Range: 0 10000</li>
<li>Increment: 100</li>
<li>Units: centimeters</li>
</ul>


<h2>Circle rate (CIRCLE_RATE)</h2>

<p>Circle mode's turn rate in deg/sec.  Positive to turn clockwise, negative for counter clockwise</p>
<ul>
<li>Range: -90 90</li>
<li>Increment: 1</li>
<li>Units: degrees per second</li>
</ul>


<h1>COMPASS_ Parameters</h1>


<h2>Compass offsets in milligauss on the X axis (COMPASS_OFS_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Offset to be added to the compass x-axis values to compensate for metal in the frame</p>
<ul>
<li>Range: -400 400</li>
<li>Increment: 1</li>
<li>Units: milligauss</li>
</ul>


<h2>Compass offsets in milligauss on the Y axis (COMPASS_OFS_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Offset to be added to the compass y-axis values to compensate for metal in the frame</p>
<ul>
<li>Range: -400 400</li>
<li>Increment: 1</li>
<li>Units: milligauss</li>
</ul>


<h2>Compass offsets in milligauss on the Z axis (COMPASS_OFS_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Offset to be added to the compass z-axis values to compensate for metal in the frame</p>
<ul>
<li>Range: -400 400</li>
<li>Increment: 1</li>
<li>Units: milligauss</li>
</ul>


<h2>Compass declination (COMPASS_DEC)</h2>

<p>An angle to compensate between the true north and magnetic north</p>
<ul>
<li>Range: -3.142 3.142</li>
<li>Increment: 0.01</li>
<li>Units: radians</li>
</ul>


<h2>Learn compass offsets automatically (COMPASS_LEARN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Enable or disable the automatic learning of compass offsets. You can enable learning either using a compass-only method that is suitable only for fixed wing aircraft or using the offsets learnt by the active EKF state estimator. If this option is enabled then the learnt offsets are saved when you disarm the vehicle.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Internal-Learning</td></tr>
<tr><td>2</td><td>EKF-Learning</td></tr>
</table>
</ul>


<h2>Use compass for yaw (COMPASS_USE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Enable or disable the use of the compass (instead of the GPS) for determining heading</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Auto Declination (COMPASS_AUTODEC)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Enable or disable the automatic calculation of the declination based on gps location</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Motor interference compensation type (COMPASS_MOTCT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Set motor interference compensation type to disabled, throttle or current.  Do not change manually.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Use Throttle</td></tr>
<tr><td>2</td><td>Use Current</td></tr>
</table>
</ul>


<h2>Motor interference compensation for body frame X axis (COMPASS_MOT_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Multiplied by the current throttle and added to the compass's x-axis values to compensate for motor interference (Offset per Amp or at Full Throttle)</p>
<ul>
<li>Range: -1000 1000</li>
<li>Increment: 1</li>
<li>Units: milligauss per ampere</li>
</ul>


<h2>Motor interference compensation for body frame Y axis (COMPASS_MOT_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Multiplied by the current throttle and added to the compass's y-axis values to compensate for motor interference (Offset per Amp or at Full Throttle)</p>
<ul>
<li>Range: -1000 1000</li>
<li>Increment: 1</li>
<li>Units: milligauss per ampere</li>
</ul>


<h2>Motor interference compensation for body frame Z axis (COMPASS_MOT_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Multiplied by the current throttle and added to the compass's z-axis values to compensate for motor interference (Offset per Amp or at Full Throttle)</p>
<ul>
<li>Range: -1000 1000</li>
<li>Increment: 1</li>
<li>Units: milligauss per ampere</li>
</ul>


<h2>Compass orientation (COMPASS_ORIENT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>The orientation of the first external compass relative to the vehicle frame. This value will be ignored unless this compass is set as an external compass. When set correctly in the northern hemisphere, pointing the nose and right side down should increase the MagX and MagY values respectively. Rolling the vehicle upside down should decrease the MagZ value. For southern hemisphere, switch increase and decrease. NOTE: For internal compasses, AHRS_ORIENT is used.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>Yaw45</td></tr>
<tr><td>2</td><td>Yaw90</td></tr>
<tr><td>3</td><td>Yaw135</td></tr>
<tr><td>4</td><td>Yaw180</td></tr>
<tr><td>5</td><td>Yaw225</td></tr>
<tr><td>6</td><td>Yaw270</td></tr>
<tr><td>7</td><td>Yaw315</td></tr>
<tr><td>8</td><td>Roll180</td></tr>
<tr><td>9</td><td>Roll180Yaw45</td></tr>
<tr><td>10</td><td>Roll180Yaw90</td></tr>
<tr><td>11</td><td>Roll180Yaw135</td></tr>
<tr><td>12</td><td>Pitch180</td></tr>
<tr><td>13</td><td>Roll180Yaw225</td></tr>
<tr><td>14</td><td>Roll180Yaw270</td></tr>
<tr><td>15</td><td>Roll180Yaw315</td></tr>
<tr><td>16</td><td>Roll90</td></tr>
<tr><td>17</td><td>Roll90Yaw45</td></tr>
<tr><td>18</td><td>Roll90Yaw90</td></tr>
<tr><td>19</td><td>Roll90Yaw135</td></tr>
<tr><td>20</td><td>Roll270</td></tr>
<tr><td>21</td><td>Roll270Yaw45</td></tr>
<tr><td>22</td><td>Roll270Yaw90</td></tr>
<tr><td>23</td><td>Roll270Yaw135</td></tr>
<tr><td>24</td><td>Pitch90</td></tr>
<tr><td>25</td><td>Pitch270</td></tr>
<tr><td>26</td><td>Pitch180Yaw90</td></tr>
<tr><td>27</td><td>Pitch180Yaw270</td></tr>
<tr><td>28</td><td>Roll90Pitch90</td></tr>
<tr><td>29</td><td>Roll180Pitch90</td></tr>
<tr><td>30</td><td>Roll270Pitch90</td></tr>
<tr><td>31</td><td>Roll90Pitch180</td></tr>
<tr><td>32</td><td>Roll270Pitch180</td></tr>
<tr><td>33</td><td>Roll90Pitch270</td></tr>
<tr><td>34</td><td>Roll180Pitch270</td></tr>
<tr><td>35</td><td>Roll270Pitch270</td></tr>
<tr><td>36</td><td>Roll90Pitch180Yaw90</td></tr>
<tr><td>37</td><td>Roll90Yaw270</td></tr>
<tr><td>38</td><td>Yaw293Pitch68Roll180</td></tr>
<tr><td>39</td><td>Pitch315</td></tr>
<tr><td>40</td><td>Roll90Pitch315</td></tr>
</table>
</ul>


<h2>Compass is attached via an external cable (COMPASS_EXTERNAL)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Configure compass so it is attached externally. This is auto-detected on PX4 and Pixhawk. Set to 1 if the compass is externally connected. When externally connected the COMPASS_ORIENT option operates independently of the AHRS_ORIENTATION board orientation option. If set to 0 or 1 then auto-detection by bus connection can override the value. If set to 2 then auto-detection will be disabled.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Internal</td></tr>
<tr><td>1</td><td>External</td></tr>
<tr><td>2</td><td>ForcedExternal</td></tr>
</table>
</ul>


<h2>Compass2 offsets in milligauss on the X axis (COMPASS_OFS2_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Offset to be added to compass2's x-axis values to compensate for metal in the frame</p>
<ul>
<li>Range: -400 400</li>
<li>Increment: 1</li>
<li>Units: milligauss</li>
</ul>


<h2>Compass2 offsets in milligauss on the Y axis (COMPASS_OFS2_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Offset to be added to compass2's y-axis values to compensate for metal in the frame</p>
<ul>
<li>Range: -400 400</li>
<li>Increment: 1</li>
<li>Units: milligauss</li>
</ul>


<h2>Compass2 offsets in milligauss on the Z axis (COMPASS_OFS2_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Offset to be added to compass2's z-axis values to compensate for metal in the frame</p>
<ul>
<li>Range: -400 400</li>
<li>Increment: 1</li>
<li>Units: milligauss</li>
</ul>


<h2>Motor interference compensation to compass2 for body frame X axis (COMPASS_MOT2_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Multiplied by the current throttle and added to compass2's x-axis values to compensate for motor interference (Offset per Amp or at Full Throttle)</p>
<ul>
<li>Range: -1000 1000</li>
<li>Increment: 1</li>
<li>Units: milligauss per ampere</li>
</ul>


<h2>Motor interference compensation to compass2 for body frame Y axis (COMPASS_MOT2_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Multiplied by the current throttle and added to compass2's y-axis values to compensate for motor interference (Offset per Amp or at Full Throttle)</p>
<ul>
<li>Range: -1000 1000</li>
<li>Increment: 1</li>
<li>Units: milligauss per ampere</li>
</ul>


<h2>Motor interference compensation to compass2 for body frame Z axis (COMPASS_MOT2_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Multiplied by the current throttle and added to compass2's z-axis values to compensate for motor interference (Offset per Amp or at Full Throttle)</p>
<ul>
<li>Range: -1000 1000</li>
<li>Increment: 1</li>
<li>Units: milligauss per ampere</li>
</ul>


<h2>Choose primary compass (COMPASS_PRIMARY)</h2><em>Note: This parameter is for advanced users</em><br>

<p>If more than one compass is available, this selects which compass is the primary. When external compasses are connected, they will be ordered first. NOTE: If no external compass is attached, this parameter is ignored.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>FirstCompass</td></tr>
<tr><td>1</td><td>SecondCompass</td></tr>
<tr><td>2</td><td>ThirdCompass</td></tr>
</table>
</ul>


<h2>Compass3 offsets in milligauss on the X axis (COMPASS_OFS3_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Offset to be added to compass3's x-axis values to compensate for metal in the frame</p>
<ul>
<li>Range: -400 400</li>
<li>Increment: 1</li>
<li>Units: milligauss</li>
</ul>


<h2>Compass3 offsets in milligauss on the Y axis (COMPASS_OFS3_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Offset to be added to compass3's y-axis values to compensate for metal in the frame</p>
<ul>
<li>Range: -400 400</li>
<li>Increment: 1</li>
<li>Units: milligauss</li>
</ul>


<h2>Compass3 offsets in milligauss on the Z axis (COMPASS_OFS3_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Offset to be added to compass3's z-axis values to compensate for metal in the frame</p>
<ul>
<li>Range: -400 400</li>
<li>Increment: 1</li>
<li>Units: milligauss</li>
</ul>


<h2>Motor interference compensation to compass3 for body frame X axis (COMPASS_MOT3_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Multiplied by the current throttle and added to compass3's x-axis values to compensate for motor interference (Offset per Amp or at Full Throttle)</p>
<ul>
<li>Range: -1000 1000</li>
<li>Increment: 1</li>
<li>Units: milligauss per ampere</li>
</ul>


<h2>Motor interference compensation to compass3 for body frame Y axis (COMPASS_MOT3_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Multiplied by the current throttle and added to compass3's y-axis values to compensate for motor interference (Offset per Amp or at Full Throttle)</p>
<ul>
<li>Range: -1000 1000</li>
<li>Increment: 1</li>
<li>Units: milligauss per ampere</li>
</ul>


<h2>Motor interference compensation to compass3 for body frame Z axis (COMPASS_MOT3_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Multiplied by the current throttle and added to compass3's z-axis values to compensate for motor interference (Offset per Amp or at Full Throttle)</p>
<ul>
<li>Range: -1000 1000</li>
<li>Increment: 1</li>
<li>Units: milligauss per ampere</li>
</ul>


<h2>Compass device id (COMPASS_DEV_ID)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Compass device id.  Automatically detected, do not set manually</p>
<ul>
</ul>


<h2>Compass2 device id (COMPASS_DEV_ID2)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Second compass's device id.  Automatically detected, do not set manually</p>
<ul>
</ul>


<h2>Compass3 device id (COMPASS_DEV_ID3)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Third compass's device id.  Automatically detected, do not set manually</p>
<ul>
</ul>


<h2>Compass2 used for yaw (COMPASS_USE2)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Enable or disable the second compass for determining heading.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Compass2 orientation (COMPASS_ORIENT2)</h2><em>Note: This parameter is for advanced users</em><br>

<p>The orientation of a second external compass relative to the vehicle frame. This value will be ignored unless this compass is set as an external compass. When set correctly in the northern hemisphere, pointing the nose and right side down should increase the MagX and MagY values respectively. Rolling the vehicle upside down should decrease the MagZ value. For southern hemisphere, switch increase and decrease. NOTE: For internal compasses, AHRS_ORIENT is used.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>Yaw45</td></tr>
<tr><td>2</td><td>Yaw90</td></tr>
<tr><td>3</td><td>Yaw135</td></tr>
<tr><td>4</td><td>Yaw180</td></tr>
<tr><td>5</td><td>Yaw225</td></tr>
<tr><td>6</td><td>Yaw270</td></tr>
<tr><td>7</td><td>Yaw315</td></tr>
<tr><td>8</td><td>Roll180</td></tr>
<tr><td>9</td><td>Roll180Yaw45</td></tr>
<tr><td>10</td><td>Roll180Yaw90</td></tr>
<tr><td>11</td><td>Roll180Yaw135</td></tr>
<tr><td>12</td><td>Pitch180</td></tr>
<tr><td>13</td><td>Roll180Yaw225</td></tr>
<tr><td>14</td><td>Roll180Yaw270</td></tr>
<tr><td>15</td><td>Roll180Yaw315</td></tr>
<tr><td>16</td><td>Roll90</td></tr>
<tr><td>17</td><td>Roll90Yaw45</td></tr>
<tr><td>18</td><td>Roll90Yaw90</td></tr>
<tr><td>19</td><td>Roll90Yaw135</td></tr>
<tr><td>20</td><td>Roll270</td></tr>
<tr><td>21</td><td>Roll270Yaw45</td></tr>
<tr><td>22</td><td>Roll270Yaw90</td></tr>
<tr><td>23</td><td>Roll270Yaw135</td></tr>
<tr><td>24</td><td>Pitch90</td></tr>
<tr><td>25</td><td>Pitch270</td></tr>
<tr><td>26</td><td>Pitch180Yaw90</td></tr>
<tr><td>27</td><td>Pitch180Yaw270</td></tr>
<tr><td>28</td><td>Roll90Pitch90</td></tr>
<tr><td>29</td><td>Roll180Pitch90</td></tr>
<tr><td>30</td><td>Roll270Pitch90</td></tr>
<tr><td>31</td><td>Roll90Pitch180</td></tr>
<tr><td>32</td><td>Roll270Pitch180</td></tr>
<tr><td>33</td><td>Roll90Pitch270</td></tr>
<tr><td>34</td><td>Roll180Pitch270</td></tr>
<tr><td>35</td><td>Roll270Pitch270</td></tr>
<tr><td>36</td><td>Roll90Pitch180Yaw90</td></tr>
<tr><td>37</td><td>Roll90Yaw270</td></tr>
<tr><td>38</td><td>Yaw293Pitch68Roll180</td></tr>
<tr><td>39</td><td>Pitch315</td></tr>
<tr><td>40</td><td>Roll90Pitch315</td></tr>
</table>
</ul>


<h2>Compass2 is attached via an external cable (COMPASS_EXTERN2)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Configure second compass so it is attached externally. This is auto-detected on PX4 and Pixhawk. If set to 0 or 1 then auto-detection by bus connection can override the value. If set to 2 then auto-detection will be disabled.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Internal</td></tr>
<tr><td>1</td><td>External</td></tr>
<tr><td>2</td><td>ForcedExternal</td></tr>
</table>
</ul>


<h2>Compass3 used for yaw (COMPASS_USE3)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Enable or disable the third compass for determining heading.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Compass3 orientation (COMPASS_ORIENT3)</h2><em>Note: This parameter is for advanced users</em><br>

<p>The orientation of a third external compass relative to the vehicle frame. This value will be ignored unless this compass is set as an external compass. When set correctly in the northern hemisphere, pointing the nose and right side down should increase the MagX and MagY values respectively. Rolling the vehicle upside down should decrease the MagZ value. For southern hemisphere, switch increase and decrease. NOTE: For internal compasses, AHRS_ORIENT is used.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>Yaw45</td></tr>
<tr><td>2</td><td>Yaw90</td></tr>
<tr><td>3</td><td>Yaw135</td></tr>
<tr><td>4</td><td>Yaw180</td></tr>
<tr><td>5</td><td>Yaw225</td></tr>
<tr><td>6</td><td>Yaw270</td></tr>
<tr><td>7</td><td>Yaw315</td></tr>
<tr><td>8</td><td>Roll180</td></tr>
<tr><td>9</td><td>Roll180Yaw45</td></tr>
<tr><td>10</td><td>Roll180Yaw90</td></tr>
<tr><td>11</td><td>Roll180Yaw135</td></tr>
<tr><td>12</td><td>Pitch180</td></tr>
<tr><td>13</td><td>Roll180Yaw225</td></tr>
<tr><td>14</td><td>Roll180Yaw270</td></tr>
<tr><td>15</td><td>Roll180Yaw315</td></tr>
<tr><td>16</td><td>Roll90</td></tr>
<tr><td>17</td><td>Roll90Yaw45</td></tr>
<tr><td>18</td><td>Roll90Yaw90</td></tr>
<tr><td>19</td><td>Roll90Yaw135</td></tr>
<tr><td>20</td><td>Roll270</td></tr>
<tr><td>21</td><td>Roll270Yaw45</td></tr>
<tr><td>22</td><td>Roll270Yaw90</td></tr>
<tr><td>23</td><td>Roll270Yaw135</td></tr>
<tr><td>24</td><td>Pitch90</td></tr>
<tr><td>25</td><td>Pitch270</td></tr>
<tr><td>26</td><td>Pitch180Yaw90</td></tr>
<tr><td>27</td><td>Pitch180Yaw270</td></tr>
<tr><td>28</td><td>Roll90Pitch90</td></tr>
<tr><td>29</td><td>Roll180Pitch90</td></tr>
<tr><td>30</td><td>Roll270Pitch90</td></tr>
<tr><td>31</td><td>Roll90Pitch180</td></tr>
<tr><td>32</td><td>Roll270Pitch180</td></tr>
<tr><td>33</td><td>Roll90Pitch270</td></tr>
<tr><td>34</td><td>Roll180Pitch270</td></tr>
<tr><td>35</td><td>Roll270Pitch270</td></tr>
<tr><td>36</td><td>Roll90Pitch180Yaw90</td></tr>
<tr><td>37</td><td>Roll90Yaw270</td></tr>
<tr><td>38</td><td>Yaw293Pitch68Roll180</td></tr>
<tr><td>39</td><td>Pitch315</td></tr>
<tr><td>40</td><td>Roll90Pitch315</td></tr>
</table>
</ul>


<h2>Compass3 is attached via an external cable (COMPASS_EXTERN3)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Configure third compass so it is attached externally. This is auto-detected on PX4 and Pixhawk. If set to 0 or 1 then auto-detection by bus connection can override the value. If set to 2 then auto-detection will be disabled.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Internal</td></tr>
<tr><td>1</td><td>External</td></tr>
<tr><td>2</td><td>ForcedExternal</td></tr>
</table>
</ul>


<h2>Compass soft-iron diagonal X component (COMPASS_DIA_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>DIA_X in the compass soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]</p>
<ul>
</ul>


<h2>Compass soft-iron diagonal Y component (COMPASS_DIA_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>DIA_Y in the compass soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]</p>
<ul>
</ul>


<h2>Compass soft-iron diagonal Z component (COMPASS_DIA_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>DIA_Z in the compass soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]</p>
<ul>
</ul>


<h2>Compass soft-iron off-diagonal X component (COMPASS_ODI_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>ODI_X in the compass soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]</p>
<ul>
</ul>


<h2>Compass soft-iron off-diagonal Y component (COMPASS_ODI_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>ODI_Y in the compass soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]</p>
<ul>
</ul>


<h2>Compass soft-iron off-diagonal Z component (COMPASS_ODI_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>ODI_Z in the compass soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]</p>
<ul>
</ul>


<h2>Compass2 soft-iron diagonal X component (COMPASS_DIA2_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>DIA_X in the compass2 soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]</p>
<ul>
</ul>


<h2>Compass2 soft-iron diagonal Y component (COMPASS_DIA2_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>DIA_Y in the compass2 soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]</p>
<ul>
</ul>


<h2>Compass2 soft-iron diagonal Z component (COMPASS_DIA2_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>DIA_Z in the compass2 soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]</p>
<ul>
</ul>


<h2>Compass2 soft-iron off-diagonal X component (COMPASS_ODI2_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>ODI_X in the compass2 soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]</p>
<ul>
</ul>


<h2>Compass2 soft-iron off-diagonal Y component (COMPASS_ODI2_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>ODI_Y in the compass2 soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]</p>
<ul>
</ul>


<h2>Compass2 soft-iron off-diagonal Z component (COMPASS_ODI2_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>ODI_Z in the compass2 soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]</p>
<ul>
</ul>


<h2>Compass3 soft-iron diagonal X component (COMPASS_DIA3_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>DIA_X in the compass3 soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]</p>
<ul>
</ul>


<h2>Compass3 soft-iron diagonal Y component (COMPASS_DIA3_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>DIA_Y in the compass3 soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]</p>
<ul>
</ul>


<h2>Compass3 soft-iron diagonal Z component (COMPASS_DIA3_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>DIA_Z in the compass3 soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]</p>
<ul>
</ul>


<h2>Compass3 soft-iron off-diagonal X component (COMPASS_ODI3_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>ODI_X in the compass3 soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]</p>
<ul>
</ul>


<h2>Compass3 soft-iron off-diagonal Y component (COMPASS_ODI3_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>ODI_Y in the compass3 soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]</p>
<ul>
</ul>


<h2>Compass3 soft-iron off-diagonal Z component (COMPASS_ODI3_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>ODI_Z in the compass3 soft-iron calibration matrix: [[DIA_X, ODI_X, ODI_Y], [ODI_X, DIA_Y, ODI_Z], [ODI_Y, ODI_Z, DIA_Z]]</p>
<ul>
</ul>


<h2>Compass calibration fitness (COMPASS_CAL_FIT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This controls the fitness level required for a successful compass calibration. A lower value makes for a stricter fit (less likely to pass). This is the value used for the primary magnetometer. Other magnetometers get double the value.</p>
<ul>
<li>Range: 4 32</li>
<table><th>Value</th><th>Meaning</th>
<tr><td>4</td><td>Very Strict</td></tr>
<tr><td>8</td><td>Strict</td></tr>
<tr><td>16</td><td>Default</td></tr>
<tr><td>32</td><td>Relaxed</td></tr>
</table>
<li>Increment: 0.1</li>
</ul>


<h2>Compass maximum offset (COMPASS_OFFS_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the maximum allowed compass offset in calibration and arming checks</p>
<ul>
<li>Range: 500 3000</li>
<li>Increment: 1</li>
</ul>


<h2>Compass disable driver type mask (COMPASS_TYPEMASK)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is a bitmask of driver types to disable. If a driver type is set in this mask then that driver will not try to find a sensor at startup</p>
<ul>
<li>Bitmask: 0:HMC5883,1:LSM303D,2:AK8963,3:BMM150,4:LSM9DS1,5:LIS3MDL,6:AK09916,7:IST8310,8:ICM20948,9:MMC3416,11:UAVCAN,12:QMC5883</li>
</ul>


<h2>Range in which sample is accepted (COMPASS_FLTR_RNG)</h2>

<p>This sets the range around the average value that new samples must be within to be accepted. This can help reduce the impact of noise on sensors that are on long I2C cables. The value is a percentage from the average value. A value of zero disables this filter.</p>
<ul>
<li>Range: 0 100</li>
<li>Increment: 1</li>
<li>Units: percent</li>
</ul>


<h2>Automatically check orientation (COMPASS_AUTO_ROT)</h2>

<p>When enabled this will automatically check the orientation of compasses on successful completion of compass calibration. If set to 2 then external compasses will have their orientation automatically corrected.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>CheckOnly</td></tr>
<tr><td>2</td><td>CheckAndFix</td></tr>
</table>
</ul>


<h2>Compass1 scale factor (COMPASS_SCALE)</h2>

<p>Scaling factor for first compass to compensate for sensor scaling errors. If this is 0 then no scaling is done</p>
<ul>
<li>Range: 0 1.3</li>
</ul>


<h2>Compass2 scale factor (COMPASS_SCALE2)</h2>

<p>Scaling factor for 2nd compass to compensate for sensor scaling errors. If this is 0 then no scaling is done</p>
<ul>
<li>Range: 0 1.3</li>
</ul>


<h2>Compass3 scale factor (COMPASS_SCALE3)</h2>

<p>Scaling factor for 3rd compass to compensate for sensor scaling errors. If this is 0 then no scaling is done</p>
<ul>
<li>Range: 0 1.3</li>
</ul>


<h1>COMPASS_PMOT Parameters</h1>


<h2>per-motor compass correction enable (COMPASS_PMOT_EN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This enables per-motor compass corrections</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>per-motor exponential correction (COMPASS_PMOT_EXP)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the exponential correction for the power output of the motor for per-motor compass correction</p>
<ul>
<li>Range: 0 2</li>
<li>Increment: 0.01</li>
</ul>


<h2>Compass per-motor1 X (COMPASS_PMOT1_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Compensation for X axis of motor1</p>
<ul>
</ul>


<h2>Compass per-motor1 Y (COMPASS_PMOT1_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Compensation for Y axis of motor1</p>
<ul>
</ul>


<h2>Compass per-motor1 Z (COMPASS_PMOT1_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Compensation for Z axis of motor1</p>
<ul>
</ul>


<h2>Compass per-motor2 X (COMPASS_PMOT2_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Compensation for X axis of motor2</p>
<ul>
</ul>


<h2>Compass per-motor2 Y (COMPASS_PMOT2_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Compensation for Y axis of motor2</p>
<ul>
</ul>


<h2>Compass per-motor2 Z (COMPASS_PMOT2_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Compensation for Z axis of motor2</p>
<ul>
</ul>


<h2>Compass per-motor3 X (COMPASS_PMOT3_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Compensation for X axis of motor3</p>
<ul>
</ul>


<h2>Compass per-motor3 Y (COMPASS_PMOT3_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Compensation for Y axis of motor3</p>
<ul>
</ul>


<h2>Compass per-motor3 Z (COMPASS_PMOT3_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Compensation for Z axis of motor3</p>
<ul>
</ul>


<h2>Compass per-motor4 X (COMPASS_PMOT4_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Compensation for X axis of motor4</p>
<ul>
</ul>


<h2>Compass per-motor4 Y (COMPASS_PMOT4_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Compensation for Y axis of motor4</p>
<ul>
</ul>


<h2>Compass per-motor4 Z (COMPASS_PMOT4_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Compensation for Z axis of motor4</p>
<ul>
</ul>


<h1>EK2_ Parameters</h1>


<h2>Enable EKF2 (EK2_ENABLE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This enables EKF2. Enabling EKF2 only makes the maths run, it does not mean it will be used for flight control. To use it for flight control set AHRS_EKF_TYPE=2. A reboot or restart will need to be performed after changing the value of EK2_ENABLE for it to take effect.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td> 1</td><td>Enabled</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>GPS mode control (EK2_GPS_TYPE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This controls use of GPS measurements : 0 = use 3D velocity &amp; 2D position, 1 = use 2D velocity and 2D position, 2 = use 2D position, 3 = Inhibit GPS use - this can be useful when flying with an optical flow sensor in an environment where GPS quality is poor and subject to large multipath errors.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>GPS 3D Vel and 2D Pos</td></tr>
<tr><td> 1</td><td>GPS 2D vel and 2D pos</td></tr>
<tr><td> 2</td><td>GPS 2D pos</td></tr>
<tr><td> 3</td><td>No GPS</td></tr>
</table>
</ul>


<h2>GPS horizontal velocity measurement noise (m/s) (EK2_VELNE_M_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets a lower limit on the speed accuracy reported by the GPS receiver that is used to set horizontal velocity observation noise. If the model of receiver used does not provide a speed accurcy estimate, then the parameter value will be used. Increasing it reduces the weighting of the GPS horizontal velocity measurements.</p>
<ul>
<li>Range: 0.05 5.0</li>
<li>Increment: 0.05</li>
<li>Units: meters per second</li>
</ul>


<h2>GPS vertical velocity measurement noise (m/s) (EK2_VELD_M_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets a lower limit on the speed accuracy reported by the GPS receiver that is used to set vertical velocity observation noise. If the model of receiver used does not provide a speed accurcy estimate, then the parameter value will be used. Increasing it reduces the weighting of the GPS vertical velocity measurements.</p>
<ul>
<li>Range: 0.05 5.0</li>
<li>Increment: 0.05</li>
<li>Units: meters per second</li>
</ul>


<h2>GPS velocity innovation gate size (EK2_VEL_I_GATE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the percentage number of standard deviations applied to the GPS velocity measurement innovation consistency check. Decreasing it makes it more likely that good measurements willbe rejected. Increasing it makes it more likely that bad measurements will be accepted.</p>
<ul>
<li>Range: 100 1000</li>
<li>Increment: 25</li>
</ul>


<h2>GPS horizontal position measurement noise (m) (EK2_POSNE_M_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the GPS horizontal position observation noise. Increasing it reduces the weighting of GPS horizontal position measurements.</p>
<ul>
<li>Range: 0.1 10.0</li>
<li>Increment: 0.1</li>
<li>Units: meters</li>
</ul>


<h2>GPS position measurement gate size (EK2_POS_I_GATE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the percentage number of standard deviations applied to the GPS position measurement innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.</p>
<ul>
<li>Range: 100 1000</li>
<li>Increment: 25</li>
</ul>


<h2>GPS glitch radius gate size (m) (EK2_GLITCH_RAD)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This controls the maximum radial uncertainty in position between the value predicted by the filter and the value measured by the GPS before the filter position and velocity states are reset to the GPS. Making this value larger allows the filter to ignore larger GPS glitches but also means that non-GPS errors such as IMU and compass can create a larger error in position before the filter is forced back to the GPS position.</p>
<ul>
<li>Range: 10 100</li>
<li>Increment: 5</li>
<li>Units: meters</li>
</ul>


<h2>GPS measurement delay (msec) (EK2_GPS_DELAY)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the number of msec that the GPS measurements lag behind the inertial measurements.</p>
<ul>
<li>Range: 0 250</li>
<li>Increment: 10</li>
<li>Units: milliseconds</li>
<li>RebootRequired: True</li>
</ul>


<h2>Primary altitude sensor source (EK2_ALT_SOURCE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This parameter controls the primary height sensor used by the EKF. If the selected option cannot be used, it will default to Baro as the primary height source. Setting 0 will use the baro altitude at all times. Setting 1 uses the range finder and is only available in combination with optical flow navigation (EK2_GPS_TYPE = 3). Setting 2 uses GPS. Setting 3 uses the range beacon data. NOTE - the EK2_RNG_USE_HGT parameter can be used to switch to range-finder when close to the ground.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Use Baro</td></tr>
<tr><td> 1</td><td>Use Range Finder</td></tr>
<tr><td> 2</td><td>Use GPS</td></tr>
<tr><td> 3</td><td>Use Range Beacon</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Altitude measurement noise (m) (EK2_ALT_M_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the RMS value of noise in the altitude measurement. Increasing it reduces the weighting of the baro measurement and will make the filter respond more slowly to baro measurement errors, but will make it more sensitive to GPS and accelerometer errors.</p>
<ul>
<li>Range: 0.1 10.0</li>
<li>Increment: 0.1</li>
<li>Units: meters</li>
</ul>


<h2>Height measurement gate size (EK2_HGT_I_GATE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the percentage number of standard deviations applied to the height measurement innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.</p>
<ul>
<li>Range: 100 1000</li>
<li>Increment: 25</li>
</ul>


<h2>Height measurement delay (msec) (EK2_HGT_DELAY)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the number of msec that the Height measurements lag behind the inertial measurements.</p>
<ul>
<li>Range: 0 250</li>
<li>Increment: 10</li>
<li>Units: milliseconds</li>
<li>RebootRequired: True</li>
</ul>


<h2>Magnetometer measurement noise (Gauss) (EK2_MAG_M_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the RMS value of noise in magnetometer measurements. Increasing it reduces the weighting on these measurements.</p>
<ul>
<li>Range: 0.01 0.5</li>
<li>Increment: 0.01</li>
<li>Units: gauss</li>
</ul>


<h2>Magnetometer default fusion mode (EK2_MAG_CAL)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This determines when the filter will use the 3-axis magnetometer fusion model that estimates both earth and body fixed magnetic field states and when it will use a simpler magnetic heading fusion model that does not use magnetic field states. The 3-axis magnetometer fusion is only suitable for use when the external magnetic field environment is stable. EK2_MAG_CAL = 0 uses heading fusion on ground, 3-axis fusion in-flight, and is the default setting for Plane users. EK2_MAG_CAL = 1 uses 3-axis fusion only when manoeuvring. EK2_MAG_CAL = 2 uses heading fusion at all times, is recommended if the external magnetic field is varying and is the default for rovers. EK2_MAG_CAL = 3 uses heading fusion on the ground and 3-axis fusion after the first in-air field and yaw reset has completed, and is the default for copters. EK2_MAG_CAL = 4 uses 3-axis fusion at all times. NOTE : Use of simple heading magnetometer fusion makes vehicle compass calibration and alignment errors harder for the EKF to detect which reduces the sensitivity of the Copter EKF failsafe algorithm. NOTE: The fusion mode can be forced to 2 for specific EKF cores using the EK2_MAG_MASK parameter.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>When flying</td></tr>
<tr><td>1</td><td>When manoeuvring</td></tr>
<tr><td>2</td><td>Never</td></tr>
<tr><td>3</td><td>After first climb yaw reset</td></tr>
<tr><td>4</td><td>Always</td></tr>
</table>
</ul>


<h2>Magnetometer measurement gate size (EK2_MAG_I_GATE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the percentage number of standard deviations applied to the magnetometer measurement innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.</p>
<ul>
<li>Range: 100 1000</li>
<li>Increment: 25</li>
</ul>


<h2>Equivalent airspeed measurement noise (m/s) (EK2_EAS_M_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the RMS value of noise in equivalent airspeed measurements used by planes. Increasing it reduces the weighting of airspeed measurements and will make wind speed estimates less noisy and slower to converge. Increasing also increases navigation errors when dead-reckoning without GPS measurements.</p>
<ul>
<li>Range: 0.5 5.0</li>
<li>Increment: 0.1</li>
<li>Units: meters per second</li>
</ul>


<h2>Airspeed measurement gate size (EK2_EAS_I_GATE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the percentage number of standard deviations applied to the airspeed measurement innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.</p>
<ul>
<li>Range: 100 1000</li>
<li>Increment: 25</li>
</ul>


<h2>Range finder measurement noise (m) (EK2_RNG_M_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the RMS value of noise in the range finder measurement. Increasing it reduces the weighting on this measurement.</p>
<ul>
<li>Range: 0.1 10.0</li>
<li>Increment: 0.1</li>
<li>Units: meters</li>
</ul>


<h2>Range finder measurement gate size (EK2_RNG_I_GATE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the percentage number of standard deviations applied to the range finder innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.</p>
<ul>
<li>Range: 100 1000</li>
<li>Increment: 25</li>
</ul>


<h2>Maximum valid optical flow rate (EK2_MAX_FLOW)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the magnitude maximum optical flow rate in rad/sec that will be accepted by the filter</p>
<ul>
<li>Range: 1.0 4.0</li>
<li>Increment: 0.1</li>
<li>Units: radians per second</li>
</ul>


<h2>Optical flow measurement noise (rad/s) (EK2_FLOW_M_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the RMS value of noise and errors in optical flow measurements. Increasing it reduces the weighting on these measurements.</p>
<ul>
<li>Range: 0.05 1.0</li>
<li>Increment: 0.05</li>
<li>Units: radians per second</li>
</ul>


<h2>Optical Flow measurement gate size (EK2_FLOW_I_GATE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the percentage number of standard deviations applied to the optical flow innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.</p>
<ul>
<li>Range: 100 1000</li>
<li>Increment: 25</li>
</ul>


<h2>Optical Flow measurement delay (msec) (EK2_FLOW_DELAY)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the number of msec that the optical flow measurements lag behind the inertial measurements. It is the time from the end of the optical flow averaging period and does not include the time delay due to the 100msec of averaging within the flow sensor.</p>
<ul>
<li>Range: 0 127</li>
<li>Increment: 10</li>
<li>Units: milliseconds</li>
<li>RebootRequired: True</li>
</ul>


<h2>Rate gyro noise (rad/s) (EK2_GYRO_P_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This control disturbance noise controls the growth of estimated error due to gyro measurement errors excluding bias. Increasing it makes the flter trust the gyro measurements less and other measurements more.</p>
<ul>
<li>Range: 0.0001 0.1</li>
<li>Increment: 0.0001</li>
<li>Units: radians per second</li>
</ul>


<h2>Accelerometer noise (m/s^2) (EK2_ACC_P_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This control disturbance noise controls the growth of estimated error due to accelerometer measurement errors excluding bias. Increasing it makes the flter trust the accelerometer measurements less and other measurements more.</p>
<ul>
<li>Range: 0.01 1.0</li>
<li>Increment: 0.01</li>
<li>Units: meters per square second</li>
</ul>


<h2>Rate gyro bias stability (rad/s/s) (EK2_GBIAS_P_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This state  process noise controls growth of the gyro delta angle bias state error estimate. Increasing it makes rate gyro bias estimation faster and noisier.</p>
<ul>
<li>Range: 0.00001 0.001</li>
<li>Units: radians per square second</li>
</ul>


<h2>Rate gyro scale factor stability (1/s) (EK2_GSCL_P_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This noise controls the rate of gyro scale factor learning. Increasing it makes rate gyro scale factor estimation faster and noisier.</p>
<ul>
<li>Range: 0.000001 0.001</li>
<li>Units: hertz</li>
</ul>


<h2>Accelerometer bias stability (m/s^3) (EK2_ABIAS_P_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This noise controls the growth of the vertical accelerometer delta velocity bias state error estimate. Increasing it makes accelerometer bias estimation faster and noisier.</p>
<ul>
<li>Range: 0.00001 0.001</li>
<li>Units: meters per cubic second</li>
</ul>


<h2>Wind velocity process noise (m/s^2) (EK2_WIND_P_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This state process noise controls the growth of wind state error estimates. Increasing it makes wind estimation faster and noisier.</p>
<ul>
<li>Range: 0.01 1.0</li>
<li>Increment: 0.1</li>
<li>Units: meters per square second</li>
</ul>


<h2>Height rate to wind process noise scaler (EK2_WIND_PSCALE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This controls how much the process noise on the wind states is increased when gaining or losing altitude to take into account changes in wind speed and direction with altitude. Increasing this parameter increases how rapidly the wind states adapt when changing altitude, but does make wind velocity estimation noiser.</p>
<ul>
<li>Range: 0.0 1.0</li>
<li>Increment: 0.1</li>
</ul>


<h2>GPS preflight check (EK2_GPS_CHECK)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is a 1 byte bitmap controlling which GPS preflight checks are performed. Set to 0 to bypass all checks. Set to 255 perform all checks. Set to 3 to check just the number of satellites and HDoP. Set to 31 for the most rigorous checks that will still allow checks to pass when the copter is moving, eg launch from a boat.</p>
<ul>
<li>Bitmask: 0:NSats,1:HDoP,2:speed error,3:position error,4:yaw error,5:pos drift,6:vert speed,7:horiz speed</li>
</ul>


<h2>Bitmask of active IMUs (EK2_IMU_MASK)</h2><em>Note: This parameter is for advanced users</em><br>

<p>1 byte bitmap of IMUs to use in EKF2. A separate instance of EKF2 will be started for each IMU selected. Set to 1 to use the first IMU only (default), set to 2 to use the second IMU only, set to 3 to use the first and second IMU. Additional IMU's can be used up to a maximum of 6 if memory and processing resources permit. There may be insufficient memory and processing resources to run multiple instances. If this occurs EKF2 will fail to start.</p>
<ul>
<li>Bitmask: 0:FirstIMU,1:SecondIMU,2:ThirdIMU,3:FourthIMU,4:FifthIMU,5:SixthIMU</li>
<li>RebootRequired: True</li>
</ul>


<h2>GPS accuracy check scaler (%) (EK2_CHECK_SCALE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This scales the thresholds that are used to check GPS accuracy before it is used by the EKF. A value of 100 is the default. Values greater than 100 increase and values less than 100 reduce the maximum GPS error the EKF will accept. A value of 200 will double the allowable GPS error.</p>
<ul>
<li>Range: 50 200</li>
<li>Units: percent</li>
</ul>


<h2>Non-GPS operation position uncertainty (m) (EK2_NOAID_M_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the amount of position variation that the EKF allows for when operating without external measurements (eg GPS or optical flow). Increasing this parameter makes the EKF attitude estimate less sensitive to vehicle manoeuvres but more sensitive to IMU errors.</p>
<ul>
<li>Range: 0.5 50.0</li>
<li>Units: meters</li>
</ul>


<h2>EKF sensor logging IMU mask (EK2_LOG_MASK)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the IMU mask of sensors to do full logging for</p>
<ul>
<li>Bitmask: 0:FirstIMU,1:SecondIMU,2:ThirdIMU,3:FourthIMU,4:FifthIMU,5:SixthIMU</li>
<li>RebootRequired: True</li>
</ul>


<h2>Yaw measurement noise (rad) (EK2_YAW_M_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the RMS value of noise in yaw measurements from the magnetometer. Increasing it reduces the weighting on these measurements.</p>
<ul>
<li>Range: 0.05 1.0</li>
<li>Increment: 0.05</li>
<li>Units: radians</li>
</ul>


<h2>Yaw measurement gate size (EK2_YAW_I_GATE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the percentage number of standard deviations applied to the magnetometer yaw measurement innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.</p>
<ul>
<li>Range: 100 1000</li>
<li>Increment: 25</li>
</ul>


<h2>Output complementary filter time constant (centi-sec) (EK2_TAU_OUTPUT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Sets the time constant of the output complementary filter/predictor in centi-seconds.</p>
<ul>
<li>Range: 10 50</li>
<li>Increment: 5</li>
<li>Units: centiseconds</li>
</ul>


<h2>Earth magnetic field process noise (gauss/s) (EK2_MAGE_P_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This state process noise controls the growth of earth magnetic field state error estimates. Increasing it makes earth magnetic field estimation faster and noisier.</p>
<ul>
<li>Range: 0.00001 0.01</li>
<li>Units: gauss per second</li>
</ul>


<h2>Body magnetic field process noise (gauss/s) (EK2_MAGB_P_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This state process noise controls the growth of body magnetic field state error estimates. Increasing it makes magnetometer bias error estimation faster and noisier.</p>
<ul>
<li>Range: 0.00001 0.01</li>
<li>Units: gauss per second</li>
</ul>


<h2>Range finder switch height percentage (EK2_RNG_USE_HGT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>The range finder will be used as the primary height source when below a specified percentage of the sensor maximum as set by the RNGFND_MAX_CM parameter. Set to -1 to prevent range finder use.</p>
<ul>
<li>Range: -1 70</li>
<li>Increment: 1</li>
<li>Units: percent</li>
</ul>


<h2>Maximum terrain gradient (EK2_TERR_GRAD)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Specifies the maximum gradient of the terrain below the vehicle when it is using range finder as a height reference</p>
<ul>
<li>Range: 0 0.2</li>
<li>Increment: 0.01</li>
</ul>


<h2>Range beacon measurement noise (m) (EK2_BCN_M_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the RMS value of noise in the range beacon measurement. Increasing it reduces the weighting on this measurement.</p>
<ul>
<li>Range: 0.1 10.0</li>
<li>Increment: 0.1</li>
<li>Units: meters</li>
</ul>


<h2>Range beacon measurement gate size (EK2_BCN_I_GTE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the percentage number of standard deviations applied to the range beacon measurement innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.</p>
<ul>
<li>Range: 100 1000</li>
<li>Increment: 25</li>
</ul>


<h2>Range beacon measurement delay (msec) (EK2_BCN_DELAY)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the number of msec that the range beacon measurements lag behind the inertial measurements. It is the time from the end of the optical flow averaging period and does not include the time delay due to the 100msec of averaging within the flow sensor.</p>
<ul>
<li>Range: 0 127</li>
<li>Increment: 10</li>
<li>Units: milliseconds</li>
<li>RebootRequired: True</li>
</ul>


<h2>Range finder max ground speed (EK2_RNG_USE_SPD)</h2><em>Note: This parameter is for advanced users</em><br>

<p>The range finder will not be used as the primary height source when the horizontal ground speed is greater than this value.</p>
<ul>
<li>Range: 2.0 6.0</li>
<li>Increment: 0.5</li>
<li>Units: meters per second</li>
</ul>


<h2>Bitmask of active EKF cores that will always use heading fusion (EK2_MAG_MASK)</h2><em>Note: This parameter is for advanced users</em><br>

<p>1 byte bitmap of EKF cores that will disable magnetic field states and use simple magnetic heading fusion at all times. This parameter enables specified cores to be used as a backup for flight into an environment with high levels of external magnetic interference which may degrade the EKF attitude estimate when using 3-axis magnetometer fusion. NOTE : Use of a different magnetometer fusion algorithm on different cores makes unwanted EKF core switches due to magnetometer errors more likely.</p>
<ul>
<li>Bitmask: 0:FirstEKF,1:SecondEKF,2:ThirdEKF,3:FourthEKF,4:FifthEKF,5:SixthEKF</li>
<li>RebootRequired: True</li>
</ul>


<h2>Bitmask control of EKF reference height correction (EK2_OGN_HGT_MASK)</h2><em>Note: This parameter is for advanced users</em><br>

<p>When a height sensor other than GPS is used as the primary height source by the EKF, the position of the zero height datum is defined by that sensor and its frame of reference. If a GPS height measurement is also available, then the height of the WGS-84 height datum used by the EKF can be corrected so that the height returned by the getLLH() function is compensated for primary height sensor drift and change in datum over time. The first two bit positions control when the height datum will be corrected. Correction is performed using a Bayes filter and only operates when GPS quality permits. The third bit position controls where the corrections to the GPS reference datum are applied. Corrections can be applied to the local vertical position or to the reported EKF origin height (default).</p>
<ul>
<li>Bitmask: 0:Correct when using Baro height,1:Correct when using range finder height,2:Apply corrections to local position</li>
<li>RebootRequired: True</li>
</ul>


<h2>EarthField error limit (EK2_MAG_EF_LIM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This limits the difference between the learned earth magnetic field and the earth field from the world magnetic model tables. A value of zero means to disable the use of the WMM tables.</p>
<ul>
<li>Range: 0 500</li>
<li>Units: milligauss</li>
</ul>


<h1>EK3_ Parameters</h1>


<h2>Enable EKF3 (EK3_ENABLE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This enables EKF3. Enabling EKF3 only makes the maths run, it does not mean it will be used for flight control. To use it for flight control set AHRS_EKF_TYPE=3. A reboot or restart will need to be performed after changing the value of EK3_ENABLE for it to take effect.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td> 1</td><td>Enabled</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>GPS mode control (EK3_GPS_TYPE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This controls use of GPS measurements : 0 = use 3D velocity &amp; 2D position, 1 = use 2D velocity and 2D position, 2 = use 2D position, 3 = Inhibit GPS use - this can be useful when flying with an optical flow sensor in an environment where GPS quality is poor and subject to large multipath errors.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>GPS 3D Vel and 2D Pos</td></tr>
<tr><td> 1</td><td>GPS 2D vel and 2D pos</td></tr>
<tr><td> 2</td><td>GPS 2D pos</td></tr>
<tr><td> 3</td><td>No GPS</td></tr>
</table>
</ul>


<h2>GPS horizontal velocity measurement noise (m/s) (EK3_VELNE_M_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets a lower limit on the speed accuracy reported by the GPS receiver that is used to set horizontal velocity observation noise. If the model of receiver used does not provide a speed accurcy estimate, then the parameter value will be used. Increasing it reduces the weighting of the GPS horizontal velocity measurements.</p>
<ul>
<li>Range: 0.05 5.0</li>
<li>Increment: 0.05</li>
<li>Units: meters per second</li>
</ul>


<h2>GPS vertical velocity measurement noise (m/s) (EK3_VELD_M_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets a lower limit on the speed accuracy reported by the GPS receiver that is used to set vertical velocity observation noise. If the model of receiver used does not provide a speed accurcy estimate, then the parameter value will be used. Increasing it reduces the weighting of the GPS vertical velocity measurements.</p>
<ul>
<li>Range: 0.05 5.0</li>
<li>Increment: 0.05</li>
<li>Units: meters per second</li>
</ul>


<h2>GPS velocity innovation gate size (EK3_VEL_I_GATE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the percentage number of standard deviations applied to the GPS velocity measurement innovation consistency check. Decreasing it makes it more likely that good measurements willbe rejected. Increasing it makes it more likely that bad measurements will be accepted.</p>
<ul>
<li>Range: 100 1000</li>
<li>Increment: 25</li>
</ul>


<h2>GPS horizontal position measurement noise (m) (EK3_POSNE_M_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the GPS horizontal position observation noise. Increasing it reduces the weighting of GPS horizontal position measurements.</p>
<ul>
<li>Range: 0.1 10.0</li>
<li>Increment: 0.1</li>
<li>Units: meters</li>
</ul>


<h2>GPS position measurement gate size (EK3_POS_I_GATE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the percentage number of standard deviations applied to the GPS position measurement innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.</p>
<ul>
<li>Range: 100 1000</li>
<li>Increment: 25</li>
</ul>


<h2>GPS glitch radius gate size (m) (EK3_GLITCH_RAD)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This controls the maximum radial uncertainty in position between the value predicted by the filter and the value measured by the GPS before the filter position and velocity states are reset to the GPS. Making this value larger allows the filter to ignore larger GPS glitches but also means that non-GPS errors such as IMU and compass can create a larger error in position before the filter is forced back to the GPS position.</p>
<ul>
<li>Range: 10 100</li>
<li>Increment: 5</li>
<li>Units: meters</li>
</ul>


<h2>Primary altitude sensor source (EK3_ALT_SOURCE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This parameter controls the primary height sensor used by the EKF. If the selected option cannot be used, it will default to Baro as the primary height source. Setting 0 will use the baro altitude at all times. Setting 1 uses the range finder and is only available in combination with optical flow navigation (EK3_GPS_TYPE = 3). Setting 2 uses GPS. Setting 3 uses the range beacon data. NOTE - the EK3_RNG_USE_HGT parameter can be used to switch to range-finder when close to the ground.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Use Baro</td></tr>
<tr><td> 1</td><td>Use Range Finder</td></tr>
<tr><td> 2</td><td>Use GPS</td></tr>
<tr><td> 3</td><td>Use Range Beacon</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Altitude measurement noise (m) (EK3_ALT_M_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the RMS value of noise in the altitude measurement. Increasing it reduces the weighting of the baro measurement and will make the filter respond more slowly to baro measurement errors, but will make it more sensitive to GPS and accelerometer errors.</p>
<ul>
<li>Range: 0.1 10.0</li>
<li>Increment: 0.1</li>
<li>Units: meters</li>
</ul>


<h2>Height measurement gate size (EK3_HGT_I_GATE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the percentage number of standard deviations applied to the height measurement innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.</p>
<ul>
<li>Range: 100 1000</li>
<li>Increment: 25</li>
</ul>


<h2>Height measurement delay (msec) (EK3_HGT_DELAY)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the number of msec that the Height measurements lag behind the inertial measurements.</p>
<ul>
<li>Range: 0 250</li>
<li>Increment: 10</li>
<li>Units: milliseconds</li>
<li>RebootRequired: True</li>
</ul>


<h2>Magnetometer measurement noise (Gauss) (EK3_MAG_M_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the RMS value of noise in magnetometer measurements. Increasing it reduces the weighting on these measurements.</p>
<ul>
<li>Range: 0.01 0.5</li>
<li>Increment: 0.01</li>
<li>Units: gauss</li>
</ul>


<h2>Magnetometer default fusion mode (EK3_MAG_CAL)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This determines when the filter will use the 3-axis magnetometer fusion model that estimates both earth and body fixed magnetic field states and when it will use a simpler magnetic heading fusion model that does not use magnetic field states. The 3-axis magnetometer fusion is only suitable for use when the external magnetic field environment is stable. EK3_MAG_CAL = 0 uses heading fusion on ground, 3-axis fusion in-flight, and is the default setting for Plane users. EK3_MAG_CAL = 1 uses 3-axis fusion only when manoeuvring. EK3_MAG_CAL = 2 uses heading fusion at all times, is recommended if the external magnetic field is varying and is the default for rovers. EK3_MAG_CAL = 3 uses heading fusion on the ground and 3-axis fusion after the first in-air field and yaw reset has completed, and is the default for copters. EK3_MAG_CAL = 4 uses 3-axis fusion at all times. NOTE : Use of simple heading magnetometer fusion makes vehicle compass calibration and alignment errors harder for the EKF to detect which reduces the sensitivity of the Copter EKF failsafe algorithm. NOTE: The fusion mode can be forced to 2 for specific EKF cores using the EK3_MAG_MASK parameter.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>When flying</td></tr>
<tr><td>1</td><td>When manoeuvring</td></tr>
<tr><td>2</td><td>Never</td></tr>
<tr><td>3</td><td>After first climb yaw reset</td></tr>
<tr><td>4</td><td>Always</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Magnetometer measurement gate size (EK3_MAG_I_GATE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the percentage number of standard deviations applied to the magnetometer measurement innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.</p>
<ul>
<li>Range: 100 1000</li>
<li>Increment: 25</li>
</ul>


<h2>Equivalent airspeed measurement noise (m/s) (EK3_EAS_M_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the RMS value of noise in equivalent airspeed measurements used by planes. Increasing it reduces the weighting of airspeed measurements and will make wind speed estimates less noisy and slower to converge. Increasing also increases navigation errors when dead-reckoning without GPS measurements.</p>
<ul>
<li>Range: 0.5 5.0</li>
<li>Increment: 0.1</li>
<li>Units: meters per second</li>
</ul>


<h2>Airspeed measurement gate size (EK3_EAS_I_GATE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the percentage number of standard deviations applied to the airspeed measurement innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.</p>
<ul>
<li>Range: 100 1000</li>
<li>Increment: 25</li>
</ul>


<h2>Range finder measurement noise (m) (EK3_RNG_M_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the RMS value of noise in the range finder measurement. Increasing it reduces the weighting on this measurement.</p>
<ul>
<li>Range: 0.1 10.0</li>
<li>Increment: 0.1</li>
<li>Units: meters</li>
</ul>


<h2>Range finder measurement gate size (EK3_RNG_I_GATE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the percentage number of standard deviations applied to the range finder innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.</p>
<ul>
<li>Range: 100 1000</li>
<li>Increment: 25</li>
</ul>


<h2>Maximum valid optical flow rate (EK3_MAX_FLOW)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the magnitude maximum optical flow rate in rad/sec that will be accepted by the filter</p>
<ul>
<li>Range: 1.0 4.0</li>
<li>Increment: 0.1</li>
<li>Units: radians per second</li>
</ul>


<h2>Optical flow measurement noise (rad/s) (EK3_FLOW_M_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the RMS value of noise and errors in optical flow measurements. Increasing it reduces the weighting on these measurements.</p>
<ul>
<li>Range: 0.05 1.0</li>
<li>Increment: 0.05</li>
<li>Units: radians per second</li>
</ul>


<h2>Optical Flow measurement gate size (EK3_FLOW_I_GATE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the percentage number of standard deviations applied to the optical flow innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.</p>
<ul>
<li>Range: 100 1000</li>
<li>Increment: 25</li>
</ul>


<h2>Optical Flow measurement delay (msec) (EK3_FLOW_DELAY)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the number of msec that the optical flow measurements lag behind the inertial measurements. It is the time from the end of the optical flow averaging period and does not include the time delay due to the 100msec of averaging within the flow sensor.</p>
<ul>
<li>Range: 0 250</li>
<li>Increment: 10</li>
<li>Units: milliseconds</li>
<li>RebootRequired: True</li>
</ul>


<h2>Rate gyro noise (rad/s) (EK3_GYRO_P_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This control disturbance noise controls the growth of estimated error due to gyro measurement errors excluding bias. Increasing it makes the flter trust the gyro measurements less and other measurements more.</p>
<ul>
<li>Range: 0.0001 0.1</li>
<li>Increment: 0.0001</li>
<li>Units: radians per second</li>
</ul>


<h2>Accelerometer noise (m/s^2) (EK3_ACC_P_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This control disturbance noise controls the growth of estimated error due to accelerometer measurement errors excluding bias. Increasing it makes the flter trust the accelerometer measurements less and other measurements more.</p>
<ul>
<li>Range: 0.01 1.0</li>
<li>Increment: 0.01</li>
<li>Units: meters per square second</li>
</ul>


<h2>Rate gyro bias stability (rad/s/s) (EK3_GBIAS_P_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This state  process noise controls growth of the gyro delta angle bias state error estimate. Increasing it makes rate gyro bias estimation faster and noisier.</p>
<ul>
<li>Range: 0.00001 0.001</li>
<li>Units: radians per square second</li>
</ul>


<h2>Accelerometer bias stability (m/s^3) (EK3_ABIAS_P_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This noise controls the growth of the vertical accelerometer delta velocity bias state error estimate. Increasing it makes accelerometer bias estimation faster and noisier.</p>
<ul>
<li>Range: 0.00001 0.001</li>
<li>Units: meters per cubic second</li>
</ul>


<h2>Wind velocity process noise (m/s^2) (EK3_WIND_P_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This state process noise controls the growth of wind state error estimates. Increasing it makes wind estimation faster and noisier.</p>
<ul>
<li>Range: 0.01 1.0</li>
<li>Increment: 0.1</li>
<li>Units: meters per square second</li>
</ul>


<h2>Height rate to wind process noise scaler (EK3_WIND_PSCALE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This controls how much the process noise on the wind states is increased when gaining or losing altitude to take into account changes in wind speed and direction with altitude. Increasing this parameter increases how rapidly the wind states adapt when changing altitude, but does make wind velocity estimation noiser.</p>
<ul>
<li>Range: 0.0 1.0</li>
<li>Increment: 0.1</li>
</ul>


<h2>GPS preflight check (EK3_GPS_CHECK)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is a 1 byte bitmap controlling which GPS preflight checks are performed. Set to 0 to bypass all checks. Set to 255 perform all checks. Set to 3 to check just the number of satellites and HDoP. Set to 31 for the most rigorous checks that will still allow checks to pass when the copter is moving, eg launch from a boat.</p>
<ul>
<li>Bitmask: 0:NSats,1:HDoP,2:speed error,3:position error,4:yaw error,5:pos drift,6:vert speed,7:horiz speed</li>
</ul>


<h2>Bitmask of active IMUs (EK3_IMU_MASK)</h2><em>Note: This parameter is for advanced users</em><br>

<p>1 byte bitmap of IMUs to use in EKF3. A separate instance of EKF3 will be started for each IMU selected. Set to 1 to use the first IMU only (default), set to 2 to use the second IMU only, set to 3 to use the first and second IMU. Additional IMU's can be used up to a maximum of 6 if memory and processing resources permit. There may be insufficient memory and processing resources to run multiple instances. If this occurs EKF3 will fail to start.</p>
<ul>
<li>Bitmask: 0:FirstIMU,1:SecondIMU,2:ThirdIMU,3:FourthIMU,4:FifthIMU,5:SixthIMU</li>
<li>RebootRequired: True</li>
</ul>


<h2>GPS accuracy check scaler (%) (EK3_CHECK_SCALE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This scales the thresholds that are used to check GPS accuracy before it is used by the EKF. A value of 100 is the default. Values greater than 100 increase and values less than 100 reduce the maximum GPS error the EKF will accept. A value of 200 will double the allowable GPS error.</p>
<ul>
<li>Range: 50 200</li>
<li>Units: percent</li>
</ul>


<h2>Non-GPS operation position uncertainty (m) (EK3_NOAID_M_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the amount of position variation that the EKF allows for when operating without external measurements (eg GPS or optical flow). Increasing this parameter makes the EKF attitude estimate less sensitive to vehicle manoeuvres but more sensitive to IMU errors.</p>
<ul>
<li>Range: 0.5 50.0</li>
<li>Units: meters</li>
</ul>


<h2>EKF sensor logging IMU mask (EK3_LOG_MASK)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the IMU mask of sensors to do full logging for</p>
<ul>
<li>Bitmask: 0:FirstIMU,1:SecondIMU,2:ThirdIMU,3:FourthIMU,4:FifthIMU,5:SixthIMU</li>
<li>RebootRequired: True</li>
</ul>


<h2>Yaw measurement noise (rad) (EK3_YAW_M_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the RMS value of noise in yaw measurements from the magnetometer. Increasing it reduces the weighting on these measurements.</p>
<ul>
<li>Range: 0.05 1.0</li>
<li>Increment: 0.05</li>
<li>Units: radians</li>
</ul>


<h2>Yaw measurement gate size (EK3_YAW_I_GATE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the percentage number of standard deviations applied to the magnetometer yaw measurement innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.</p>
<ul>
<li>Range: 100 1000</li>
<li>Increment: 25</li>
</ul>


<h2>Output complementary filter time constant (centi-sec) (EK3_TAU_OUTPUT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Sets the time constant of the output complementary filter/predictor in centi-seconds.</p>
<ul>
<li>Range: 10 50</li>
<li>Increment: 5</li>
<li>Units: centiseconds</li>
</ul>


<h2>Earth magnetic field process noise (gauss/s) (EK3_MAGE_P_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This state process noise controls the growth of earth magnetic field state error estimates. Increasing it makes earth magnetic field estimation faster and noisier.</p>
<ul>
<li>Range: 0.00001 0.01</li>
<li>Units: gauss per second</li>
</ul>


<h2>Body magnetic field process noise (gauss/s) (EK3_MAGB_P_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This state process noise controls the growth of body magnetic field state error estimates. Increasing it makes magnetometer bias error estimation faster and noisier.</p>
<ul>
<li>Range: 0.00001 0.01</li>
<li>Units: gauss per second</li>
</ul>


<h2>Range finder switch height percentage (EK3_RNG_USE_HGT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>The range finder will be used as the primary height source when below a specified percentage of the sensor maximum as set by the RNGFND_MAX_CM parameter. Set to -1 to prevent range finder use.</p>
<ul>
<li>Range: -1 70</li>
<li>Increment: 1</li>
<li>Units: percent</li>
</ul>


<h2>Maximum terrain gradient (EK3_TERR_GRAD)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Specifies the maximum gradient of the terrain below the vehicle when it is using range finder as a height reference</p>
<ul>
<li>Range: 0 0.2</li>
<li>Increment: 0.01</li>
</ul>


<h2>Range beacon measurement noise (m) (EK3_BCN_M_NSE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the RMS value of noise in the range beacon measurement. Increasing it reduces the weighting on this measurement.</p>
<ul>
<li>Range: 0.1 10.0</li>
<li>Increment: 0.1</li>
<li>Units: meters</li>
</ul>


<h2>Range beacon measurement gate size (EK3_BCN_I_GTE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the percentage number of standard deviations applied to the range beacon measurement innovation consistency check. Decreasing it makes it more likely that good measurements will be rejected. Increasing it makes it more likely that bad measurements will be accepted.</p>
<ul>
<li>Range: 100 1000</li>
<li>Increment: 25</li>
</ul>


<h2>Range beacon measurement delay (msec) (EK3_BCN_DELAY)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the number of msec that the range beacon measurements lag behind the inertial measurements.</p>
<ul>
<li>Range: 0 250</li>
<li>Increment: 10</li>
<li>Units: milliseconds</li>
<li>RebootRequired: True</li>
</ul>


<h2>Range finder max ground speed (EK3_RNG_USE_SPD)</h2><em>Note: This parameter is for advanced users</em><br>

<p>The range finder will not be used as the primary height source when the horizontal ground speed is greater than this value.</p>
<ul>
<li>Range: 2.0 6.0</li>
<li>Increment: 0.5</li>
<li>Units: meters per second</li>
</ul>


<h2>Accelerometer bias limit (EK3_ACC_BIAS_LIM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>The accelerometer bias state will be limited to +- this value</p>
<ul>
<li>Range: 0.5 2.5</li>
<li>Increment: 0.1</li>
<li>Units: meters per square second</li>
</ul>


<h2>Bitmask of active EKF cores that will always use heading fusion (EK3_MAG_MASK)</h2><em>Note: This parameter is for advanced users</em><br>

<p>1 byte bitmap of EKF cores that will disable magnetic field states and use simple magnetic heading fusion at all times. This parameter enables specified cores to be used as a backup for flight into an environment with high levels of external magnetic interference which may degrade the EKF attitude estimate when using 3-axis magnetometer fusion. NOTE : Use of a different magnetometer fusion algorithm on different cores makes unwanted EKF core switches due to magnetometer errors more likely.</p>
<ul>
<li>Bitmask: 0:FirstEKF,1:SecondEKF,2:ThirdEKF,3:FourthEKF,4:FifthEKF,5:SixthEKF</li>
<li>RebootRequired: True</li>
</ul>


<h2>Bitmask control of EKF reference height correction (EK3_OGN_HGT_MASK)</h2><em>Note: This parameter is for advanced users</em><br>

<p>When a height sensor other than GPS is used as the primary height source by the EKF, the position of the zero height datum is defined by that sensor and its frame of reference. If a GPS height measurement is also available, then the height of the WGS-84 height datum used by the EKF can be corrected so that the height returned by the getLLH() function is compensated for primary height sensor drift and change in datum over time. The first two bit positions control when the height datum will be corrected. Correction is performed using a Bayes filter and only operates when GPS quality permits. The third bit position controls where the corrections to the GPS reference datum are applied. Corrections can be applied to the local vertical position or to the reported EKF origin height (default).</p>
<ul>
<li>Bitmask: 0:Correct when using Baro height,1:Correct when using range finder height,2:Apply corrections to local position</li>
<li>RebootRequired: True</li>
</ul>


<h2>Visual odometry minimum velocity error (EK3_VIS_VERR_MIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the 1-STD odometry velocity observation error that will be assumed when maximum quality is reported by the sensor. When quality is between max and min, the error will be calculated using linear interpolation between VIS_VERR_MIN and VIS_VERR_MAX.</p>
<ul>
<li>Range: 0.05 0.5</li>
<li>Increment: 0.05</li>
<li>Units: meters per second</li>
</ul>


<h2>Visual odometry maximum velocity error (EK3_VIS_VERR_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the 1-STD odometry velocity observation error that will be assumed when minimum quality is reported by the sensor. When quality is between max and min, the error will be calculated using linear interpolation between VIS_VERR_MIN and VIS_VERR_MAX.</p>
<ul>
<li>Range: 0.5 5.0</li>
<li>Increment: 0.1</li>
<li>Units: meters per second</li>
</ul>


<h2>Wheel odometry velocity error (EK3_WENC_VERR)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the 1-STD odometry velocity observation error that will be assumed when wheel encoder data is being fused.</p>
<ul>
<li>Range: 0.01 1.0</li>
<li>Increment: 0.1</li>
<li>Units: meters per second</li>
</ul>


<h1>FENCE_ Parameters</h1>


<h2>Fence enable/disable (FENCE_ENABLE)</h2>

<p>Allows you to enable (1) or disable (0) the fence functionality</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Fence Type (FENCE_TYPE)</h2>

<p>Enabled fence types held as bitmask</p>
<ul>
<li>Bitmask: 0:Altitude,1:Circle,2:Polygon</li>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>Altitude</td></tr>
<tr><td>2</td><td>Circle</td></tr>
<tr><td>3</td><td>Altitude and Circle</td></tr>
<tr><td>4</td><td>Polygon</td></tr>
<tr><td>5</td><td>Altitude and Polygon</td></tr>
<tr><td>6</td><td>Circle and Polygon</td></tr>
<tr><td>7</td><td>All</td></tr>
</table>
</ul>


<h2>Fence Action (FENCE_ACTION)</h2>

<p>What action should be taken when fence is breached</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Report Only</td></tr>
<tr><td>1</td><td>RTL or Land</td></tr>
<tr><td> 2</td><td>Always land</td></tr>
</table>
</ul>


<h2>Fence Maximum Altitude (FENCE_ALT_MAX)</h2>

<p>Maximum altitude allowed before geofence triggers</p>
<ul>
<li>Range: 10 1000</li>
<li>Increment: 1</li>
<li>Units: meters</li>
</ul>


<h2>Circular Fence Radius (FENCE_RADIUS)</h2>

<p>Circle fence radius which when breached will cause an RTL</p>
<ul>
<li>Range: 30 10000</li>
<li>Units: meters</li>
</ul>


<h2>Fence Margin (FENCE_MARGIN)</h2>

<p>Distance that autopilot's should maintain from the fence to avoid a breach</p>
<ul>
<li>Range: 1 10</li>
<li>Units: meters</li>
</ul>


<h2>Fence polygon point total (FENCE_TOTAL)</h2>

<p>Number of polygon points saved in eeprom (do not update manually)</p>
<ul>
<li>Range: 1 20</li>
</ul>


<h2>Fence Minimum Altitude (FENCE_ALT_MIN)</h2>

<p>Minimum altitude allowed before geofence triggers</p>
<ul>
<li>Range: -100 100</li>
<li>Increment: 1</li>
<li>Units: meters</li>
</ul>


<h1>FHLD Parameters</h1>


<h2>FlowHold P gain (FHLD_XY_P)</h2><em>Note: This parameter is for advanced users</em><br>

<p>FlowHold (horizontal) P gain.</p>
<ul>
<li>Range: 0.1 6.0</li>
<li>Increment: 0.1</li>
</ul>


<h2>FlowHold I gain (FHLD_XY_I)</h2><em>Note: This parameter is for advanced users</em><br>

<p>FlowHold (horizontal) I gain</p>
<ul>
<li>Range: 0.02 1.00</li>
<li>Increment: 0.01</li>
</ul>


<h2>FlowHold Integrator Max (FHLD_XY_IMAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>FlowHold (horizontal) integrator maximum</p>
<ul>
<li>Range: 0 4500</li>
<li>Increment: 10</li>
<li>Units: centidegrees</li>
</ul>


<h2>FlowHold Flow Rate Max (FHLD_FLOW_MAX)</h2>

<p>Controls maximum apparent flow rate in flowhold</p>
<ul>
<li>Range: 0.1 2.5</li>
</ul>


<h2>FlowHold Filter Frequency (FHLD_FILT_HZ)</h2>

<p>Filter frequency for flow data</p>
<ul>
<li>Range: 1 100</li>
<li>Units: hertz</li>
</ul>


<h2>FlowHold Flow quality minimum (FHLD_QUAL_MIN)</h2>

<p>Minimum flow quality to use flow position hold</p>
<ul>
<li>Range: 0 255</li>
</ul>


<h2>FlowHold Braking rate (FHLD_BRAKE_RATE)</h2>

<p>Controls deceleration rate on stick release</p>
<ul>
<li>Range: 1 30</li>
<li>Units: degrees per second</li>
</ul>


<h1>FLOW Parameters</h1>


<h2>Optical flow enable/disable (FLOW_ENABLE)</h2>

<p>Setting this to Enabled(1) will enable optical flow. Setting this to Disabled(0) will disable optical flow</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td> 1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X axis optical flow scale factor correction (FLOW_FXSCALER)</h2>

<p>This sets the parts per thousand scale factor correction applied to the flow sensor X axis optical rate. It can be used to correct for variations in effective focal length. Each positive increment of 1 increases the scale factor applied to the X axis optical flow reading by 0.1%. Negative values reduce the scale factor.</p>
<ul>
<li>Range: -200 +200</li>
<li>Increment: 1</li>
</ul>


<h2>Y axis optical flow scale factor correction (FLOW_FYSCALER)</h2>

<p>This sets the parts per thousand scale factor correction applied to the flow sensor Y axis optical rate. It can be used to correct for variations in effective focal length. Each positive increment of 1 increases the scale factor applied to the Y axis optical flow reading by 0.1%. Negative values reduce the scale factor.</p>
<ul>
<li>Range: -200 +200</li>
<li>Increment: 1</li>
</ul>


<h2>Flow sensor yaw alignment (FLOW_ORIENT_YAW)</h2>

<p>Specifies the number of centi-degrees that the flow sensor is yawed relative to the vehicle. A sensor with its X-axis pointing to the right of the vehicle X axis has a positive yaw angle.</p>
<ul>
<li>Range: -18000 +18000</li>
<li>Increment: 1</li>
</ul>


<h2> X position offset (FLOW_POS_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>X position of the optical flow sensor focal point in body frame. Positive X is forward of the origin.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Y position offset (FLOW_POS_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Y position of the optical flow sensor focal point in body frame. Positive Y is to the right of the origin.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Z position offset (FLOW_POS_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Z position of the optical flow sensor focal point in body frame. Positive Z is down from the origin.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Address on the bus (FLOW_ADDR)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is used to select between multiple possible I2C addresses for some sensor types. For PX4Flow you can choose 0 to 7 for the 8 possible addresses on the I2C bus.</p>
<ul>
<li>Range: 0 127</li>
</ul>


<h1>FOLL Parameters</h1>


<h2>Follow enable/disable (FOLL_ENABLE)</h2>

<p>Enabled/disable following a target</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Follow target's mavlink system id (FOLL_SYSID)</h2>

<p>Follow target's mavlink system id</p>
<ul>
<li>Range: 0 255</li>
</ul>


<h2>Follow distance maximum (FOLL_DIST_MAX)</h2>

<p>Follow distance maximum.  targets further than this will be ignored</p>
<ul>
<li>Range: 1 1000</li>
<li>Units: meters</li>
</ul>


<h2>Follow offset type (FOLL_OFS_TYPE)</h2>

<p>Follow offset type</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>North-East-Down</td></tr>
<tr><td> 1</td><td>Relative to lead vehicle heading</td></tr>
</table>
</ul>


<h2>Follow offsets in meters north/forward (FOLL_OFS_X)</h2>

<p>Follow offsets in meters north/forward.  If positive, this vehicle fly ahead or north of lead vehicle.  Depends on FOLL_OFS_TYPE</p>
<ul>
<li>Range: -100 100</li>
<li>Increment: 1</li>
<li>Units: meters</li>
</ul>


<h2>Follow offsets in meters east/right (FOLL_OFS_Y)</h2>

<p>Follow offsets in meters east/right.  If positive, this vehicle fly to the right or east of lead vehicle.  Depends on FOLL_OFS_TYPE</p>
<ul>
<li>Range: -100 100</li>
<li>Increment: 1</li>
<li>Units: meters</li>
</ul>


<h2>Follow offsets in meters down (FOLL_OFS_Z)</h2>

<p>Follow offsets in meters down.  If positive, this vehicle fly below the lead vehicle</p>
<ul>
<li>Range: -100 100</li>
<li>Increment: 1</li>
<li>Units: meters</li>
</ul>


<h2>Follow yaw behaviour (FOLL_YAW_BEHAVE)</h2>

<p>Follow yaw behaviour</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>Face Lead Vehicle</td></tr>
<tr><td>2</td><td>Same as Lead vehicle</td></tr>
<tr><td>3</td><td>Direction of Flight</td></tr>
</table>
</ul>


<h2>Follow position error P gain (FOLL_POS_P)</h2>

<p>Follow position error P gain.  Converts the difference between desired vertical speed and actual speed into a desired acceleration that is passed to the throttle acceleration controller</p>
<ul>
<li>Range: 0.01 1.00</li>
<li>Increment: 0.01</li>
</ul>


<h2>Follow altitude type (FOLL_ALT_TYPE)</h2>

<p>Follow altitude type</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>absolute</td></tr>
<tr><td> 1</td><td> relative</td></tr>
</table>
</ul>


<h1>GND_ Parameters</h1>


<h2>Absolute Pressure (GND_ABS_PRESS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>calibrated ground pressure in Pascals</p>
<ul>
<li>ReadOnly: True</li>
<li>Volatile: True</li>
<li>Increment: 1</li>
<li>Units: pascal</li>
</ul>


<h2>ground temperature (GND_TEMP)</h2><em>Note: This parameter is for advanced users</em><br>

<p>User provided ambient ground temperature in degrees Celsius. This is used to improve the calculation of the altitude the vehicle is at. This parameter is not persistent and will be reset to 0 every time the vehicle is rebooted. A value of 0 means use the internal measurement ambient temperature.</p>
<ul>
<li>Volatile: True</li>
<li>Increment: 1</li>
<li>Units: degrees Celsius</li>
</ul>


<h2>altitude offset (GND_ALT_OFFSET)</h2><em>Note: This parameter is for advanced users</em><br>

<p>altitude offset in meters added to barometric altitude. This is used to allow for automatic adjustment of the base barometric altitude by a ground station equipped with a barometer. The value is added to the barometric altitude read by the aircraft. It is automatically reset to 0 when the barometer is calibrated on each reboot or when a preflight calibration is performed.</p>
<ul>
<li>Increment: 0.1</li>
<li>Units: meters</li>
</ul>


<h2>Primary barometer (GND_PRIMARY)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This selects which barometer will be the primary if multiple barometers are found</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>FirstBaro</td></tr>
<tr><td>1</td><td>2ndBaro</td></tr>
<tr><td>2</td><td>3rdBaro</td></tr>
</table>
</ul>


<h2>External baro bus (GND_EXT_BUS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This selects the bus number for looking for an I2C barometer</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>Disabled</td></tr>
<tr><td>0</td><td>Bus0</td></tr>
<tr><td>1</td><td>Bus1</td></tr>
</table>
</ul>


<h2>Specific Gravity (For water depth measurement) (GND_SPEC_GRAV)</h2>

<p>This sets the specific gravity of the fluid when flying an underwater ROV.</p>
<ul>
<li>Values: 1.0:Freshwater,1.024:Saltwater</li>
</ul>


<h2>Absolute Pressure (GND_ABS_PRESS2)</h2><em>Note: This parameter is for advanced users</em><br>

<p>calibrated ground pressure in Pascals</p>
<ul>
<li>ReadOnly: True</li>
<li>Volatile: True</li>
<li>Increment: 1</li>
<li>Units: pascal</li>
</ul>


<h2>Absolute Pressure (GND_ABS_PRESS3)</h2><em>Note: This parameter is for advanced users</em><br>

<p>calibrated ground pressure in Pascals</p>
<ul>
<li>ReadOnly: True</li>
<li>Volatile: True</li>
<li>Increment: 1</li>
<li>Units: pascal</li>
</ul>


<h2>Range in which sample is accepted (GND_FLTR_RNG)</h2>

<p>This sets the range around the average value that new samples must be within to be accepted. This can help reduce the impact of noise on sensors that are on long I2C cables. The value is a percentage from the average value. A value of zero disables this filter.</p>
<ul>
<li>Range: 0 100</li>
<li>Increment: 1</li>
<li>Units: percent</li>
</ul>


<h1>GPS_ Parameters</h1>


<h2>GPS type (GPS_TYPE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>GPS type</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>AUTO</td></tr>
<tr><td>2</td><td>uBlox</td></tr>
<tr><td>3</td><td>MTK</td></tr>
<tr><td>4</td><td>MTK19</td></tr>
<tr><td>5</td><td>NMEA</td></tr>
<tr><td>6</td><td>SiRF</td></tr>
<tr><td>7</td><td>HIL</td></tr>
<tr><td>8</td><td>SwiftNav</td></tr>
<tr><td>9</td><td>UAVCAN</td></tr>
<tr><td>10</td><td>SBF</td></tr>
<tr><td>11</td><td>GSOF</td></tr>
<tr><td>13</td><td>ERB</td></tr>
<tr><td>14</td><td>MAV</td></tr>
<tr><td>15</td><td>NOVA</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>2nd GPS type (GPS_TYPE2)</h2><em>Note: This parameter is for advanced users</em><br>

<p>GPS type of 2nd GPS</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>AUTO</td></tr>
<tr><td>2</td><td>uBlox</td></tr>
<tr><td>3</td><td>MTK</td></tr>
<tr><td>4</td><td>MTK19</td></tr>
<tr><td>5</td><td>NMEA</td></tr>
<tr><td>6</td><td>SiRF</td></tr>
<tr><td>7</td><td>HIL</td></tr>
<tr><td>8</td><td>SwiftNav</td></tr>
<tr><td>9</td><td>UAVCAN</td></tr>
<tr><td>10</td><td>SBF</td></tr>
<tr><td>11</td><td>GSOF</td></tr>
<tr><td>13</td><td>ERB</td></tr>
<tr><td>14</td><td>MAV</td></tr>
<tr><td>15</td><td>NOVA</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Navigation filter setting (GPS_NAVFILTER)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Navigation filter engine setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Portable</td></tr>
<tr><td>2</td><td>Stationary</td></tr>
<tr><td>3</td><td>Pedestrian</td></tr>
<tr><td>4</td><td>Automotive</td></tr>
<tr><td>5</td><td>Sea</td></tr>
<tr><td>6</td><td>Airborne1G</td></tr>
<tr><td>7</td><td>Airborne2G</td></tr>
<tr><td>8</td><td>Airborne4G</td></tr>
</table>
</ul>


<h2>Automatic Switchover Setting (GPS_AUTO_SWITCH)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Automatic switchover to GPS reporting best lock</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>UseBest</td></tr>
<tr><td>2</td><td>Blend</td></tr>
</table>
</ul>


<h2>Minimum Lock Type Accepted for DGPS (GPS_MIN_DGPS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Sets the minimum type of differential GPS corrections required before allowing to switch into DGPS mode.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Any</td></tr>
<tr><td>50</td><td>FloatRTK</td></tr>
<tr><td>100</td><td>IntegerRTK</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>SBAS Mode (GPS_SBAS_MODE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the SBAS (satellite based augmentation system) mode if available on this GPS. If set to 2 then the SBAS mode is not changed in the GPS. Otherwise the GPS will be reconfigured to enable/disable SBAS. Disabling SBAS may be worthwhile in some parts of the world where an SBAS signal is available but the baseline is too long to be useful.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
<tr><td>2</td><td>NoChange</td></tr>
</table>
</ul>


<h2>Minimum elevation (GPS_MIN_ELEV)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the minimum elevation of satellites above the horizon for them to be used for navigation. Setting this to -100 leaves the minimum elevation set to the GPS modules default.</p>
<ul>
<li>Range: -100 90</li>
<li>Units: degrees</li>
</ul>


<h2>Destination for GPS_INJECT_DATA MAVLink packets (GPS_INJECT_TO)</h2><em>Note: This parameter is for advanced users</em><br>

<p>The GGS can send raw serial packets to inject data to multiple GPSes.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>send to first GPS</td></tr>
<tr><td>1</td><td>send to 2nd GPS</td></tr>
<tr><td>127</td><td>send to all</td></tr>
</table>
</ul>


<h2>Swift Binary Protocol Logging Mask (GPS_SBP_LOGMASK)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Masked with the SBP msg_type field to determine whether SBR1/SBR2 data is logged</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None (0x0000)</td></tr>
<tr><td>-1</td><td>All (0xFFFF)</td></tr>
<tr><td>-256</td><td>External only (0xFF00)</td></tr>
</table>
</ul>


<h2>Raw data logging (GPS_RAW_DATA)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Handles logging raw data; on uBlox chips that support raw data this will log RXM messages into dataflash log; on Septentrio this will log on the equipment's SD card and when set to 2, the autopilot will try to stop logging after disarming and restart after arming</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Ignore</td></tr>
<tr><td>1</td><td>Always log</td></tr>
<tr><td>2</td><td>Stop logging when disarmed (SBF only)</td></tr>
<tr><td>5</td><td>Only log every five samples (uBlox only)</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>GNSS system configuration (GPS_GNSS_MODE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Bitmask for what GNSS system to use on the first GPS (all unchecked or zero to leave GPS as configured)</p>
<ul>
<li>Bitmask: 0:GPS,1:SBAS,2:Galileo,3:Beidou,4:IMES,5:QZSS,6:GLOSNASS</li>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Leave as currently configured</td></tr>
<tr><td> 1</td><td>GPS-NoSBAS</td></tr>
<tr><td> 3</td><td>GPS+SBAS</td></tr>
<tr><td> 4</td><td>Galileo-NoSBAS</td></tr>
<tr><td> 6</td><td>Galileo+SBAS</td></tr>
<tr><td> 8</td><td>Beidou</td></tr>
<tr><td> 51</td><td>GPS+IMES+QZSS+SBAS (Japan Only)</td></tr>
<tr><td> 64</td><td>GLONASS</td></tr>
<tr><td> 66</td><td>GLONASS+SBAS</td></tr>
<tr><td> 67</td><td>GPS+GLONASS+SBAS</td></tr>
</table>
</ul>


<h2>Save GPS configuration (GPS_SAVE_CFG)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Determines whether the configuration for this GPS should be written to non-volatile memory on the GPS. Currently working for UBlox 6 series and above.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Do not save config</td></tr>
<tr><td>1</td><td>Save config</td></tr>
<tr><td>2</td><td>Save only when needed</td></tr>
</table>
</ul>


<h2>GNSS system configuration (GPS_GNSS_MODE2)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Bitmask for what GNSS system to use on the second GPS (all unchecked or zero to leave GPS as configured)</p>
<ul>
<li>Bitmask: 0:GPS,1:SBAS,2:Galileo,3:Beidou,4:IMES,5:QZSS,6:GLOSNASS</li>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Leave as currently configured</td></tr>
<tr><td> 1</td><td>GPS-NoSBAS</td></tr>
<tr><td> 3</td><td>GPS+SBAS</td></tr>
<tr><td> 4</td><td>Galileo-NoSBAS</td></tr>
<tr><td> 6</td><td>Galileo+SBAS</td></tr>
<tr><td> 8</td><td>Beidou</td></tr>
<tr><td> 51</td><td>GPS+IMES+QZSS+SBAS (Japan Only)</td></tr>
<tr><td> 64</td><td>GLONASS</td></tr>
<tr><td> 66</td><td>GLONASS+SBAS</td></tr>
<tr><td> 67</td><td>GPS+GLONASS+SBAS</td></tr>
</table>
</ul>


<h2>Automatic GPS configuration (GPS_AUTO_CONFIG)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Controls if the autopilot should automatically configure the GPS based on the parameters and default settings</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disables automatic configuration</td></tr>
<tr><td>1</td><td>Enable automatic configuration</td></tr>
</table>
</ul>


<h2>GPS update rate in milliseconds (GPS_RATE_MS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Controls how often the GPS should provide a position update. Lowering below 5Hz is not allowed</p>
<ul>
<li>Range: 50 200</li>
<table><th>Value</th><th>Meaning</th>
<tr><td>100</td><td>10Hz</td></tr>
<tr><td>125</td><td>8Hz</td></tr>
<tr><td>200</td><td>5Hz</td></tr>
</table>
<li>Units: milliseconds</li>
</ul>


<h2>GPS 2 update rate in milliseconds (GPS_RATE_MS2)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Controls how often the GPS should provide a position update. Lowering below 5Hz is not allowed</p>
<ul>
<li>Range: 50 200</li>
<table><th>Value</th><th>Meaning</th>
<tr><td>100</td><td>10Hz</td></tr>
<tr><td>125</td><td>8Hz</td></tr>
<tr><td>200</td><td>5Hz</td></tr>
</table>
<li>Units: milliseconds</li>
</ul>


<h2>Antenna X position offset (GPS_POS1_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>X position of the first GPS antenna in body frame. Positive X is forward of the origin. Use antenna phase centroid location if provided by the manufacturer.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Antenna Y position offset (GPS_POS1_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Y position of the first GPS antenna in body frame. Positive Y is to the right of the origin. Use antenna phase centroid location if provided by the manufacturer.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Antenna Z position offset (GPS_POS1_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Z position of the first GPS antenna in body frame. Positive Z is down from the origin. Use antenna phase centroid location if provided by the manufacturer.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Antenna X position offset (GPS_POS2_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>X position of the second GPS antenna in body frame. Positive X is forward of the origin. Use antenna phase centroid location if provided by the manufacturer.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Antenna Y position offset (GPS_POS2_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Y position of the second GPS antenna in body frame. Positive Y is to the right of the origin. Use antenna phase centroid location if provided by the manufacturer.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Antenna Z position offset (GPS_POS2_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Z position of the second GPS antenna in body frame. Positive Z is down from the origin. Use antenna phase centroid location if provided by the manufacturer.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>GPS delay in milliseconds (GPS_DELAY_MS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Controls the amount of GPS  measurement delay that the autopilot compensates for. Set to zero to use the default delay for the detected GPS type.</p>
<ul>
<li>Range: 0 250</li>
<li>Units: milliseconds</li>
<li>RebootRequired: True</li>
</ul>


<h2>GPS 2 delay in milliseconds (GPS_DELAY_MS2)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Controls the amount of GPS  measurement delay that the autopilot compensates for. Set to zero to use the default delay for the detected GPS type.</p>
<ul>
<li>Range: 0 250</li>
<li>Units: milliseconds</li>
<li>RebootRequired: True</li>
</ul>


<h2>Multi GPS Blending Mask (GPS_BLEND_MASK)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Determines which of the accuracy measures Horizontal position, Vertical Position and Speed are used to calculate the weighting on each GPS receiver when soft switching has been selected by setting GPS_AUTO_SWITCH to 2</p>
<ul>
<li>Bitmask: 0:Horiz Pos,1:Vert Pos,2:Speed</li>
</ul>


<h2>Blending time constant (GPS_BLEND_TC)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Controls the slowest time constant applied to the calculation of GPS position and height offsets used to adjust different GPS receivers for steady state position differences.</p>
<ul>
<li>Range: 5.0 30.0</li>
<li>Units: seconds</li>
</ul>


<h1>GRIP_ Parameters</h1>


<h2>Gripper Enable/Disable (GRIP_ENABLE)</h2>

<p>Gripper enable/disable</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td> 1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Gripper Type (GRIP_TYPE)</h2>

<p>Gripper enable/disable</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>Servo</td></tr>
<tr><td>2</td><td>EPM</td></tr>
</table>
</ul>


<h2>Gripper Grab PWM (GRIP_GRAB)</h2><em>Note: This parameter is for advanced users</em><br>

<p>PWM value in microseconds sent to Gripper to initiate grabbing the cargo</p>
<ul>
<li>Range: 1000 2000</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Gripper Release PWM (GRIP_RELEASE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>PWM value in microseconds sent to Gripper to release the cargo</p>
<ul>
<li>Range: 1000 2000</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Neutral PWM (GRIP_NEUTRAL)</h2><em>Note: This parameter is for advanced users</em><br>

<p>PWM value in microseconds sent to grabber when not grabbing or releasing</p>
<ul>
<li>Range: 1000 2000</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Gripper Regrab interval (GRIP_REGRAB)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Time in seconds that gripper will regrab the cargo to ensure grip has not weakened; 0 to disable</p>
<ul>
<li>Range: 0 255</li>
<li>Units: seconds</li>
</ul>


<h2>EPM UAVCAN Hardpoint ID (GRIP_UAVCAN_ID)</h2>

<p>Refer to https://docs.zubax.com/opengrab_epm_v3#UAVCAN_interface</p>
<ul>
<li>Range: 0 255</li>
</ul>


<h1>H_ Parameters</h1>


<h2>Collective Zero Thrust (H_COL_MID)</h2>

<p>Swash servo position corresponding to zero collective pitch (or zero thrust for asymmetric blades)</p>
<ul>
<li>Range: 1000 2000</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Collective Minimum (H_COL_MIN)</h2>

<p>Minimum blade pitch. Must be set for proper autorotation performance at best autorotation airspeed</p>
<ul>
<li>Range: 1000 2000</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Collective Maximum (H_COL_MAX)</h2>

<p>Maximum blade pitch. Must be set to correspond with maximum available engine torque at full collective climb</p>
<ul>
<li>Range: 1000 2000</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Collective-Yaw Mixing (H_COL_YAW)</h2>

<p>Feed-forward compensation to automatically add rudder input when collective pitch is increased. Can be positive or negative depending on mechanics.</p>
<ul>
<li>Range: -10 10</li>
<li>Increment: 0.1</li>
</ul>


<h2>Cyclic Degrees (H_CYCLIC_DEG)</h2>

<p>Cyclic tilt angle of the swashplate. Normally set this to whatever it takes to get 7-8 degrees of cyclic pitch</p>
<ul>
<li>Range: 0 45</li>
<li>Increment: 1</li>
<li>Units: degrees</li>
</ul>


<h2>Engine #1 Droop Response (H_GOV_DROOP)</h2>

<p>AutoThrottle governor droop response under load, normal settings of 0-100%. Higher value is quicker response but may cause surging. Adjust this to be as aggressive as possible without getting surging or Rrpm over-run when the governor engages. For twin-engine helicopters this will normally be tuned in static hover, adjusting the droop response higher on each engine until governor hunting is noted, then reduce the setting to where the governor is stable</p>
<ul>
<li>Range: 10 50</li>
<li>Increment: 1</li>
<li>Units: percent</li>
</ul>


<h2>Governor Torque Limiter (H_GOV_TORQUE)</h2>

<p>Adjusts the engine's torque rise percent on AutoThrottle during governor ramp-up to full engage speed. The torque rise will determine how fast the rotor speed will ramp up when the governor is turned on. 30% torque rise is a good starting setting to adjust the governor ramp-in for piston and turbine engines</p>
<ul>
<li>Range: 10 60</li>
<li>Increment: 1</li>
<li>Units: percent</li>
</ul>


<h2>Engine #1 TCGain (H_GOV_TCGAIN)</h2>

<p>Percentage of throttle curve in governor output. This provides a feed-forward response to sudden loading or unloading of the rotor system. If Rrpm drops below Rrpm Low Warning during full collective climb increase the throttle curve gain</p>
<ul>
<li>Range: 0 100</li>
<li>Increment: 1</li>
<li>Units: percent</li>
</ul>


<h2>Critical Rotor Speed (H_ROTOR_CRITICAL)</h2>

<p>Percentage of normal rotor speed where entry to autorotation becomes dangerous. For helicopters with rotor speed sensor should be set to a percentage of the rotor rpm setting. Even if governor is not used when a speed sensor is installed, set the rotor rpm to normal headspeed then set critical to a percentage of normal rpm (usually 90%). This can be considered the bottom of the warning arc for autorotation. For helicopters without rotor speed sensor leave at 90%. Lack of a speed sensor results in using an estimated rotor speed instead of actual and is only marginally accurate</p>
<ul>
<li>Range: 50 95</li>
<li>Increment: 1</li>
<li>Units: percent</li>
</ul>


<h2>Headspeed RPM (H_ROTOR_RPM)</h2>

<p>Set to the rotor rpm your helicopter runs in flight. When a speed sensor is installed the rotor governor maintains this speed. Also used for autorotation and for runup</p>
<ul>
<li>Range: 500 2500</li>
<li>Increment: 10</li>
</ul>


<h2>Rotor Runup Time (H_ROTOR_RUNUP)</h2>

<p>Time in seconds for the main rotor to reach full speed on AutoThrottle. SET TO ZERO TO USE ROTOR SPEED SENSOR FOR RUNUP (recommended). If not using rotor speed sensor the rotor runup must be at least 1 second longer than the throttle ramp time.!WARNING! - when measured rotor speed is not used to determine runup, setting rotor runup time to an excessively high value can cause rapid power recovery from manual throttle, resulting in blade lag and potential rotor imbalance. With all electric helicopters it is recommended to set rotor runup one second longer than throttle ramp time. Piston and turbine helicopters must use a rotor speed sensor with this setting set to zero</p>
<ul>
<li>Range: 0 60</li>
<li>Units: seconds</li>
</ul>


<h2>Swashplate Setup (H_SWASH_SETUP)</h2>

<p>Manual servo override for swashplate setup only</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Passthrough</td></tr>
<tr><td>2</td><td>Max collective</td></tr>
<tr><td>3</td><td>Mid collective</td></tr>
<tr><td>4</td><td>Min collective</td></tr>
</table>
</ul>


<h2>Engine Ground Idle (H_THROTTLE_IDLE)</h2>

<p>For piston or turbine engines in single-engine helicopters only. Use of manual throttle to set engine idle speed is recommended instead of using this setting. For twin-engine helicopters always set the engine ground idle speeds with the RC radio manual throttles as using this setting will not result in the same idle speed for both engines. At ground idle the engines should idle with clutch disengaged, and for engine start. !!WARNING!! Using this setting requires disarm of the flight control to shut down engines on either single or twin-engine helicopters. Using this setting for electric helicopters could result in motor start when the flight control system is armed. This is a legacy setting, it will be deprecated in future versions of HeliPilot</p>
<ul>
<li>Range: 0 55</li>
<li>Increment: 1</li>
</ul>


<h2>Engine #1 P1 (H_THROTTLE_P1)</h2>

<p>Sets the engine's throttle percent for the throttle curve with the swashplate all the way to its maximum negative or low collective pitch position. This setting, combined with THROTTLE_P2 corresponds to engine flight idle, rotor turning at rated speed with no engine load</p>
<ul>
<li>Range: 0 100</li>
<li>Increment: 1</li>
</ul>


<h2>Engine #1 P2 (H_THROTTLE_P2)</h2>

<p>Sets the engine's throttle percent for the throttle curve with the swashplate at 25% of it's full collective travel.This may or may not correspond to 25% position of the collective stick, depending on the range of negative pitch in the setup. Example: if the setup has -2 degree to +10 degree collective pitch setup, the total range is 12 degrees. 25% of 12 degrees is 3 degrees, so this setting would correspond to +1 degree of positive pitch. This setting, combined with THROTTLE_P1 corresponds to engine flight idle, rotors turning at rated speed with no engine load</p>
<ul>
<li>Range: 0 100</li>
<li>Increment: 1</li>
</ul>


<h2>Engine #1 P3 (H_THROTTLE_P3)</h2>

<p>Sets the engine's throttle percent for the throttle curve with the swashplate at 50% of it's full collective travel.This may or may not correspond to 50% position of the collective stick, depending on the range of negative pitch in the setup. Example: if the setup has -2 degree to +10 degree collective pitch setup, the total range is 12 degrees. 50% of 12 degrees is 6 degrees, so this setting would correspond to +4 degrees of positive pitch</p>
<ul>
<li>Range: 0 100</li>
<li>Increment: 1</li>
</ul>


<h2>Engine #1 P4 (H_THROTTLE_P4)</h2>

<p>Sets the engine's throttle percent for the throttle curve with the swashplate at 75% of it's full collective travel.This may or may not correspond to 75% position of the collective stick, depending on the range of negative pitch in the setup. Example: if the setup has -2 degree to +10 degree collective pitch setup, the total range is 12 degrees. 75% of 12 degrees is 9 degrees, so this setting would correspond to +7 degrees of positive pitch</p>
<ul>
<li>Range: 0 100</li>
<li>Increment: 1</li>
</ul>


<h2>Engine #1 P5 (H_THROTTLE_P5)</h2>

<p>Sets the engine's throttle percent for the throttle curve with the swashplate at 100% of it's full collective travel, which is maximum positive pitch</p>
<ul>
<li>Range: 0 100</li>
<li>Increment: 1</li>
</ul>


<h2>Throttle Ramp Time (H_THROTTLE_RAMP)</h2>

<p>Time in seconds for throttle to ramp from ground idle to AutoThrottle when manual throttle(s) are suddenly advanced from fuel cutoff to current throttle curve position. This setting is used primarily by piston and turbine engines to smoothly engage the transmission clutch. However, it can also be used for electric ESC's that do not have an internal soft-start. If used with electric ESC with soft-start it is recommended to set this to 1 second so as to not confuse the ESC's soft-start function</p>
<ul>
<li>Range: 0 60</li>
<li>Units: seconds</li>
</ul>


<h2>Number of Engines (H_NUM_ENGINES)</h2>

<p>Set number of active throttle controls for either single-engine or twin-engine helicopters. If twin-engine is selected RC7 input is used for engine #2 throttle control. RC8 input is used for engine #1 throttle control on both single and twin-engine helicopters. One of the SERVO outputs must be set to HeliThrottle2 to enable the throttle servo output for the second engine</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>1</td><td>Single Engine</td></tr>
<tr><td>2</td><td>Twin Engine</td></tr>
</table>
</ul>


<h2>Engine #2 Droop Response (H_GOV2_DROOP)</h2>

<p>AutoThrottle governor droop response under load for engine #2, normal settings of 10-100%. Higher value is quicker response but may cause surging. Adjust this to be as aggressive as possible without getting surging or Rrpm over-run when the governor engages. For twin-engine helicopters this will normally be tuned in static hover, adjusting the droop response higher on each engine until governor hunting is noted, then reduce the setting to where the governor is stable</p>
<ul>
<li>Range: 10 50</li>
<li>Increment: 1</li>
<li>Units: percent</li>
</ul>


<h2>Engine #2 TCGain (H_GOV2_TCGAIN)</h2>

<p>Percentage of throttle curve in governor output for engine #2. This provides a feed-forward response to sudden loading or unloading of the rotor system. If Rrpm drops below Rrpm Low Warning during full collective climb increase the throttle curve gain</p>
<ul>
<li>Range: 0 100</li>
<li>Increment: 1</li>
<li>Units: percent</li>
</ul>


<h2>Engine #2 P1 (H_THROTTLE2_P1)</h2>

<p>Sets the engine's throttle percent for the throttle curve with the swashplate all the way to its maximum negative or low collective pitch position for engine #2. This setting, combined with THROTTLE2_P2 corresponds to engine flight idle, rotors turning at rated speed with no engine load</p>
<ul>
<li>Range: 0 100</li>
<li>Increment: 1</li>
</ul>


<h2>Engine #2 P2 (H_THROTTLE2_P2)</h2>

<p>Sets the engine's throttle percent for the throttle curve with the swashplate at 25% of it's full collective travel for engine #2.This may or may not correspond to 25% position of the collective stick, depending on the range of negative pitch in the setup. Example: if the setup has -2 degree to +10 degree collective pitch setup, the total range is 12 degrees. 25% of 12 degrees is 3 degrees, so this setting would correspond to +1 degree of positive pitch. This setting, combined with THROTTLE2_P1 corresponds to engine flight idle, rotors turning at rated speed with no engine load</p>
<ul>
<li>Range: 0 100</li>
<li>Increment: 1</li>
</ul>


<h2>Engine #2 P3 (H_THROTTLE2_P3)</h2>

<p>Sets the engine's throttle percent for the throttle curve with the swashplate at 50% of it's full collective travel for engine #2.This may or may not correspond to 50% position of the collective stick, depending on the range of negative pitch in the setup. Example: if the setup has -2 degree to +10 degree collective pitch setup, the total range is 12 degrees. 50% of 12 degrees is 6 degrees, so this setting would correspond to +4 degrees of positive pitch</p>
<ul>
<li>Range: 0 100</li>
<li>Increment: 1</li>
</ul>


<h2>Engine #2 P4 (H_THROTTLE2_P4)</h2>

<p>Sets the engine's throttle percent for the throttle curve with the swashplate at 75% of it's full collective travel for engine #2.This may or may not correspond to 75% position of the collective stick, depending on the range of negative pitch in the setup. Example: if the setup has -2 degree to +10 degree collective pitch setup, the total range is 12 degrees. 75% of 12 degrees is 9 degrees, so this setting would correspond to +7 degrees of positive pitch</p>
<ul>
<li>Range: 0 100</li>
<li>Increment: 1</li>
</ul>


<h2>Engine #2 P5 (H_THROTTLE2_P5)</h2>

<p>Sets the engine's throttle percent for the throttle curve with the swashplate at 100% of it's full collective travel for engine #2, which is maximum positive pitch</p>
<ul>
<li>Range: 0 100</li>
<li>Increment: 1</li>
</ul>


<h1>H_SWASH Parameters</h1>


<h2>Swashplate Type (H_SWASHTYPE)</h2>

<p>H3_120/H3_140 plates have SERVO1 left side, SERVO2 right side, SERVO3 (elevator) in rear. HR3_120/HR3_140 have SERVO1 right side, SERVO2 left side, SERVO3 (elevator) in front. For HR3 style swashplate use H3_120/H3_140 and reverse servo and collective directions as necessary. For all H3_90 swashplates use H4_90 and don't use servo output for the missing servo. For H4-90 SERVOS1 and 2 are left/right respectively, SERVOS3 and 4 are rear/front respectively. For H4-45 SERVOS1 and 2 are LF/RF, SERVOS3 and 4 are LR/RR. For four-servo swashplates fourth servo output must be enabled on a SERVO output labeled Cyclic4 </p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>1</td><td>H1 non-CPPM</td></tr>
<tr><td>2</td><td>H3_140</td></tr>
<tr><td>3</td><td>H3_120</td></tr>
<tr><td>4</td><td>H4_90</td></tr>
<tr><td>5</td><td>H4_45</td></tr>
</table>
</ul>


<h2>Collective Control Direction (H_SWASHCOLL_DIR)</h2>

<p>Direction collective moves to increase blade pitch. 0 for Normal, 1 for Reversed</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>Linearize swashplate servo mechanical throw (H_SWASHLINEAR)</h2>

<p>This setting is primarily for four-servo swashplates to prevent servo binding. It linearizes the swashplate servo's mechanical output to account for nonlinear output due to arm rotation.  This requires a specific mechanical setup procedure to work properly.  The servo arm must be centered on the mechanical throw at the servo trim position and the servo trim position kept as close to 1500 pwm as possible. Leveling the swashplate can only be done through the swash links. After the swashplate is level the pitch links should be adjusted at a value of 1500 pwm to achieve zero blade pitch</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h1>IM_ Parameters</h1>


<h2>Stick At Bottom (IM_STAB_COL_1)</h2>

<p>Collective pitch percentage at 0% collective stick travel. If the setup has a significant amount of negative pitch, and the pilot desires to not use the negative pitch in Stabilize then set this higher than 0%</p>
<ul>
<li>Range: 0 30</li>
<li>Increment: 1</li>
<li>Units: percent</li>
</ul>


<h2>Stick at 40% (IM_STAB_COL_2)</h2>

<p>Collective pitch percentage at 40% collective stick travel. This setting allows a custom collective curve to get the helicopter to hover at center stick travel in Stabilize flight mode to line up the collective control for smooth transition to the altitude controlled flight modes. Setting this and the Stick at 60% points closer together will flatten the collective curve at center stick travel to make collective management easier in Stabilize flight mode</p>
<ul>
<li>Range: 30 65</li>
<li>Increment: 1</li>
<li>Units: percent</li>
</ul>


<h2>Stick at 60% (IM_STAB_COL_3)</h2>

<p>Collective pitch percentage at 60% collective stick travel. This setting allows a custom collective curve to get the helicopter to hover at center stick travel in Stabilize flight mode to line up the collective control for smooth transition to the altitude controlled flight modes. Setting this and the Stick at 40% points closer together will flatten the collective curve at center stick travel to make collective management easier in Stabilize flight mode</p>
<ul>
<li>Range: 50 85</li>
<li>Increment: 1</li>
<li>Units: percent</li>
</ul>


<h2>Stick At Top (IM_STAB_COL_4)</h2>

<p>Collective pitch percentage at 100% collective stick travel. This setting allows a custom collective maximum pitch in Stabilize flight mode. If the setup has a significant amount of maximum collective and it is desired to not use the full the collective pitch in Stabilize, set this to a lower value than 100%</p>
<ul>
<li>Range: 85 100</li>
<li>Increment: 1</li>
<li>Units: percent</li>
</ul>


<h2>Acro Mode Collective Expo (IM_ACRO_COL_EXP)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Used to soften collective pitch inputs near center point in Acro mode.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>0.1</td><td>Very Low</td></tr>
<tr><td>0.2</td><td>Low</td></tr>
<tr><td>0.3</td><td>Medium</td></tr>
<tr><td>0.4</td><td>High</td></tr>
<tr><td>0.5</td><td>Very High</td></tr>
</table>
</ul>


<h1>INS_ Parameters</h1>


<h2>IMU Product ID (INS_PRODUCT_ID)</h2><em>Note: This parameter is for advanced users</em><br>

<p>unused</p>
<ul>
</ul>


<h2>Gyro offsets of X axis (INS_GYROFFS_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Gyro sensor offsets of X axis. This is setup on each boot during gyro calibrations</p>
<ul>
<li>Units: radians per second</li>
</ul>


<h2>Gyro offsets of Y axis (INS_GYROFFS_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Gyro sensor offsets of Y axis. This is setup on each boot during gyro calibrations</p>
<ul>
<li>Units: radians per second</li>
</ul>


<h2>Gyro offsets of Z axis (INS_GYROFFS_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Gyro sensor offsets of Z axis. This is setup on each boot during gyro calibrations</p>
<ul>
<li>Units: radians per second</li>
</ul>


<h2>Gyro2 offsets of X axis (INS_GYR2OFFS_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Gyro2 sensor offsets of X axis. This is setup on each boot during gyro calibrations</p>
<ul>
<li>Units: radians per second</li>
</ul>


<h2>Gyro2 offsets of Y axis (INS_GYR2OFFS_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Gyro2 sensor offsets of Y axis. This is setup on each boot during gyro calibrations</p>
<ul>
<li>Units: radians per second</li>
</ul>


<h2>Gyro2 offsets of Z axis (INS_GYR2OFFS_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Gyro2 sensor offsets of Z axis. This is setup on each boot during gyro calibrations</p>
<ul>
<li>Units: radians per second</li>
</ul>


<h2>Gyro3 offsets of X axis (INS_GYR3OFFS_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Gyro3 sensor offsets of X axis. This is setup on each boot during gyro calibrations</p>
<ul>
<li>Units: radians per second</li>
</ul>


<h2>Gyro3 offsets of Y axis (INS_GYR3OFFS_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Gyro3 sensor offsets of Y axis. This is setup on each boot during gyro calibrations</p>
<ul>
<li>Units: radians per second</li>
</ul>


<h2>Gyro3 offsets of Z axis (INS_GYR3OFFS_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Gyro3 sensor offsets of Z axis. This is setup on each boot during gyro calibrations</p>
<ul>
<li>Units: radians per second</li>
</ul>


<h2>Accelerometer scaling of X axis (INS_ACCSCAL_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Accelerometer scaling of X axis.  Calculated during acceleration calibration routine</p>
<ul>
<li>Range: 0.8 1.2</li>
</ul>


<h2>Accelerometer scaling of Y axis (INS_ACCSCAL_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Accelerometer scaling of Y axis  Calculated during acceleration calibration routine</p>
<ul>
<li>Range: 0.8 1.2</li>
</ul>


<h2>Accelerometer scaling of Z axis (INS_ACCSCAL_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Accelerometer scaling of Z axis  Calculated during acceleration calibration routine</p>
<ul>
<li>Range: 0.8 1.2</li>
</ul>


<h2>Accelerometer offsets of X axis (INS_ACCOFFS_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Accelerometer offsets of X axis. This is setup using the acceleration calibration or level operations</p>
<ul>
<li>Range: -3.5 3.5</li>
<li>Units: meters per square second</li>
</ul>


<h2>Accelerometer offsets of Y axis (INS_ACCOFFS_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Accelerometer offsets of Y axis. This is setup using the acceleration calibration or level operations</p>
<ul>
<li>Range: -3.5 3.5</li>
<li>Units: meters per square second</li>
</ul>


<h2>Accelerometer offsets of Z axis (INS_ACCOFFS_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Accelerometer offsets of Z axis. This is setup using the acceleration calibration or level operations</p>
<ul>
<li>Range: -3.5 3.5</li>
<li>Units: meters per square second</li>
</ul>


<h2>Accelerometer2 scaling of X axis (INS_ACC2SCAL_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Accelerometer2 scaling of X axis.  Calculated during acceleration calibration routine</p>
<ul>
<li>Range: 0.8 1.2</li>
</ul>


<h2>Accelerometer2 scaling of Y axis (INS_ACC2SCAL_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Accelerometer2 scaling of Y axis  Calculated during acceleration calibration routine</p>
<ul>
<li>Range: 0.8 1.2</li>
</ul>


<h2>Accelerometer2 scaling of Z axis (INS_ACC2SCAL_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Accelerometer2 scaling of Z axis  Calculated during acceleration calibration routine</p>
<ul>
<li>Range: 0.8 1.2</li>
</ul>


<h2>Accelerometer2 offsets of X axis (INS_ACC2OFFS_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Accelerometer2 offsets of X axis. This is setup using the acceleration calibration or level operations</p>
<ul>
<li>Range: -3.5 3.5</li>
<li>Units: meters per square second</li>
</ul>


<h2>Accelerometer2 offsets of Y axis (INS_ACC2OFFS_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Accelerometer2 offsets of Y axis. This is setup using the acceleration calibration or level operations</p>
<ul>
<li>Range: -3.5 3.5</li>
<li>Units: meters per square second</li>
</ul>


<h2>Accelerometer2 offsets of Z axis (INS_ACC2OFFS_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Accelerometer2 offsets of Z axis. This is setup using the acceleration calibration or level operations</p>
<ul>
<li>Range: -3.5 3.5</li>
<li>Units: meters per square second</li>
</ul>


<h2>Accelerometer3 scaling of X axis (INS_ACC3SCAL_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Accelerometer3 scaling of X axis.  Calculated during acceleration calibration routine</p>
<ul>
<li>Range: 0.8 1.2</li>
</ul>


<h2>Accelerometer3 scaling of Y axis (INS_ACC3SCAL_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Accelerometer3 scaling of Y axis  Calculated during acceleration calibration routine</p>
<ul>
<li>Range: 0.8 1.2</li>
</ul>


<h2>Accelerometer3 scaling of Z axis (INS_ACC3SCAL_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Accelerometer3 scaling of Z axis  Calculated during acceleration calibration routine</p>
<ul>
<li>Range: 0.8 1.2</li>
</ul>


<h2>Accelerometer3 offsets of X axis (INS_ACC3OFFS_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Accelerometer3 offsets of X axis. This is setup using the acceleration calibration or level operations</p>
<ul>
<li>Range: -3.5 3.5</li>
<li>Units: meters per square second</li>
</ul>


<h2>Accelerometer3 offsets of Y axis (INS_ACC3OFFS_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Accelerometer3 offsets of Y axis. This is setup using the acceleration calibration or level operations</p>
<ul>
<li>Range: -3.5 3.5</li>
<li>Units: meters per square second</li>
</ul>


<h2>Accelerometer3 offsets of Z axis (INS_ACC3OFFS_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Accelerometer3 offsets of Z axis. This is setup using the acceleration calibration or level operations</p>
<ul>
<li>Range: -3.5 3.5</li>
<li>Units: meters per square second</li>
</ul>


<h2>Gyro filter cutoff frequency (INS_GYRO_FILTER)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Filter cutoff frequency for gyroscopes. This can be set to a lower value to try to cope with very high vibration levels in aircraft. This option takes effect on the next reboot. A value of zero means no filtering (not recommended!)</p>
<ul>
<li>Range: 0 127</li>
<li>Units: hertz</li>
</ul>


<h2>Accel filter cutoff frequency (INS_ACCEL_FILTER)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Filter cutoff frequency for accelerometers. This can be set to a lower value to try to cope with very high vibration levels in aircraft. This option takes effect on the next reboot. A value of zero means no filtering (not recommended!)</p>
<ul>
<li>Range: 0 127</li>
<li>Units: hertz</li>
</ul>


<h2>Use first IMU for attitude, velocity and position estimates (INS_USE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Use first IMU for attitude, velocity and position estimates</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Use second IMU for attitude, velocity and position estimates (INS_USE2)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Use second IMU for attitude, velocity and position estimates</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Use third IMU for attitude, velocity and position estimates (INS_USE3)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Use third IMU for attitude, velocity and position estimates</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Stillness threshold for detecting if we are moving (INS_STILL_THRESH)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Threshold to tolerate vibration to determine if vehicle is motionless. This depends on the frame type and if there is a constant vibration due to motors before launch or after landing. Total motionless is about 0.05. Suggested values: Planes/rover use 0.1, multirotors use 1, tradHeli uses 5</p>
<ul>
<li>Range: 0.05 50</li>
</ul>


<h2>Gyro Calibration scheme (INS_GYR_CAL)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Conrols when automatic gyro calibration is performed</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Never</td></tr>
<tr><td> 1</td><td>Start-up only</td></tr>
</table>
</ul>


<h2>Accel cal trim option (INS_TRIM_OPTION)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Specifies how the accel cal routine determines the trims</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Don't adjust the trims</td></tr>
<tr><td>1</td><td>Assume first orientation was level</td></tr>
<tr><td>2</td><td>Assume ACC_BODYFIX is perfectly aligned to the vehicle</td></tr>
</table>
</ul>


<h2>Body-fixed accelerometer (INS_ACC_BODYFIX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>The body-fixed accelerometer to be used for trim calculation</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>1</td><td>IMU 1</td></tr>
<tr><td>2</td><td>IMU 2</td></tr>
<tr><td>3</td><td>IMU 3</td></tr>
</table>
</ul>


<h2>IMU accelerometer X position (INS_POS1_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>X position of the first IMU Accelerometer in body frame. Positive X is forward of the origin. Attention: The IMU should be located as close to the vehicle c.g. as practical so that the value of this parameter is minimised. Failure to do so can result in noisy navigation velocity measurements due to vibration and IMU gyro noise. If the IMU cannot be moved and velocity noise is a problem, a location closer to the IMU can be used as the body frame origin.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>IMU accelerometer Y position (INS_POS1_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Y position of the first IMU accelerometer in body frame. Positive Y is to the right of the origin. Attention: The IMU should be located as close to the vehicle c.g. as practical so that the value of this parameter is minimised. Failure to do so can result in noisy navigation velocity measurements due to vibration and IMU gyro noise. If the IMU cannot be moved and velocity noise is a problem, a location closer to the IMU can be used as the body frame origin.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>IMU accelerometer Z position (INS_POS1_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Z position of the first IMU accelerometer in body frame. Positive Z is down from the origin. Attention: The IMU should be located as close to the vehicle c.g. as practical so that the value of this parameter is minimised. Failure to do so can result in noisy navigation velocity measurements due to vibration and IMU gyro noise. If the IMU cannot be moved and velocity noise is a problem, a location closer to the IMU can be used as the body frame origin.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>IMU accelerometer X position (INS_POS2_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>X position of the second IMU accelerometer in body frame. Positive X is forward of the origin. Attention: The IMU should be located as close to the vehicle c.g. as practical so that the value of this parameter is minimised. Failure to do so can result in noisy navigation velocity measurements due to vibration and IMU gyro noise. If the IMU cannot be moved and velocity noise is a problem, a location closer to the IMU can be used as the body frame origin.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>IMU accelerometer Y position (INS_POS2_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Y position of the second IMU accelerometer in body frame. Positive Y is to the right of the origin. Attention: The IMU should be located as close to the vehicle c.g. as practical so that the value of this parameter is minimised. Failure to do so can result in noisy navigation velocity measurements due to vibration and IMU gyro noise. If the IMU cannot be moved and velocity noise is a problem, a location closer to the IMU can be used as the body frame origin.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>IMU accelerometer Z position (INS_POS2_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Z position of the second IMU accelerometer in body frame. Positive Z is down from the origin. Attention: The IMU should be located as close to the vehicle c.g. as practical so that the value of this parameter is minimised. Failure to do so can result in noisy navigation velocity measurements due to vibration and IMU gyro noise. If the IMU cannot be moved and velocity noise is a problem, a location closer to the IMU can be used as the body frame origin.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>IMU accelerometer X position (INS_POS3_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>X position of the third IMU accelerometer in body frame. Positive X is forward of the origin. Attention: The IMU should be located as close to the vehicle c.g. as practical so that the value of this parameter is minimised. Failure to do so can result in noisy navigation velocity measurements due to vibration and IMU gyro noise. If the IMU cannot be moved and velocity noise is a problem, a location closer to the IMU can be used as the body frame origin.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>IMU accelerometer Y position (INS_POS3_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Y position of the third IMU accelerometer in body frame. Positive Y is to the right of the origin. Attention: The IMU should be located as close to the vehicle c.g. as practical so that the value of this parameter is minimised. Failure to do so can result in noisy navigation velocity measurements due to vibration and IMU gyro noise. If the IMU cannot be moved and velocity noise is a problem, a location closer to the IMU can be used as the body frame origin.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>IMU accelerometer Z position (INS_POS3_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Z position of the third IMU accelerometer in body frame. Positive Z is down from the origin. Attention: The IMU should be located as close to the vehicle c.g. as practical so that the value of this parameter is minimised. Failure to do so can result in noisy navigation velocity measurements due to vibration and IMU gyro noise. If the IMU cannot be moved and velocity noise is a problem, a location closer to the IMU can be used as the body frame origin.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Gyro ID (INS_GYR_ID)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Gyro sensor ID, taking into account its type, bus and instance</p>
<ul>
<li>ReadOnly: True</li>
</ul>


<h2>Gyro2 ID (INS_GYR2_ID)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Gyro2 sensor ID, taking into account its type, bus and instance</p>
<ul>
<li>ReadOnly: True</li>
</ul>


<h2>Gyro3 ID (INS_GYR3_ID)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Gyro3 sensor ID, taking into account its type, bus and instance</p>
<ul>
<li>ReadOnly: True</li>
</ul>


<h2>Accelerometer ID (INS_ACC_ID)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Accelerometer sensor ID, taking into account its type, bus and instance</p>
<ul>
<li>ReadOnly: True</li>
</ul>


<h2>Accelerometer2 ID (INS_ACC2_ID)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Accelerometer2 sensor ID, taking into account its type, bus and instance</p>
<ul>
<li>ReadOnly: True</li>
</ul>


<h2>Accelerometer3 ID (INS_ACC3_ID)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Accelerometer3 sensor ID, taking into account its type, bus and instance</p>
<ul>
<li>ReadOnly: True</li>
</ul>


<h2>Fast sampling mask (INS_FAST_SAMPLE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Mask of IMUs to enable fast sampling on, if available</p>
<ul>
<li>Bitmask: 0:FirstIMU,1:SecondIMU,2:ThirdIMU</li>
<table><th>Value</th><th>Meaning</th>
<tr><td>1</td><td>FirstIMUOnly</td></tr>
<tr><td>3</td><td>FirstAndSecondIMU</td></tr>
</table>
</ul>


<h1>INS_LOG_ Parameters</h1>


<h2>sample count per batch (INS_LOG_BAT_CNT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Number of samples to take when logging streams of IMU sensor readings.  Will be rounded down to a multiple of 32.</p>
<ul>
<li>Increment: 32</li>
</ul>


<h2>Sensor Bitmask (INS_LOG_BAT_MASK)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Bitmap of which IMUs to log batch data for</p>
<ul>
<li>Bitmask: 0:IMU1,1:IMU2,2:IMU3</li>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>First IMU</td></tr>
<tr><td>255</td><td>All</td></tr>
</table>
</ul>


<h2>Batch Logging Options Mask (INS_LOG_BAT_OPT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Options for the BatchSampler</p>
<ul>
<li>Bitmask: 0:Sensor-Rate Logging (sample at full sensor rate seen by AP)</li>
</ul>


<h2>logging interval (INS_LOG_BAT_LGIN)</h2>

<p>Interval between pushing samples to the DataFlash log</p>
<ul>
<li>Units: milliseconds</li>
<li>Increment: 10</li>
</ul>


<h2>logging count (INS_LOG_BAT_LGCT)</h2>

<p>Number of samples to push to count every INS_LOG_BAT_LGIN</p>
<ul>
<li>Increment: 1</li>
</ul>


<h1>INS_NOTCH_ Parameters</h1>


<h2>Enable (INS_NOTCH_ENABLE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Enable notch filter</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Frequency (INS_NOTCH_FREQ)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Notch center frequency in Hz</p>
<ul>
<li>Range: 10 200</li>
<li>Units: hertz</li>
</ul>


<h2>Bandwidth (INS_NOTCH_BW)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Notch bandwidth in Hz</p>
<ul>
<li>Range: 5 50</li>
<li>Units: hertz</li>
</ul>


<h2>Attenuation (INS_NOTCH_ATT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Notch attenuation in dB</p>
<ul>
<li>Range: 5 30</li>
<li>Units: decibel</li>
</ul>


<h1>LGR_ Parameters</h1>


<h2>Landing Gear Servo Retracted PWM Value (LGR_SERVO_RTRACT)</h2>

<p>Servo PWM value in microseconds when landing gear is retracted</p>
<ul>
<li>Range: 1000 2000</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Landing Gear Servo Deployed PWM Value (LGR_SERVO_DEPLOY)</h2>

<p>Servo PWM value in microseconds when landing gear is deployed</p>
<ul>
<li>Range: 1000 2000</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Landing Gear Startup position (LGR_STARTUP)</h2>

<p>Landing Gear Startup behaviour control</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>WaitForPilotInput</td></tr>
<tr><td> 1</td><td>Retract</td></tr>
<tr><td> 2</td><td>Deploy</td></tr>
</table>
</ul>


<h1>LOG Parameters</h1>


<h2>DataFlash Backend Storage type (LOG_BACKEND_TYPE)</h2>

<p>0 for None, 1 for File, 2 for dataflash mavlink, 3 for both file and dataflash</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>File</td></tr>
<tr><td>2</td><td>MAVLink</td></tr>
<tr><td>3</td><td>BothFileAndMAVLink</td></tr>
</table>
</ul>


<h2>Maximum DataFlash File Backend buffer size (in kilobytes) (LOG_FILE_BUFSIZE)</h2>

<p>The DataFlash_File backend uses a buffer to store data before writing to the block device.  Raising this value may reduce "gaps" in your SD card logging.  This buffer size may be reduced depending on available memory.  PixHawk requires at least 4 kilobytes.  Maximum value available here is 64 kilobytes.</p>
<ul>
</ul>


<h2>Enable logging while disarmed (LOG_DISARMED)</h2>

<p>If LOG_DISARMED is set to 1 then logging will be enabled while disarmed. This can make for very large logfiles but can help a lot when tracking down startup issues</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Enable logging of information needed for Replay (LOG_REPLAY)</h2>

<p>If LOG_REPLAY is set to 1 then the EKF2 state estimator will log detailed information needed for diagnosing problems with the Kalman filter. It is suggested that you also raise LOG_FILE_BUFSIZE to give more buffer space for logging and use a high quality microSD card to ensure no sensor data is lost</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Stop logging to current file on disarm (LOG_FILE_DSRMROT)</h2>

<p>When set, the current log file is closed when the vehicle is disarmed.  If LOG_DISARMED is set then a fresh log will be opened.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Maximum DataFlash MAVLink Backend buffer size (LOG_MAV_BUFSIZE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Maximum amount of memory to allocate to DataFlash-over-mavlink</p>
<ul>
<li>Units: kilobytes</li>
</ul>


<h1>LOIT_ Parameters</h1>


<h2>Loiter Angle Max (LOIT_ANG_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Loiter maximum lean angle. Set to zero for 2/3 of PSC_ANGLE_MAX or ANGLE_MAX</p>
<ul>
<li>Range: 0 45</li>
<li>Increment: 1</li>
<li>Units: degrees</li>
</ul>


<h2>Loiter Horizontal Maximum Speed (LOIT_SPEED)</h2>

<p>Defines the maximum speed in cm/s which the aircraft will travel horizontally while in loiter mode</p>
<ul>
<li>Range: 20 2000</li>
<li>Increment: 50</li>
<li>Units: centimeters per second</li>
</ul>


<h2>Loiter maximum correction acceleration (LOIT_ACC_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Loiter maximum correction acceleration in cm/s/s.  Higher values cause the copter to correct position errors more aggressively.</p>
<ul>
<li>Range: 100 981</li>
<li>Increment: 1</li>
<li>Units: centimeters per square second</li>
</ul>


<h2>Loiter braking acceleration (LOIT_BRK_ACCEL)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Loiter braking acceleration in cm/s/s. Higher values stop the copter more quickly when the stick is centered.</p>
<ul>
<li>Range: 25 250</li>
<li>Increment: 1</li>
<li>Units: centimeters per square second</li>
</ul>


<h2>Loiter braking jerk (LOIT_BRK_JERK)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Loiter braking jerk in cm/s/s/s. Higher values will remove braking faster if the pilot moves the sticks during a braking manuver.</p>
<ul>
<li>Range: 500 5000</li>
<li>Increment: 1</li>
<li>Units: centimeters per cubic second</li>
</ul>


<h2>Loiter brake start delay (in seconds) (LOIT_BRK_DELAY)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Loiter brake start delay (in seconds)</p>
<ul>
<li>Range: 0 2</li>
<li>Increment: 0.1</li>
<li>Units: seconds</li>
</ul>


<h1>MIS_ Parameters</h1>


<h2>Total mission commands (MIS_TOTAL)</h2><em>Note: This parameter is for advanced users</em><br>

<p>The number of mission mission items that has been loaded by the ground station. Do not change this manually.</p>
<ul>
<li>Range: 0 32766</li>
<li>Increment: 1</li>
</ul>


<h2>Mission Restart when entering Auto mode (MIS_RESTART)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Controls mission starting point when entering Auto mode (either restart from beginning of mission or resume from last command run)</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Resume Mission</td></tr>
<tr><td> 1</td><td>Restart Mission</td></tr>
</table>
</ul>


<h2>Mission options bitmask (MIS_OPTIONS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Bitmask of what options to use in missions.</p>
<ul>
<li>Bitmask: 0:Clear Mission on reboot</li>
</ul>


<h1>MNT Parameters</h1>


<h2>Mount default operating mode (MNT_DEFLT_MODE)</h2>

<p>Mount default operating mode on startup and after control is returned from autopilot</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Retracted</td></tr>
<tr><td>1</td><td>Neutral</td></tr>
<tr><td>2</td><td>MavLink Targeting</td></tr>
<tr><td>3</td><td>RC Targeting</td></tr>
<tr><td>4</td><td>GPS Point</td></tr>
</table>
</ul>


<h2>Mount roll angle when in retracted position (MNT_RETRACT_X)</h2>

<p>Mount roll angle when in retracted position</p>
<ul>
<li>Range: -180.00 179.99</li>
<li>Increment: 1</li>
<li>Units: degrees</li>
</ul>


<h2>Mount tilt/pitch angle when in retracted position (MNT_RETRACT_Y)</h2>

<p>Mount tilt/pitch angle when in retracted position</p>
<ul>
<li>Range: -180.00 179.99</li>
<li>Increment: 1</li>
<li>Units: degrees</li>
</ul>


<h2>Mount yaw/pan angle when in retracted position (MNT_RETRACT_Z)</h2>

<p>Mount yaw/pan angle when in retracted position</p>
<ul>
<li>Range: -180.00 179.99</li>
<li>Increment: 1</li>
<li>Units: degrees</li>
</ul>


<h2>Mount roll angle when in neutral position (MNT_NEUTRAL_X)</h2>

<p>Mount roll angle when in neutral position</p>
<ul>
<li>Range: -180.00 179.99</li>
<li>Increment: 1</li>
<li>Units: degrees</li>
</ul>


<h2>Mount tilt/pitch angle when in neutral position (MNT_NEUTRAL_Y)</h2>

<p>Mount tilt/pitch angle when in neutral position</p>
<ul>
<li>Range: -180.00 179.99</li>
<li>Increment: 1</li>
<li>Units: degrees</li>
</ul>


<h2>Mount pan/yaw angle when in neutral position (MNT_NEUTRAL_Z)</h2>

<p>Mount pan/yaw angle when in neutral position</p>
<ul>
<li>Range: -180.00 179.99</li>
<li>Increment: 1</li>
<li>Units: degrees</li>
</ul>


<h2>Stabilize mount's roll angle (MNT_STAB_ROLL)</h2>

<p>enable roll stabilisation relative to Earth</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Stabilize mount's pitch/tilt angle (MNT_STAB_TILT)</h2>

<p>enable tilt/pitch stabilisation relative to Earth</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Stabilize mount pan/yaw angle (MNT_STAB_PAN)</h2>

<p>enable pan/yaw stabilisation relative to Earth</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>roll RC input channel (MNT_RC_IN_ROLL)</h2>

<p>0 for none, any other for the RC channel to be used to control roll movements</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>5</td><td>RC5</td></tr>
<tr><td>6</td><td>RC6</td></tr>
<tr><td>7</td><td>RC7</td></tr>
<tr><td>8</td><td>RC8</td></tr>
<tr><td>9</td><td>RC9</td></tr>
<tr><td>10</td><td>RC10</td></tr>
<tr><td>11</td><td>RC11</td></tr>
<tr><td>12</td><td>RC12</td></tr>
</table>
</ul>


<h2>Minimum roll angle (MNT_ANGMIN_ROL)</h2>

<p>Minimum physical roll angular position of mount.</p>
<ul>
<li>Range: -18000 17999</li>
<li>Increment: 1</li>
<li>Units: centidegrees</li>
</ul>


<h2>Maximum roll angle (MNT_ANGMAX_ROL)</h2>

<p>Maximum physical roll angular position of the mount</p>
<ul>
<li>Range: -18000 17999</li>
<li>Increment: 1</li>
<li>Units: centidegrees</li>
</ul>


<h2>tilt (pitch) RC input channel (MNT_RC_IN_TILT)</h2>

<p>0 for none, any other for the RC channel to be used to control tilt (pitch) movements</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>5</td><td>RC5</td></tr>
<tr><td>6</td><td>RC6</td></tr>
<tr><td>7</td><td>RC7</td></tr>
<tr><td>8</td><td>RC8</td></tr>
<tr><td>9</td><td>RC9</td></tr>
<tr><td>10</td><td>RC10</td></tr>
<tr><td>11</td><td>RC11</td></tr>
<tr><td>12</td><td>RC12</td></tr>
</table>
</ul>


<h2>Minimum tilt angle (MNT_ANGMIN_TIL)</h2>

<p>Minimum physical tilt (pitch) angular position of mount.</p>
<ul>
<li>Range: -18000 17999</li>
<li>Increment: 1</li>
<li>Units: centidegrees</li>
</ul>


<h2>Maximum tilt angle (MNT_ANGMAX_TIL)</h2>

<p>Maximum physical tilt (pitch) angular position of the mount</p>
<ul>
<li>Range: -18000 17999</li>
<li>Increment: 1</li>
<li>Units: centidegrees</li>
</ul>


<h2>pan (yaw) RC input channel (MNT_RC_IN_PAN)</h2>

<p>0 for none, any other for the RC channel to be used to control pan (yaw) movements</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>5</td><td>RC5</td></tr>
<tr><td>6</td><td>RC6</td></tr>
<tr><td>7</td><td>RC7</td></tr>
<tr><td>8</td><td>RC8</td></tr>
<tr><td>9</td><td>RC9</td></tr>
<tr><td>10</td><td>RC10</td></tr>
<tr><td>11</td><td>RC11</td></tr>
<tr><td>12</td><td>RC12</td></tr>
</table>
</ul>


<h2>Minimum pan angle (MNT_ANGMIN_PAN)</h2>

<p>Minimum physical pan (yaw) angular position of mount.</p>
<ul>
<li>Range: -18000 17999</li>
<li>Increment: 1</li>
<li>Units: centidegrees</li>
</ul>


<h2>Maximum pan angle (MNT_ANGMAX_PAN)</h2>

<p>Maximum physical pan (yaw) angular position of the mount</p>
<ul>
<li>Range: -18000 17999</li>
<li>Increment: 1</li>
<li>Units: centidegrees</li>
</ul>


<h2>mount joystick speed (MNT_JSTICK_SPD)</h2>

<p>0 for position control, small for low speeds, 100 for max speed. A good general value is 10 which gives a movement speed of 3 degrees per second.</p>
<ul>
<li>Range: 0 100</li>
<li>Increment: 1</li>
</ul>


<h2>Roll stabilization lead time (MNT_LEAD_RLL)</h2>

<p>Causes the servo angle output to lead the current angle of the vehicle by some amount of time based on current angular rate, compensating for servo delay. Increase until the servo is responsive but doesn't overshoot. Does nothing with pan stabilization enabled.</p>
<ul>
<li>Range: 0.0 0.2</li>
<li>Increment: .005</li>
<li>Units: seconds</li>
</ul>


<h2>Pitch stabilization lead time (MNT_LEAD_PTCH)</h2>

<p>Causes the servo angle output to lead the current angle of the vehicle by some amount of time based on current angular rate. Increase until the servo is responsive but doesn't overshoot. Does nothing with pan stabilization enabled.</p>
<ul>
<li>Range: 0.0 0.2</li>
<li>Increment: .005</li>
<li>Units: seconds</li>
</ul>


<h2>Mount Type (MNT_TYPE)</h2>

<p>Mount Type (None, Servo or MAVLink)</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td> 1</td><td>Servo</td></tr>
<tr><td> 2</td><td>3DR Solo</td></tr>
<tr><td> 3</td><td>Alexmos Serial</td></tr>
<tr><td> 4</td><td>SToRM32 MAVLink</td></tr>
<tr><td> 5</td><td>SToRM32 Serial</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Mount default operating mode (MNT2_DEFLT_MODE)</h2>

<p>Mount default operating mode on startup and after control is returned from autopilot</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Retracted</td></tr>
<tr><td>1</td><td>Neutral</td></tr>
<tr><td>2</td><td>MavLink Targeting</td></tr>
<tr><td>3</td><td>RC Targeting</td></tr>
<tr><td>4</td><td>GPS Point</td></tr>
</table>
</ul>


<h2>Mount2 roll angle when in retracted position (MNT2_RETRACT_X)</h2>

<p>Mount2 roll angle when in retracted position</p>
<ul>
<li>Range: -180.00 179.99</li>
<li>Increment: 1</li>
<li>Units: degrees</li>
</ul>


<h2>Mount2 tilt/pitch angle when in retracted position (MNT2_RETRACT_Y)</h2>

<p>Mount2 tilt/pitch angle when in retracted position</p>
<ul>
<li>Range: -180.00 179.99</li>
<li>Increment: 1</li>
<li>Units: degrees</li>
</ul>


<h2>Mount2 yaw/pan angle when in retracted position (MNT2_RETRACT_Z)</h2>

<p>Mount2 yaw/pan angle when in retracted position</p>
<ul>
<li>Range: -180.00 179.99</li>
<li>Increment: 1</li>
<li>Units: degrees</li>
</ul>


<h2>Mount2 roll angle when in neutral position (MNT2_NEUTRAL_X)</h2>

<p>Mount2 roll angle when in neutral position</p>
<ul>
<li>Range: -180.00 179.99</li>
<li>Increment: 1</li>
<li>Units: degrees</li>
</ul>


<h2>Mount2 tilt/pitch angle when in neutral position (MNT2_NEUTRAL_Y)</h2>

<p>Mount2 tilt/pitch angle when in neutral position</p>
<ul>
<li>Range: -180.00 179.99</li>
<li>Increment: 1</li>
<li>Units: degrees</li>
</ul>


<h2>Mount2 pan/yaw angle when in neutral position (MNT2_NEUTRAL_Z)</h2>

<p>Mount2 pan/yaw angle when in neutral position</p>
<ul>
<li>Range: -180.00 179.99</li>
<li>Increment: 1</li>
<li>Units: degrees</li>
</ul>


<h2>Stabilize Mount2's roll angle (MNT2_STAB_ROLL)</h2>

<p>enable roll stabilisation relative to Earth</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Stabilize Mount2's pitch/tilt angle (MNT2_STAB_TILT)</h2>

<p>enable tilt/pitch stabilisation relative to Earth</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Stabilize mount2 pan/yaw angle (MNT2_STAB_PAN)</h2>

<p>enable pan/yaw stabilisation relative to Earth</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Mount2's roll RC input channel (MNT2_RC_IN_ROLL)</h2>

<p>0 for none, any other for the RC channel to be used to control roll movements</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>5</td><td>RC5</td></tr>
<tr><td>6</td><td>RC6</td></tr>
<tr><td>7</td><td>RC7</td></tr>
<tr><td>8</td><td>RC8</td></tr>
<tr><td>9</td><td>RC9</td></tr>
<tr><td>10</td><td>RC10</td></tr>
<tr><td>11</td><td>RC11</td></tr>
<tr><td>12</td><td>RC12</td></tr>
</table>
</ul>


<h2>Mount2's minimum roll angle (MNT2_ANGMIN_ROL)</h2>

<p>Mount2's minimum physical roll angular position</p>
<ul>
<li>Range: -18000 17999</li>
<li>Increment: 1</li>
<li>Units: centidegrees</li>
</ul>


<h2>Mount2's maximum roll angle (MNT2_ANGMAX_ROL)</h2>

<p>Mount2's maximum physical roll angular position</p>
<ul>
<li>Range: -18000 17999</li>
<li>Increment: 1</li>
<li>Units: centidegrees</li>
</ul>


<h2>Mount2's tilt (pitch) RC input channel (MNT2_RC_IN_TILT)</h2>

<p>0 for none, any other for the RC channel to be used to control tilt (pitch) movements</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>5</td><td>RC5</td></tr>
<tr><td>6</td><td>RC6</td></tr>
<tr><td>7</td><td>RC7</td></tr>
<tr><td>8</td><td>RC8</td></tr>
<tr><td>9</td><td>RC9</td></tr>
<tr><td>10</td><td>RC10</td></tr>
<tr><td>11</td><td>RC11</td></tr>
<tr><td>12</td><td>RC12</td></tr>
</table>
</ul>


<h2>Mount2's minimum tilt angle (MNT2_ANGMIN_TIL)</h2>

<p>Mount2's minimum physical tilt (pitch) angular position</p>
<ul>
<li>Range: -18000 17999</li>
<li>Increment: 1</li>
<li>Units: centidegrees</li>
</ul>


<h2>Mount2's maximum tilt angle (MNT2_ANGMAX_TIL)</h2>

<p>Mount2's maximum physical tilt (pitch) angular position</p>
<ul>
<li>Range: -18000 17999</li>
<li>Increment: 1</li>
<li>Units: centidegrees</li>
</ul>


<h2>Mount2's pan (yaw) RC input channel (MNT2_RC_IN_PAN)</h2>

<p>0 for none, any other for the RC channel to be used to control pan (yaw) movements</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>5</td><td>RC5</td></tr>
<tr><td>6</td><td>RC6</td></tr>
<tr><td>7</td><td>RC7</td></tr>
<tr><td>8</td><td>RC8</td></tr>
<tr><td>9</td><td>RC9</td></tr>
<tr><td>10</td><td>RC10</td></tr>
<tr><td>11</td><td>RC11</td></tr>
<tr><td>12</td><td>RC12</td></tr>
</table>
</ul>


<h2>Mount2's minimum pan angle (MNT2_ANGMIN_PAN)</h2>

<p>Mount2's minimum physical pan (yaw) angular position</p>
<ul>
<li>Range: -18000 17999</li>
<li>Increment: 1</li>
<li>Units: centidegrees</li>
</ul>


<h2>Mount2's maximum pan angle (MNT2_ANGMAX_PAN)</h2>

<p>MOunt2's maximum physical pan (yaw) angular position</p>
<ul>
<li>Range: -18000 17999</li>
<li>Increment: 1</li>
<li>Units: centidegrees</li>
</ul>


<h2>Mount2's Roll stabilization lead time (MNT2_LEAD_RLL)</h2>

<p>Causes the servo angle output to lead the current angle of the vehicle by some amount of time based on current angular rate, compensating for servo delay. Increase until the servo is responsive but doesn't overshoot. Does nothing with pan stabilization enabled.</p>
<ul>
<li>Range: 0.0 0.2</li>
<li>Increment: .005</li>
<li>Units: seconds</li>
</ul>


<h2>Mount2's Pitch stabilization lead time (MNT2_LEAD_PTCH)</h2>

<p>Causes the servo angle output to lead the current angle of the vehicle by some amount of time based on current angular rate. Increase until the servo is responsive but doesn't overshoot. Does nothing with pan stabilization enabled.</p>
<ul>
<li>Range: 0.0 0.2</li>
<li>Increment: .005</li>
<li>Units: seconds</li>
</ul>


<h2>Mount2 Type (MNT2_TYPE)</h2>

<p>Mount Type (None, Servo or MAVLink)</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td> 1</td><td>Servo</td></tr>
<tr><td> 2</td><td>3DR Solo</td></tr>
<tr><td> 3</td><td>Alexmos Serial</td></tr>
<tr><td> 4</td><td>SToRM32 MAVLink</td></tr>
<tr><td> 5</td><td>SToRM32 Serial</td></tr>
</table>
</ul>


<h1>MOT_ Parameters</h1>


<h2>Matrix Yaw Min (MOT_YAW_HEADROOM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Yaw control is given at least this pwm in microseconds range</p>
<ul>
<li>Range: 0 500</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Thrust Curve Expo (MOT_THST_EXPO)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Motor thrust curve exponent (from 0 for linear to 1.0 for second order curve)</p>
<ul>
<li>Range: 0.25 0.8</li>
</ul>


<h2>Motor Spin maximum (MOT_SPIN_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Point at which the thrust saturates expressed as a number from 0 to 1 in the entire output range</p>
<ul>
<li>Values: 0.9:Low, 0.95:Default, 1.0:High</li>
</ul>


<h2>Battery voltage compensation maximum voltage (MOT_BAT_VOLT_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Battery voltage compensation maximum voltage (voltage above this will have no additional scaling effect on thrust).  Recommend 4.4 * cell count, 0 = Disabled</p>
<ul>
<li>Range: 6 35</li>
<li>Units: volt</li>
</ul>


<h2>Battery voltage compensation minimum voltage (MOT_BAT_VOLT_MIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Battery voltage compensation minimum voltage (voltage below this will have no additional scaling effect on thrust).  Recommend 3.5 * cell count, 0 = Disabled</p>
<ul>
<li>Range: 6 35</li>
<li>Units: volt</li>
</ul>


<h2>Motor Current Max (MOT_BAT_CURR_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Maximum current over which maximum throttle is limited (0 = Disabled)</p>
<ul>
<li>Range: 0 200</li>
<li>Units: ampere</li>
</ul>


<h2>Output PWM type (MOT_PWM_TYPE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This selects the output PWM type, allowing for normal PWM continuous output, OneShot, brushed or DShot motor output</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>OneShot</td></tr>
<tr><td>2</td><td>OneShot125</td></tr>
<tr><td>3</td><td>Brushed</td></tr>
<tr><td>4</td><td>DShot150</td></tr>
<tr><td>5</td><td>DShot300</td></tr>
<tr><td>6</td><td>DShot600</td></tr>
<tr><td>7</td><td>DShot1200</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>PWM output miniumum (MOT_PWM_MIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the min PWM output value in microseconds that will ever be output to the motors, 0 = use input RC3_MIN</p>
<ul>
<li>Range: 0 2000</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>PWM output maximum (MOT_PWM_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the max PWM value in microseconds that will ever be output to the motors, 0 = use input RC3_MAX</p>
<ul>
<li>Range: 0 2000</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Motor Spin minimum (MOT_SPIN_MIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Point at which the thrust starts expressed as a number from 0 to 1 in the entire output range.  Should be higher than MOT_SPIN_ARM.</p>
<ul>
<li>Values: 0.0:Low, 0.15:Default, 0.3:High</li>
</ul>


<h2>Motor Spin armed (MOT_SPIN_ARM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Point at which the motors start to spin expressed as a number from 0 to 1 in the entire output range.  Should be lower than MOT_SPIN_MIN.</p>
<ul>
<li>Values: 0.0:Low, 0.1:Default, 0.2:High</li>
</ul>


<h2>Motor Current Max Time Constant (MOT_BAT_CURR_TC)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Time constant used to limit the maximum current</p>
<ul>
<li>Range: 0 10</li>
<li>Units: seconds</li>
</ul>


<h2>Thrust Hover Value (MOT_THST_HOVER)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Motor thrust needed to hover expressed as a number from 0 to 1</p>
<ul>
<li>Range: 0.2 0.8</li>
</ul>


<h2>Hover Value Learning (MOT_HOVER_LEARN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Enable/Disable automatic learning of hover throttle</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td> 1</td><td>Learn</td></tr>
<tr><td> 2</td><td>LearnAndSave</td></tr>
</table>
</ul>


<h2>Motor PWM output disabled when disarmed (MOT_SAFE_DISARM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Disables motor PWM output when disarmed</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>PWM enabled while disarmed</td></tr>
<tr><td> 1</td><td>PWM disabled while disarmed</td></tr>
</table>
</ul>


<h2>Yaw Servo Max Lean Angle (MOT_YAW_SV_ANGLE)</h2>

<p>Yaw servo's maximum lean angle</p>
<ul>
<li>Range: 5 80</li>
<li>Increment: 1</li>
<li>Units: degrees</li>
</ul>


<h2>Spool up time (MOT_SPOOL_TIME)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Time in seconds to spool up the motors from zero to min throttle. </p>
<ul>
<li>Range: 0 2</li>
<li>Increment: 0.1</li>
<li>Units: seconds</li>
</ul>


<h2>Motor boost scale (MOT_BOOST_SCALE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is a scaling factor for vehicles with a vertical booster motor used for extra lift. It is used with electric multicopters that have an internal combusion booster motor for longer endurance. The output to the BoostThrottle servo function is set to the current motor thottle times this scaling factor. A higher scaling factor will put more of the load on the booster motor. A value of 1 will set the BoostThrottle equal to the main throttle.</p>
<ul>
<li>Range: 0 5</li>
<li>Increment: 0.1</li>
</ul>


<h2>Battery compensation index (MOT_BAT_IDX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Which battery monitor should be used for doing compensation</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>First battery</td></tr>
<tr><td> 1</td><td>Second battery</td></tr>
</table>
</ul>


<h1>NTF_ Parameters</h1>


<h2>LED Brightness (NTF_LED_BRIGHT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Select the RGB LED brightness level. When USB is connected brightness will never be higher than low regardless of the setting.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Off</td></tr>
<tr><td>1</td><td>Low</td></tr>
<tr><td>2</td><td>Medium</td></tr>
<tr><td>3</td><td>High</td></tr>
</table>
</ul>


<h2>Buzzer enable (NTF_BUZZ_ENABLE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Enable or disable the buzzer. Only for Linux and PX4 based boards.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disable</td></tr>
<tr><td>1</td><td>Enable</td></tr>
</table>
</ul>


<h2>Setup for MAVLink LED override (NTF_LED_OVERRIDE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets up the board RGB LED for override by MAVLink. Normal notify LED control is disabled</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disable</td></tr>
<tr><td>1</td><td>Enable</td></tr>
</table>
</ul>


<h2>Type of on-board I2C display (NTF_DISPLAY_TYPE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets up the type of on-board I2C display. Disabled by default.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disable</td></tr>
<tr><td>1</td><td>ssd1306</td></tr>
<tr><td>2</td><td>sh1106</td></tr>
</table>
</ul>


<h2>OreoLED Theme (NTF_OREO_THEME)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Enable/Disable Solo Oreo LED driver, 0 to disable, 1 for Aircraft theme, 2 for Rover theme</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Aircraft</td></tr>
<tr><td>2</td><td>Rover</td></tr>
</table>
</ul>


<h2>Buzzer pin (NTF_BUZZ_PIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Enables to connect active buzzer to arbitrary pin. Requires 3-pin buzzer or additional MOSFET!</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
</table>
</ul>


<h2>LED Driver Types (NTF_LED_TYPES)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Controls what types of LEDs will be enabled</p>
<ul>
<li>Bitmask: 0:Build in LED, 1:Internal ToshibaLED, 2:External ToshibaLED, 3:External PCA9685, 4:Oreo LED, 5:UAVCAN, 6:NCP5623 External, 7:NCP5623 Internal</li>
</ul>


<h1>OSD Parameters</h1>


<h2>OSD type (OSD_TYPE)</h2>

<p>OSD type</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>MAX7456</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Screen switch transmitter channel (OSD_CHAN)</h2>

<p>This sets the channel used to switch different OSD screens.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disable</td></tr>
<tr><td>5</td><td>Chan5</td></tr>
<tr><td>6</td><td>Chan6</td></tr>
<tr><td>7</td><td>Chan7</td></tr>
<tr><td>8</td><td>Chan8</td></tr>
<tr><td>9</td><td>Chan9</td></tr>
<tr><td>10</td><td>Chan10</td></tr>
<tr><td>11</td><td>Chan11</td></tr>
<tr><td>12</td><td>Chan12</td></tr>
<tr><td>13</td><td>Chan13</td></tr>
<tr><td>14</td><td>Chan14</td></tr>
<tr><td>15</td><td>Chan15</td></tr>
<tr><td>16</td><td>Chan16</td></tr>
</table>
</ul>


<h2>OSD Options (OSD_OPTIONS)</h2>

<p>This sets options that change the display</p>
<ul>
<li>Bitmask: 0:UseDecimalPack, 1:InvertedWindPointer, 2:InvertedAHRoll</li>
</ul>


<h2>OSD Font (OSD_FONT)</h2>

<p>This sets which OSD font to use. It is an integer from 0 to the number of fonts available</p>
<ul>
<li>RebootRequired: True</li>
</ul>


<h2>OSD vertical offset (OSD_V_OFFSET)</h2>

<p>Sets vertical offset of the osd inside image</p>
<ul>
<li>Range: 0 31</li>
<li>RebootRequired: True</li>
</ul>


<h2>OSD horizontal offset (OSD_H_OFFSET)</h2>

<p>Sets horizontal offset of the osd inside image</p>
<ul>
<li>Range: 0 63</li>
<li>RebootRequired: True</li>
</ul>


<h2>RSSI warn level (in %) (OSD_W_RSSI)</h2>

<p>Set level at which RSSI item will flash</p>
<ul>
<li>Range: 0 99</li>
</ul>


<h2>NSAT warn level (OSD_W_NSAT)</h2>

<p>Set level at which NSAT item will flash</p>
<ul>
<li>Range: 1 30</li>
</ul>


<h2>BAT_VOLT warn level (OSD_W_BATVOLT)</h2>

<p>Set level at which BAT_VOLT item will flash</p>
<ul>
<li>Range: 0 100</li>
</ul>


<h2>Display Units (OSD_UNITS)</h2>

<p>Sets the units to use in displaying items</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Metric</td></tr>
<tr><td>1</td><td>Imperial</td></tr>
<tr><td>2</td><td>SI</td></tr>
<tr><td>3</td><td>Aviation</td></tr>
</table>
</ul>


<h2>Message display duration in seconds (OSD_MSG_TIME)</h2>

<p>Sets message duration seconds</p>
<ul>
<li>Range: 1 20</li>
</ul>


<h1>OSD1_ Parameters</h1>


<h2>Enable screen (OSD1_ENABLE)</h2>

<p>Enable this screen</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Transmitter switch screen minimum pwm (OSD1_CHAN_MIN)</h2>

<p>This sets the PWM lower limit for this screen</p>
<ul>
<li>Range: 900 2100</li>
</ul>


<h2>Transmitter switch screen maximum pwm (OSD1_CHAN_MAX)</h2>

<p>This sets the PWM upper limit for this screen</p>
<ul>
<li>Range: 900 2100</li>
</ul>


<h1>OSD1_ALTITUDE Parameters</h1>


<h2>Enable (OSD1_ALTITUDE_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD1_ALTITUDE_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD1_ALTITUDE_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD1_BATUSED Parameters</h1>


<h2>Enable (OSD1_BATUSED_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD1_BATUSED_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD1_BATUSED_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD1_BATVOLT Parameters</h1>


<h2>Enable (OSD1_BATVOLT_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD1_BATVOLT_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD1_BATVOLT_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD1_BLHAMPS Parameters</h1>


<h2>Enable (OSD1_BLHAMPS_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD1_BLHAMPS_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD1_BLHAMPS_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD1_BLHRPM Parameters</h1>


<h2>Enable (OSD1_BLHRPM_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD1_BLHRPM_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD1_BLHRPM_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD1_BLHTEMP Parameters</h1>


<h2>Enable (OSD1_BLHTEMP_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD1_BLHTEMP_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD1_BLHTEMP_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD1_CURRENT Parameters</h1>


<h2>Enable (OSD1_CURRENT_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD1_CURRENT_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD1_CURRENT_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD1_FLTMODE Parameters</h1>


<h2>Enable (OSD1_FLTMODE_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD1_FLTMODE_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD1_FLTMODE_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD1_GPSLAT Parameters</h1>


<h2>Enable (OSD1_GPSLAT_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD1_GPSLAT_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD1_GPSLAT_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD1_GPSLONG Parameters</h1>


<h2>Enable (OSD1_GPSLONG_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD1_GPSLONG_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD1_GPSLONG_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD1_GSPEED Parameters</h1>


<h2>Enable (OSD1_GSPEED_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD1_GSPEED_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD1_GSPEED_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD1_HOME Parameters</h1>


<h2>Enable (OSD1_HOME_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD1_HOME_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD1_HOME_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD1_HORIZON Parameters</h1>


<h2>Enable (OSD1_HORIZON_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD1_HORIZON_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD1_HORIZON_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD1_MESSAGE Parameters</h1>


<h2>Enable (OSD1_MESSAGE_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD1_MESSAGE_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD1_MESSAGE_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD1_PITCH Parameters</h1>


<h2>Enable (OSD1_PITCH_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD1_PITCH_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD1_PITCH_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD1_ROLL Parameters</h1>


<h2>Enable (OSD1_ROLL_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD1_ROLL_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD1_ROLL_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD1_RSSI Parameters</h1>


<h2>Enable (OSD1_RSSI_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD1_RSSI_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD1_RSSI_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD1_SATS Parameters</h1>


<h2>Enable (OSD1_SATS_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD1_SATS_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD1_SATS_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD2_ Parameters</h1>


<h2>Enable screen (OSD2_ENABLE)</h2>

<p>Enable this screen</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Transmitter switch screen minimum pwm (OSD2_CHAN_MIN)</h2>

<p>This sets the PWM lower limit for this screen</p>
<ul>
<li>Range: 900 2100</li>
</ul>


<h2>Transmitter switch screen maximum pwm (OSD2_CHAN_MAX)</h2>

<p>This sets the PWM upper limit for this screen</p>
<ul>
<li>Range: 900 2100</li>
</ul>


<h1>OSD2_ALTITUDE Parameters</h1>


<h2>Enable (OSD2_ALTITUDE_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD2_ALTITUDE_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD2_ALTITUDE_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD2_BATUSED Parameters</h1>


<h2>Enable (OSD2_BATUSED_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD2_BATUSED_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD2_BATUSED_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD2_BATVOLT Parameters</h1>


<h2>Enable (OSD2_BATVOLT_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD2_BATVOLT_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD2_BATVOLT_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD2_BLHAMPS Parameters</h1>


<h2>Enable (OSD2_BLHAMPS_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD2_BLHAMPS_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD2_BLHAMPS_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD2_BLHRPM Parameters</h1>


<h2>Enable (OSD2_BLHRPM_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD2_BLHRPM_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD2_BLHRPM_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD2_BLHTEMP Parameters</h1>


<h2>Enable (OSD2_BLHTEMP_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD2_BLHTEMP_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD2_BLHTEMP_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD2_CURRENT Parameters</h1>


<h2>Enable (OSD2_CURRENT_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD2_CURRENT_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD2_CURRENT_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD2_FLTMODE Parameters</h1>


<h2>Enable (OSD2_FLTMODE_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD2_FLTMODE_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD2_FLTMODE_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD2_GPSLAT Parameters</h1>


<h2>Enable (OSD2_GPSLAT_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD2_GPSLAT_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD2_GPSLAT_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD2_GPSLONG Parameters</h1>


<h2>Enable (OSD2_GPSLONG_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD2_GPSLONG_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD2_GPSLONG_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD2_GSPEED Parameters</h1>


<h2>Enable (OSD2_GSPEED_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD2_GSPEED_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD2_GSPEED_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD2_HOME Parameters</h1>


<h2>Enable (OSD2_HOME_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD2_HOME_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD2_HOME_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD2_HORIZON Parameters</h1>


<h2>Enable (OSD2_HORIZON_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD2_HORIZON_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD2_HORIZON_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD2_MESSAGE Parameters</h1>


<h2>Enable (OSD2_MESSAGE_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD2_MESSAGE_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD2_MESSAGE_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD2_PITCH Parameters</h1>


<h2>Enable (OSD2_PITCH_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD2_PITCH_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD2_PITCH_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD2_ROLL Parameters</h1>


<h2>Enable (OSD2_ROLL_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD2_ROLL_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD2_ROLL_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD2_RSSI Parameters</h1>


<h2>Enable (OSD2_RSSI_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD2_RSSI_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD2_RSSI_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD2_SATS Parameters</h1>


<h2>Enable (OSD2_SATS_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD2_SATS_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD2_SATS_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD3_ Parameters</h1>


<h2>Enable screen (OSD3_ENABLE)</h2>

<p>Enable this screen</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Transmitter switch screen minimum pwm (OSD3_CHAN_MIN)</h2>

<p>This sets the PWM lower limit for this screen</p>
<ul>
<li>Range: 900 2100</li>
</ul>


<h2>Transmitter switch screen maximum pwm (OSD3_CHAN_MAX)</h2>

<p>This sets the PWM upper limit for this screen</p>
<ul>
<li>Range: 900 2100</li>
</ul>


<h1>OSD3_ALTITUDE Parameters</h1>


<h2>Enable (OSD3_ALTITUDE_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD3_ALTITUDE_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD3_ALTITUDE_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD3_BATUSED Parameters</h1>


<h2>Enable (OSD3_BATUSED_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD3_BATUSED_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD3_BATUSED_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD3_BATVOLT Parameters</h1>


<h2>Enable (OSD3_BATVOLT_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD3_BATVOLT_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD3_BATVOLT_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD3_BLHAMPS Parameters</h1>


<h2>Enable (OSD3_BLHAMPS_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD3_BLHAMPS_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD3_BLHAMPS_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD3_BLHRPM Parameters</h1>


<h2>Enable (OSD3_BLHRPM_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD3_BLHRPM_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD3_BLHRPM_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD3_BLHTEMP Parameters</h1>


<h2>Enable (OSD3_BLHTEMP_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD3_BLHTEMP_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD3_BLHTEMP_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD3_CURRENT Parameters</h1>


<h2>Enable (OSD3_CURRENT_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD3_CURRENT_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD3_CURRENT_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD3_FLTMODE Parameters</h1>


<h2>Enable (OSD3_FLTMODE_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD3_FLTMODE_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD3_FLTMODE_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD3_GPSLAT Parameters</h1>


<h2>Enable (OSD3_GPSLAT_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD3_GPSLAT_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD3_GPSLAT_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD3_GPSLONG Parameters</h1>


<h2>Enable (OSD3_GPSLONG_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD3_GPSLONG_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD3_GPSLONG_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD3_GSPEED Parameters</h1>


<h2>Enable (OSD3_GSPEED_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD3_GSPEED_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD3_GSPEED_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD3_HOME Parameters</h1>


<h2>Enable (OSD3_HOME_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD3_HOME_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD3_HOME_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD3_HORIZON Parameters</h1>


<h2>Enable (OSD3_HORIZON_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD3_HORIZON_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD3_HORIZON_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD3_MESSAGE Parameters</h1>


<h2>Enable (OSD3_MESSAGE_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD3_MESSAGE_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD3_MESSAGE_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD3_PITCH Parameters</h1>


<h2>Enable (OSD3_PITCH_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD3_PITCH_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD3_PITCH_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD3_ROLL Parameters</h1>


<h2>Enable (OSD3_ROLL_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD3_ROLL_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD3_ROLL_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD3_RSSI Parameters</h1>


<h2>Enable (OSD3_RSSI_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD3_RSSI_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD3_RSSI_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD3_SATS Parameters</h1>


<h2>Enable (OSD3_SATS_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD3_SATS_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD3_SATS_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD4_ Parameters</h1>


<h2>Enable screen (OSD4_ENABLE)</h2>

<p>Enable this screen</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Transmitter switch screen minimum pwm (OSD4_CHAN_MIN)</h2>

<p>This sets the PWM lower limit for this screen</p>
<ul>
<li>Range: 900 2100</li>
</ul>


<h2>Transmitter switch screen maximum pwm (OSD4_CHAN_MAX)</h2>

<p>This sets the PWM upper limit for this screen</p>
<ul>
<li>Range: 900 2100</li>
</ul>


<h1>OSD4_ALTITUDE Parameters</h1>


<h2>Enable (OSD4_ALTITUDE_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD4_ALTITUDE_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD4_ALTITUDE_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD4_BATUSED Parameters</h1>


<h2>Enable (OSD4_BATUSED_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD4_BATUSED_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD4_BATUSED_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD4_BATVOLT Parameters</h1>


<h2>Enable (OSD4_BATVOLT_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD4_BATVOLT_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD4_BATVOLT_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD4_BLHAMPS Parameters</h1>


<h2>Enable (OSD4_BLHAMPS_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD4_BLHAMPS_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD4_BLHAMPS_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD4_BLHRPM Parameters</h1>


<h2>Enable (OSD4_BLHRPM_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD4_BLHRPM_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD4_BLHRPM_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD4_BLHTEMP Parameters</h1>


<h2>Enable (OSD4_BLHTEMP_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD4_BLHTEMP_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD4_BLHTEMP_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD4_CURRENT Parameters</h1>


<h2>Enable (OSD4_CURRENT_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD4_CURRENT_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD4_CURRENT_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD4_FLTMODE Parameters</h1>


<h2>Enable (OSD4_FLTMODE_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD4_FLTMODE_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD4_FLTMODE_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD4_GPSLAT Parameters</h1>


<h2>Enable (OSD4_GPSLAT_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD4_GPSLAT_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD4_GPSLAT_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD4_GPSLONG Parameters</h1>


<h2>Enable (OSD4_GPSLONG_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD4_GPSLONG_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD4_GPSLONG_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD4_GSPEED Parameters</h1>


<h2>Enable (OSD4_GSPEED_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD4_GSPEED_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD4_GSPEED_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD4_HOME Parameters</h1>


<h2>Enable (OSD4_HOME_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD4_HOME_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD4_HOME_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD4_HORIZON Parameters</h1>


<h2>Enable (OSD4_HORIZON_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD4_HORIZON_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD4_HORIZON_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD4_MESSAGE Parameters</h1>


<h2>Enable (OSD4_MESSAGE_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD4_MESSAGE_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD4_MESSAGE_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD4_PITCH Parameters</h1>


<h2>Enable (OSD4_PITCH_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD4_PITCH_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD4_PITCH_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD4_ROLL Parameters</h1>


<h2>Enable (OSD4_ROLL_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD4_ROLL_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD4_ROLL_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD4_RSSI Parameters</h1>


<h2>Enable (OSD4_RSSI_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD4_RSSI_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD4_RSSI_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>OSD4_SATS Parameters</h1>


<h2>Enable (OSD4_SATS_EN)</h2>

<p>Enable setting</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>X position (OSD4_SATS_X)</h2>

<p>Horizontal position on screen</p>
<ul>
<li>Range: 0 29</li>
</ul>


<h2>Y position (OSD4_SATS_Y)</h2>

<p>Vertical position on screen</p>
<ul>
<li>Range: 0 15</li>
</ul>


<h1>PLND_ Parameters</h1>


<h2>Precision Land enabled/disabled and behaviour (PLND_ENABLED)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Precision Land enabled/disabled and behaviour</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td> 1</td><td>Enabled Always Land</td></tr>
<tr><td> 2</td><td>Enabled Strict</td></tr>
</table>
</ul>


<h2>Precision Land Type (PLND_TYPE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Precision Land Type</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td> 1</td><td>CompanionComputer</td></tr>
<tr><td> 2</td><td>IRLock</td></tr>
<tr><td> 3</td><td>SITL_Gazebo</td></tr>
<tr><td> 4</td><td>SITL</td></tr>
</table>
</ul>


<h2>Sensor yaw alignment (PLND_YAW_ALIGN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Yaw angle from body x-axis to sensor x-axis.</p>
<ul>
<li>Range: 0 360</li>
<li>Increment: 1</li>
<li>Units: centidegrees</li>
</ul>


<h2>Land offset forward (PLND_LAND_OFS_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Desired landing position of the camera forward of the target in vehicle body frame</p>
<ul>
<li>Range: -20 20</li>
<li>Increment: 1</li>
<li>Units: centimeters</li>
</ul>


<h2>Land offset right (PLND_LAND_OFS_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>desired landing position of the camera right of the target in vehicle body frame</p>
<ul>
<li>Range: -20 20</li>
<li>Increment: 1</li>
<li>Units: centimeters</li>
</ul>


<h2>Precision Land Estimator Type (PLND_EST_TYPE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Specifies the estimation method to be used</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>RawSensor</td></tr>
<tr><td> 1</td><td>KalmanFilter</td></tr>
</table>
</ul>


<h2>Kalman Filter Accelerometer Noise (PLND_ACC_P_NSE)</h2>

<p>Kalman Filter Accelerometer Noise, higher values weight the input from the camera more, accels less</p>
<ul>
<li>Range: 0.5 5</li>
</ul>


<h2>Camera X position offset (PLND_CAM_POS_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>X position of the camera in body frame. Positive X is forward of the origin.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Camera Y position offset (PLND_CAM_POS_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Y position of the camera in body frame. Positive Y is to the right of the origin.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Camera Z position offset (PLND_CAM_POS_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Z position of the camera in body frame. Positive Z is down from the origin.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Sensor Bus (PLND_BUS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Precland sensor bus for I2C sensors.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>DefaultBus</td></tr>
<tr><td>0</td><td>InternalI2C</td></tr>
<tr><td>1</td><td>ExternalI2C</td></tr>
</table>
</ul>


<h1>PRX Parameters</h1>


<h2>Proximity type (PRX_TYPE)</h2>

<p>What type of proximity sensor is connected</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>LightWareSF40C</td></tr>
<tr><td>2</td><td>MAVLink</td></tr>
<tr><td>3</td><td>TeraRangerTower</td></tr>
<tr><td>4</td><td>RangeFinder</td></tr>
<tr><td>5</td><td>RPLidarA2</td></tr>
<tr><td>6</td><td>TeraRangerTowerEvo</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Proximity sensor orientation (PRX_ORIENT)</h2>

<p>Proximity sensor orientation</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Default</td></tr>
<tr><td>1</td><td>Upside Down</td></tr>
</table>
</ul>


<h2>Proximity sensor yaw correction (PRX_YAW_CORR)</h2>

<p>Proximity sensor yaw correction</p>
<ul>
<li>Range: -180 180</li>
<li>Units: degrees</li>
</ul>


<h2>Proximity sensor ignore angle 1 (PRX_IGN_ANG1)</h2>

<p>Proximity sensor ignore angle 1</p>
<ul>
<li>Range: 0 360</li>
<li>Units: degrees</li>
</ul>


<h2>Proximity sensor ignore width 1 (PRX_IGN_WID1)</h2>

<p>Proximity sensor ignore width 1</p>
<ul>
<li>Range: 0 45</li>
<li>Units: degrees</li>
</ul>


<h2>Proximity sensor ignore angle 2 (PRX_IGN_ANG2)</h2>

<p>Proximity sensor ignore angle 2</p>
<ul>
<li>Range: 0 360</li>
<li>Units: degrees</li>
</ul>


<h2>Proximity sensor ignore width 2 (PRX_IGN_WID2)</h2>

<p>Proximity sensor ignore width 2</p>
<ul>
<li>Range: 0 45</li>
<li>Units: degrees</li>
</ul>


<h2>Proximity sensor ignore angle 3 (PRX_IGN_ANG3)</h2>

<p>Proximity sensor ignore angle 3</p>
<ul>
<li>Range: 0 360</li>
<li>Units: degrees</li>
</ul>


<h2>Proximity sensor ignore width 3 (PRX_IGN_WID3)</h2>

<p>Proximity sensor ignore width 3</p>
<ul>
<li>Range: 0 45</li>
<li>Units: degrees</li>
</ul>


<h2>Proximity sensor ignore angle 4 (PRX_IGN_ANG4)</h2>

<p>Proximity sensor ignore angle 4</p>
<ul>
<li>Range: 0 360</li>
<li>Units: degrees</li>
</ul>


<h2>Proximity sensor ignore width 4 (PRX_IGN_WID4)</h2>

<p>Proximity sensor ignore width 4</p>
<ul>
<li>Range: 0 45</li>
<li>Units: degrees</li>
</ul>


<h2>Proximity sensor ignore angle 5 (PRX_IGN_ANG5)</h2>

<p>Proximity sensor ignore angle 5</p>
<ul>
<li>Range: 0 360</li>
<li>Units: degrees</li>
</ul>


<h2>Proximity sensor ignore width 5 (PRX_IGN_WID5)</h2>

<p>Proximity sensor ignore width 5</p>
<ul>
<li>Range: 0 45</li>
<li>Units: degrees</li>
</ul>


<h2>Proximity sensor ignore angle 6 (PRX_IGN_ANG6)</h2>

<p>Proximity sensor ignore angle 6</p>
<ul>
<li>Range: 0 360</li>
<li>Units: degrees</li>
</ul>


<h2>Proximity sensor ignore width 6 (PRX_IGN_WID6)</h2>

<p>Proximity sensor ignore width 6</p>
<ul>
<li>Range: 0 45</li>
<li>Units: degrees</li>
</ul>


<h2>Second Proximity type (PRX2_TYPE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>What type of proximity sensor is connected</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>LightWareSF40C</td></tr>
<tr><td>2</td><td>MAVLink</td></tr>
<tr><td>3</td><td>TeraRangerTower</td></tr>
<tr><td>4</td><td>RangeFinder</td></tr>
<tr><td>5</td><td>RPLidarA2</td></tr>
<tr><td>6</td><td>TeraRangerTowerEvo</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Second Proximity sensor orientation (PRX2_ORIENT)</h2>

<p>Second Proximity sensor orientation</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Default</td></tr>
<tr><td>1</td><td>Upside Down</td></tr>
</table>
</ul>


<h2>Second Proximity sensor yaw correction (PRX2_YAW_CORR)</h2>

<p>Second Proximity sensor yaw correction</p>
<ul>
<li>Range: -180 180</li>
<li>Units: degrees</li>
</ul>


<h1>PSC Parameters</h1>


<h2>XY Acceleration filter cutoff frequency (PSC_ACC_XY_FILT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Lower values will slow the response of the navigation controller and reduce twitchiness</p>
<ul>
<li>Range: 0.5 5</li>
<li>Increment: 0.1</li>
<li>Units: hertz</li>
</ul>


<h2>Position (vertical) controller P gain (PSC_POSZ_P)</h2>

<p>Position (vertical) controller P gain.  Converts the difference between the desired altitude and actual altitude into a climb or descent rate which is passed to the throttle rate controller</p>
<ul>
<li>Range: 1.000 3.000</li>
</ul>


<h2>Velocity (vertical) controller P gain (PSC_VELZ_P)</h2>

<p>Velocity (vertical) controller P gain.  Converts the difference between desired vertical speed and actual speed into a desired acceleration that is passed to the throttle acceleration controller</p>
<ul>
<li>Range: 1.000 8.000</li>
</ul>


<h2>Acceleration (vertical) controller P gain (PSC_ACCZ_P)</h2>

<p>Acceleration (vertical) controller P gain.  Converts the difference between desired vertical acceleration and actual acceleration into a motor output</p>
<ul>
<li>Range: 0.500 1.500</li>
<li>Increment: 0.05</li>
</ul>


<h2>Acceleration (vertical) controller I gain (PSC_ACCZ_I)</h2>

<p>Acceleration (vertical) controller I gain.  Corrects long-term difference in desired vertical acceleration and actual acceleration</p>
<ul>
<li>Range: 0.000 3.000</li>
</ul>


<h2>Acceleration (vertical) controller I gain maximum (PSC_ACCZ_IMAX)</h2>

<p>Acceleration (vertical) controller I gain maximum.  Constrains the maximum pwm that the I term will generate</p>
<ul>
<li>Range: 0 1000</li>
<li>Units: decipercent</li>
</ul>


<h2>Acceleration (vertical) controller D gain (PSC_ACCZ_D)</h2>

<p>Acceleration (vertical) controller D gain.  Compensates for short-term change in desired vertical acceleration vs actual acceleration</p>
<ul>
<li>Range: 0.000 0.400</li>
</ul>


<h2>Acceleration (vertical) controller filter (PSC_ACCZ_FILT)</h2>

<p>Filter applied to acceleration to reduce noise.  Lower values reduce noise but add delay.</p>
<ul>
<li>Range: 1.000 100.000</li>
<li>Units: hertz</li>
</ul>


<h2>Position (horizonal) controller P gain (PSC_POSXY_P)</h2>

<p>Position controller P gain.  Converts the distance (in the latitude direction) to the target location into a desired speed which is then passed to the loiter latitude rate controller</p>
<ul>
<li>Range: 0.500 2.000</li>
</ul>


<h2>Velocity (horizontal) P gain (PSC_VELXY_P)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Velocity (horizontal) P gain.  Converts the difference between desired velocity to a target acceleration</p>
<ul>
<li>Range: 0.1 6.0</li>
<li>Increment: 0.1</li>
</ul>


<h2>Velocity (horizontal) I gain (PSC_VELXY_I)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Velocity (horizontal) I gain.  Corrects long-term difference in desired velocity to a target acceleration</p>
<ul>
<li>Range: 0.02 1.00</li>
<li>Increment: 0.01</li>
</ul>


<h2>Velocity (horizontal) D gain (PSC_VELXY_D)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Velocity (horizontal) D gain.  Corrects short-term changes in velocity</p>
<ul>
<li>Range: 0.00 1.00</li>
<li>Increment: 0.001</li>
</ul>


<h2>Velocity (horizontal) integrator maximum (PSC_VELXY_IMAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Velocity (horizontal) integrator maximum.  Constrains the target acceleration that the I gain will output</p>
<ul>
<li>Range: 0 4500</li>
<li>Increment: 10</li>
<li>Units: centimeters per square second</li>
</ul>


<h2>Velocity (horizontal) input filter (PSC_VELXY_FILT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Velocity (horizontal) input filter.  This filter (in hz) is applied to the input for P and I terms</p>
<ul>
<li>Range: 0 100</li>
<li>Units: hertz</li>
</ul>


<h2>Velocity (horizontal) input filter (PSC_VELXY_D_FILT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Velocity (horizontal) input filter.  This filter (in hz) is applied to the input for P and I terms</p>
<ul>
<li>Range: 0 100</li>
<li>Units: hertz</li>
</ul>


<h2>Position Control Angle Max (PSC_ANGLE_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Maximum lean angle autopilot can request.  Set to zero to use ANGLE_MAX parameter value</p>
<ul>
<li>Range: 0 45</li>
<li>Increment: 1</li>
<li>Units: degrees</li>
</ul>


<h1>RALLY_ Parameters</h1>


<h2>Rally Total (RALLY_TOTAL)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Number of rally points currently loaded</p>
<ul>
</ul>


<h2>Rally Limit (RALLY_LIMIT_KM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Maximum distance to rally point. If the closest rally point is more than this number of kilometers from the current position and the home location is closer than any of the rally points from the current position then do RTL to home rather than to the closest rally point. This prevents a leftover rally point from a different airfield being used accidentally. If this is set to 0 then the closest rally point is always used.</p>
<ul>
<li>Increment: 0.1</li>
<li>Units: kilometers</li>
</ul>


<h2>Rally Include Home (RALLY_INCL_HOME)</h2>

<p>Controls if Home is included as a Rally point (i.e. as a safe landing place) for RTL</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>DoNotIncludeHome</td></tr>
<tr><td>1</td><td>IncludeHome</td></tr>
</table>
</ul>


<h1>RC Parameters</h1>


<h2>RC override timeout (RC_OVERRIDE_TIME)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Timeout after which RC overrides will no longer be used, and RC input will resume, 0 will disable RC overrides, -1 will never timeout, and continue using overrides until they are disabled</p>
<ul>
<li>Range: 0.0 120.0</li>
<li>Units: seconds</li>
</ul>


<h1>RC10_ Parameters</h1>


<h2>RC min PWM (RC10_MIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC trim PWM (RC10_TRIM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC trim (neutral) PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC max PWM (RC10_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC reversed (RC10_REVERSED)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Reverse channel input. Set to 0 for normal operation. Set to 1 to reverse this input channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>RC dead-zone (RC10_DZ)</h2><em>Note: This parameter is for advanced users</em><br>

<p>PWM dead zone in microseconds around trim or bottom</p>
<ul>
<li>Range: 0 200</li>
<li>Units: PWM in microseconds</li>
</ul>


<h1>RC11_ Parameters</h1>


<h2>RC min PWM (RC11_MIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC trim PWM (RC11_TRIM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC trim (neutral) PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC max PWM (RC11_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC reversed (RC11_REVERSED)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Reverse channel input. Set to 0 for normal operation. Set to 1 to reverse this input channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>RC dead-zone (RC11_DZ)</h2><em>Note: This parameter is for advanced users</em><br>

<p>PWM dead zone in microseconds around trim or bottom</p>
<ul>
<li>Range: 0 200</li>
<li>Units: PWM in microseconds</li>
</ul>


<h1>RC12_ Parameters</h1>


<h2>RC min PWM (RC12_MIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC trim PWM (RC12_TRIM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC trim (neutral) PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC max PWM (RC12_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC reversed (RC12_REVERSED)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Reverse channel input. Set to 0 for normal operation. Set to 1 to reverse this input channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>RC dead-zone (RC12_DZ)</h2><em>Note: This parameter is for advanced users</em><br>

<p>PWM dead zone in microseconds around trim or bottom</p>
<ul>
<li>Range: 0 200</li>
<li>Units: PWM in microseconds</li>
</ul>


<h1>RC13_ Parameters</h1>


<h2>RC min PWM (RC13_MIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC trim PWM (RC13_TRIM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC trim (neutral) PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC max PWM (RC13_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC reversed (RC13_REVERSED)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Reverse channel input. Set to 0 for normal operation. Set to 1 to reverse this input channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>RC dead-zone (RC13_DZ)</h2><em>Note: This parameter is for advanced users</em><br>

<p>PWM dead zone in microseconds around trim or bottom</p>
<ul>
<li>Range: 0 200</li>
<li>Units: PWM in microseconds</li>
</ul>


<h1>RC14_ Parameters</h1>


<h2>RC min PWM (RC14_MIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC trim PWM (RC14_TRIM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC trim (neutral) PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC max PWM (RC14_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC reversed (RC14_REVERSED)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Reverse channel input. Set to 0 for normal operation. Set to 1 to reverse this input channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>RC dead-zone (RC14_DZ)</h2><em>Note: This parameter is for advanced users</em><br>

<p>PWM dead zone in microseconds around trim or bottom</p>
<ul>
<li>Range: 0 200</li>
<li>Units: PWM in microseconds</li>
</ul>


<h1>RC15_ Parameters</h1>


<h2>RC min PWM (RC15_MIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC trim PWM (RC15_TRIM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC trim (neutral) PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC max PWM (RC15_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC reversed (RC15_REVERSED)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Reverse channel input. Set to 0 for normal operation. Set to 1 to reverse this input channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>RC dead-zone (RC15_DZ)</h2><em>Note: This parameter is for advanced users</em><br>

<p>PWM dead zone in microseconds around trim or bottom</p>
<ul>
<li>Range: 0 200</li>
<li>Units: PWM in microseconds</li>
</ul>


<h1>RC16_ Parameters</h1>


<h2>RC min PWM (RC16_MIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC trim PWM (RC16_TRIM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC trim (neutral) PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC max PWM (RC16_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC reversed (RC16_REVERSED)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Reverse channel input. Set to 0 for normal operation. Set to 1 to reverse this input channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>RC dead-zone (RC16_DZ)</h2><em>Note: This parameter is for advanced users</em><br>

<p>PWM dead zone in microseconds around trim or bottom</p>
<ul>
<li>Range: 0 200</li>
<li>Units: PWM in microseconds</li>
</ul>


<h1>RC1_ Parameters</h1>


<h2>RC min PWM (RC1_MIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC trim PWM (RC1_TRIM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC trim (neutral) PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC max PWM (RC1_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC reversed (RC1_REVERSED)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Reverse channel input. Set to 0 for normal operation. Set to 1 to reverse this input channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>RC dead-zone (RC1_DZ)</h2><em>Note: This parameter is for advanced users</em><br>

<p>PWM dead zone in microseconds around trim or bottom</p>
<ul>
<li>Range: 0 200</li>
<li>Units: PWM in microseconds</li>
</ul>


<h1>RC2_ Parameters</h1>


<h2>RC min PWM (RC2_MIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC trim PWM (RC2_TRIM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC trim (neutral) PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC max PWM (RC2_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC reversed (RC2_REVERSED)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Reverse channel input. Set to 0 for normal operation. Set to 1 to reverse this input channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>RC dead-zone (RC2_DZ)</h2><em>Note: This parameter is for advanced users</em><br>

<p>PWM dead zone in microseconds around trim or bottom</p>
<ul>
<li>Range: 0 200</li>
<li>Units: PWM in microseconds</li>
</ul>


<h1>RC3_ Parameters</h1>


<h2>RC min PWM (RC3_MIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC trim PWM (RC3_TRIM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC trim (neutral) PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC max PWM (RC3_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC reversed (RC3_REVERSED)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Reverse channel input. Set to 0 for normal operation. Set to 1 to reverse this input channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>RC dead-zone (RC3_DZ)</h2><em>Note: This parameter is for advanced users</em><br>

<p>PWM dead zone in microseconds around trim or bottom</p>
<ul>
<li>Range: 0 200</li>
<li>Units: PWM in microseconds</li>
</ul>


<h1>RC4_ Parameters</h1>


<h2>RC min PWM (RC4_MIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC trim PWM (RC4_TRIM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC trim (neutral) PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC max PWM (RC4_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC reversed (RC4_REVERSED)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Reverse channel input. Set to 0 for normal operation. Set to 1 to reverse this input channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>RC dead-zone (RC4_DZ)</h2><em>Note: This parameter is for advanced users</em><br>

<p>PWM dead zone in microseconds around trim or bottom</p>
<ul>
<li>Range: 0 200</li>
<li>Units: PWM in microseconds</li>
</ul>


<h1>RC5_ Parameters</h1>


<h2>RC min PWM (RC5_MIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC trim PWM (RC5_TRIM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC trim (neutral) PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC max PWM (RC5_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC reversed (RC5_REVERSED)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Reverse channel input. Set to 0 for normal operation. Set to 1 to reverse this input channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>RC dead-zone (RC5_DZ)</h2><em>Note: This parameter is for advanced users</em><br>

<p>PWM dead zone in microseconds around trim or bottom</p>
<ul>
<li>Range: 0 200</li>
<li>Units: PWM in microseconds</li>
</ul>


<h1>RC6_ Parameters</h1>


<h2>RC min PWM (RC6_MIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC trim PWM (RC6_TRIM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC trim (neutral) PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC max PWM (RC6_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC reversed (RC6_REVERSED)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Reverse channel input. Set to 0 for normal operation. Set to 1 to reverse this input channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>RC dead-zone (RC6_DZ)</h2><em>Note: This parameter is for advanced users</em><br>

<p>PWM dead zone in microseconds around trim or bottom</p>
<ul>
<li>Range: 0 200</li>
<li>Units: PWM in microseconds</li>
</ul>


<h1>RC7_ Parameters</h1>


<h2>RC min PWM (RC7_MIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC trim PWM (RC7_TRIM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC trim (neutral) PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC max PWM (RC7_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC reversed (RC7_REVERSED)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Reverse channel input. Set to 0 for normal operation. Set to 1 to reverse this input channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>RC dead-zone (RC7_DZ)</h2><em>Note: This parameter is for advanced users</em><br>

<p>PWM dead zone in microseconds around trim or bottom</p>
<ul>
<li>Range: 0 200</li>
<li>Units: PWM in microseconds</li>
</ul>


<h1>RC8_ Parameters</h1>


<h2>RC min PWM (RC8_MIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC trim PWM (RC8_TRIM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC trim (neutral) PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC max PWM (RC8_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC reversed (RC8_REVERSED)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Reverse channel input. Set to 0 for normal operation. Set to 1 to reverse this input channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>RC dead-zone (RC8_DZ)</h2><em>Note: This parameter is for advanced users</em><br>

<p>PWM dead zone in microseconds around trim or bottom</p>
<ul>
<li>Range: 0 200</li>
<li>Units: PWM in microseconds</li>
</ul>


<h1>RC9_ Parameters</h1>


<h2>RC min PWM (RC9_MIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC trim PWM (RC9_TRIM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC trim (neutral) PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC max PWM (RC9_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>RC maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>RC reversed (RC9_REVERSED)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Reverse channel input. Set to 0 for normal operation. Set to 1 to reverse this input channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>RC dead-zone (RC9_DZ)</h2><em>Note: This parameter is for advanced users</em><br>

<p>PWM dead zone in microseconds around trim or bottom</p>
<ul>
<li>Range: 0 200</li>
<li>Units: PWM in microseconds</li>
</ul>


<h1>RCMAP_ Parameters</h1>


<h2>Roll channel (RCMAP_ROLL)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Roll channel number. This is useful when you have a RC transmitter that can't change the channel order easily. Roll is normally on channel 1, but you can move it to any channel with this parameter.  Reboot is required for changes to take effect.</p>
<ul>
<li>Range: 1 8</li>
<li>Increment: 1</li>
<li>RebootRequired: True</li>
</ul>


<h2>Pitch channel (RCMAP_PITCH)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Pitch channel number. This is useful when you have a RC transmitter that can't change the channel order easily. Pitch is normally on channel 2, but you can move it to any channel with this parameter.  Reboot is required for changes to take effect.</p>
<ul>
<li>Range: 1 8</li>
<li>Increment: 1</li>
<li>RebootRequired: True</li>
</ul>


<h2>Throttle channel (RCMAP_THROTTLE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Throttle channel number. This is useful when you have a RC transmitter that can't change the channel order easily. Throttle is normally on channel 3, but you can move it to any channel with this parameter. Warning APM 2.X: Changing the throttle channel could produce unexpected fail-safe results if connection between receiver and on-board PPM Encoder is lost. Disabling on-board PPM Encoder is recommended.  Reboot is required for changes to take effect.</p>
<ul>
<li>Range: 1 8</li>
<li>Increment: 1</li>
<li>RebootRequired: True</li>
</ul>


<h2>Yaw channel (RCMAP_YAW)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Yaw channel number. This is useful when you have a RC transmitter that can't change the channel order easily. Yaw (also known as rudder) is normally on channel 4, but you can move it to any channel with this parameter.  Reboot is required for changes to take effect.</p>
<ul>
<li>Range: 1 8</li>
<li>Increment: 1</li>
<li>RebootRequired: True</li>
</ul>


<h2>Forward channel (RCMAP_FORWARD)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Forward channel number. This is useful when you have a RC transmitter that can't change the channel order easily. Forward is normally on channel 5, but you can move it to any channel with this parameter. Reboot is required for changes to take effect.</p>
<ul>
<li>Range: 1 8</li>
<li>Increment: 1</li>
<li>RebootRequired: True</li>
</ul>


<h2>Lateral channel (RCMAP_LATERAL)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Lateral channel number. This is useful when you have a RC transmitter that can't change the channel order easily. Lateral is normally on channel 6, but you can move it to any channel with this parameter. Reboot is required for changes to take effect.</p>
<ul>
<li>Range: 1 8</li>
<li>Increment: 1</li>
<li>RebootRequired: True</li>
</ul>


<h1>RELAY_ Parameters</h1>


<h2>First Relay Pin (RELAY_PIN)</h2>

<p>Digital pin number for first relay control. This is the pin used for camera control.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>Disabled</td></tr>
<tr><td>13</td><td>APM2 A9 pin</td></tr>
<tr><td>47</td><td>APM1 relay</td></tr>
<tr><td>49</td><td>BB Blue GP0 pin 4</td></tr>
<tr><td>50</td><td>Pixhawk AUXOUT1</td></tr>
<tr><td>51</td><td>Pixhawk AUXOUT2</td></tr>
<tr><td>52</td><td>Pixhawk AUXOUT3</td></tr>
<tr><td>53</td><td>Pixhawk AUXOUT4</td></tr>
<tr><td>54</td><td>Pixhawk AUXOUT5</td></tr>
<tr><td>55</td><td>Pixhawk AUXOUT6</td></tr>
<tr><td>57</td><td>BB Blue GP0 pin 3</td></tr>
<tr><td>111</td><td>PX4 FMU Relay1</td></tr>
<tr><td>112</td><td>PX4 FMU Relay2</td></tr>
<tr><td>113</td><td>PX4IO Relay1/BB Blue GP0 pin 6</td></tr>
<tr><td>114</td><td>PX4IO Relay2</td></tr>
<tr><td>115</td><td>PX4IO ACC1</td></tr>
<tr><td>116</td><td>PX4IO ACC2/BB Blue GP0 pin 5</td></tr>
</table>
</ul>


<h2>Second Relay Pin (RELAY_PIN2)</h2>

<p>Digital pin number for 2nd relay control.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>Disabled</td></tr>
<tr><td>13</td><td>APM2 A9 pin</td></tr>
<tr><td>47</td><td>APM1 relay</td></tr>
<tr><td>49</td><td>BB Blue GP0 pin 4</td></tr>
<tr><td>50</td><td>Pixhawk AUXOUT1</td></tr>
<tr><td>51</td><td>Pixhawk AUXOUT2</td></tr>
<tr><td>52</td><td>Pixhawk AUXOUT3</td></tr>
<tr><td>53</td><td>Pixhawk AUXOUT4</td></tr>
<tr><td>54</td><td>Pixhawk AUXOUT5</td></tr>
<tr><td>55</td><td>Pixhawk AUXOUT6</td></tr>
<tr><td>57</td><td>BB Blue GP0 pin 3</td></tr>
<tr><td>111</td><td>PX4 FMU Relay1</td></tr>
<tr><td>112</td><td>PX4 FMU Relay2</td></tr>
<tr><td>113</td><td>PX4IO Relay1/BB Blue GP0 pin 6</td></tr>
<tr><td>114</td><td>PX4IO Relay2</td></tr>
<tr><td>115</td><td>PX4IO ACC1</td></tr>
<tr><td>116</td><td>PX4IO ACC2/BB Blue GP0 pin 5</td></tr>
</table>
</ul>


<h2>Third Relay Pin (RELAY_PIN3)</h2>

<p>Digital pin number for 3rd relay control.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>Disabled</td></tr>
<tr><td>13</td><td>APM2 A9 pin</td></tr>
<tr><td>47</td><td>APM1 relay</td></tr>
<tr><td>49</td><td>BB Blue GP0 pin 4</td></tr>
<tr><td>50</td><td>Pixhawk AUXOUT1</td></tr>
<tr><td>51</td><td>Pixhawk AUXOUT2</td></tr>
<tr><td>52</td><td>Pixhawk AUXOUT3</td></tr>
<tr><td>53</td><td>Pixhawk AUXOUT4</td></tr>
<tr><td>54</td><td>Pixhawk AUXOUT5</td></tr>
<tr><td>55</td><td>Pixhawk AUXOUT6</td></tr>
<tr><td>57</td><td>BB Blue GP0 pin 3</td></tr>
<tr><td>111</td><td>PX4 FMU Relay1</td></tr>
<tr><td>112</td><td>PX4 FMU Relay2</td></tr>
<tr><td>113</td><td>PX4IO Relay1/BB Blue GP0 pin 6</td></tr>
<tr><td>114</td><td>PX4IO Relay2</td></tr>
<tr><td>115</td><td>PX4IO ACC1</td></tr>
<tr><td>116</td><td>PX4IO ACC2/BB Blue GP0 pin 5</td></tr>
</table>
</ul>


<h2>Fourth Relay Pin (RELAY_PIN4)</h2>

<p>Digital pin number for 4th relay control.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>Disabled</td></tr>
<tr><td>13</td><td>APM2 A9 pin</td></tr>
<tr><td>47</td><td>APM1 relay</td></tr>
<tr><td>49</td><td>BB Blue GP0 pin 4</td></tr>
<tr><td>50</td><td>Pixhawk AUXOUT1</td></tr>
<tr><td>51</td><td>Pixhawk AUXOUT2</td></tr>
<tr><td>52</td><td>Pixhawk AUXOUT3</td></tr>
<tr><td>53</td><td>Pixhawk AUXOUT4</td></tr>
<tr><td>54</td><td>Pixhawk AUXOUT5</td></tr>
<tr><td>55</td><td>Pixhawk AUXOUT6</td></tr>
<tr><td>57</td><td>BB Blue GP0 pin 3</td></tr>
<tr><td>111</td><td>PX4 FMU Relay1</td></tr>
<tr><td>112</td><td>PX4 FMU Relay2</td></tr>
<tr><td>113</td><td>PX4IO Relay1/BB Blue GP0 pin 6</td></tr>
<tr><td>114</td><td>PX4IO Relay2</td></tr>
<tr><td>115</td><td>PX4IO ACC1</td></tr>
<tr><td>116</td><td>PX4IO ACC2/BB Blue GP0 pin 5</td></tr>
</table>
</ul>


<h2>Default relay state (RELAY_DEFAULT)</h2>

<p>The state of the relay on boot.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Off</td></tr>
<tr><td>1</td><td>On</td></tr>
<tr><td>2</td><td>NoChange</td></tr>
</table>
</ul>


<h1>RNGFND Parameters</h1>


<h2>Rangefinder type (RNGFND_TYPE)</h2>

<p>What type of rangefinder device that is connected</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>Analog</td></tr>
<tr><td>2</td><td>MaxbotixI2C</td></tr>
<tr><td>3</td><td>LidarLiteV2-I2C</td></tr>
<tr><td>5</td><td>PX4-PWM</td></tr>
<tr><td>6</td><td>BBB-PRU</td></tr>
<tr><td>7</td><td>LightWareI2C</td></tr>
<tr><td>8</td><td>LightWareSerial</td></tr>
<tr><td>9</td><td>Bebop</td></tr>
<tr><td>10</td><td>MAVLink</td></tr>
<tr><td>11</td><td>uLanding</td></tr>
<tr><td>12</td><td>LeddarOne</td></tr>
<tr><td>13</td><td>MaxbotixSerial</td></tr>
<tr><td>14</td><td>TeraRangerI2C</td></tr>
<tr><td>15</td><td>LidarLiteV3-I2C</td></tr>
<tr><td>16</td><td>VL53L0X</td></tr>
<tr><td>17</td><td>NMEA</td></tr>
<tr><td>18</td><td>WASP-LRF</td></tr>
<tr><td>19</td><td>BenewakeTF02</td></tr>
<tr><td>20</td><td>BenewakeTFmini</td></tr>
<tr><td>21</td><td>LidarLiteV3HP-I2C</td></tr>
<tr><td>25</td><td>BenewakeTFMiniPlus</td></tr>
</table>
</ul>


<h2>Rangefinder pin (RNGFND_PIN)</h2>

<p>Analog pin that rangefinder is connected to. Set this to 0..9 for the APM2 analog pins. Set to 64 on an APM1 for the dedicated 'airspeed' port on the end of the board. Set to 11 on PX4 for the analog 'airspeed' port. Set to 15 on the Pixhawk for the analog 'airspeed' port.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>Not Used</td></tr>
<tr><td> 0</td><td>APM2-A0</td></tr>
<tr><td> 1</td><td>APM2-A1</td></tr>
<tr><td> 2</td><td>APM2-A2</td></tr>
<tr><td> 3</td><td>APM2-A3</td></tr>
<tr><td> 4</td><td>APM2-A4</td></tr>
<tr><td> 5</td><td>APM2-A5</td></tr>
<tr><td> 6</td><td>APM2-A6</td></tr>
<tr><td> 7</td><td>APM2-A7</td></tr>
<tr><td> 8</td><td>APM2-A8</td></tr>
<tr><td> 9</td><td>APM2-A9</td></tr>
<tr><td> 11</td><td>PX4-airspeed port</td></tr>
<tr><td> 15</td><td>Pixhawk-airspeed port</td></tr>
<tr><td> 64</td><td>APM1-airspeed port</td></tr>
</table>
</ul>


<h2>Rangefinder scaling (RNGFND_SCALING)</h2>

<p>Scaling factor between rangefinder reading and distance. For the linear and inverted functions this is in meters per volt. For the hyperbolic function the units are meterVolts.</p>
<ul>
<li>Increment: 0.001</li>
<li>Units: meters per volt</li>
</ul>


<h2>rangefinder offset (RNGFND_OFFSET)</h2>

<p>Offset in volts for zero distance for analog rangefinders. Offset added to distance in centimeters for PWM and I2C Lidars</p>
<ul>
<li>Increment: 0.001</li>
<li>Units: volt</li>
</ul>


<h2>Rangefinder function (RNGFND_FUNCTION)</h2>

<p>Control over what function is used to calculate distance. For a linear function, the distance is (voltage-offset)*scaling. For a inverted function the distance is (offset-voltage)*scaling. For a hyperbolic function the distance is scaling/(voltage-offset). The functions return the distance in meters.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Linear</td></tr>
<tr><td>1</td><td>Inverted</td></tr>
<tr><td>2</td><td>Hyperbolic</td></tr>
</table>
</ul>


<h2>Rangefinder minimum distance (RNGFND_MIN_CM)</h2>

<p>Minimum distance in centimeters that rangefinder can reliably read</p>
<ul>
<li>Increment: 1</li>
<li>Units: centimeters</li>
</ul>


<h2>Rangefinder maximum distance (RNGFND_MAX_CM)</h2>

<p>Maximum distance in centimeters that rangefinder can reliably read</p>
<ul>
<li>Increment: 1</li>
<li>Units: centimeters</li>
</ul>


<h2>Rangefinder stop pin (RNGFND_STOP_PIN)</h2>

<p>Digital pin that enables/disables rangefinder measurement for an analog rangefinder. A value of -1 means no pin. If this is set, then the pin is set to 1 to enable the rangefinder and set to 0 to disable it. This can be used to ensure that multiple sonar rangefinders don't interfere with each other.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>Not Used</td></tr>
<tr><td>50</td><td>Pixhawk AUXOUT1</td></tr>
<tr><td>51</td><td>Pixhawk AUXOUT2</td></tr>
<tr><td>52</td><td>Pixhawk AUXOUT3</td></tr>
<tr><td>53</td><td>Pixhawk AUXOUT4</td></tr>
<tr><td>54</td><td>Pixhawk AUXOUT5</td></tr>
<tr><td>55</td><td>Pixhawk AUXOUT6</td></tr>
<tr><td>111</td><td>PX4 FMU Relay1</td></tr>
<tr><td>112</td><td>PX4 FMU Relay2</td></tr>
<tr><td>113</td><td>PX4IO Relay1</td></tr>
<tr><td>114</td><td>PX4IO Relay2</td></tr>
<tr><td>115</td><td>PX4IO ACC1</td></tr>
<tr><td>116</td><td>PX4IO ACC2</td></tr>
</table>
</ul>


<h2>Rangefinder settle time (RNGFND_SETTLE)</h2>

<p>The time in milliseconds that the rangefinder reading takes to settle. This is only used when a STOP_PIN is specified. It determines how long we have to wait for the rangefinder to give a reading after we set the STOP_PIN high. For a sonar rangefinder with a range of around 7m this would need to be around 50 milliseconds to allow for the sonar pulse to travel to the target and back again.</p>
<ul>
<li>Increment: 1</li>
<li>Units: milliseconds</li>
</ul>


<h2>Ratiometric (RNGFND_RMETRIC)</h2>

<p>This parameter sets whether an analog rangefinder is ratiometric. Most analog rangefinders are ratiometric, meaning that their output voltage is influenced by the supply voltage. Some analog rangefinders (such as the SF/02) have their own internal voltage regulators so they are not ratiometric.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>No</td></tr>
<tr><td>1</td><td>Yes</td></tr>
</table>
</ul>


<h2>Powersave range (RNGFND_PWRRNG)</h2>

<p>This parameter sets the estimated terrain distance in meters above which the sensor will be put into a power saving mode (if available). A value of zero means power saving is not enabled</p>
<ul>
<li>Range: 0 32767</li>
<li>Units: meters</li>
</ul>


<h2>Distance (in cm) from the range finder to the ground (RNGFND_GNDCLEAR)</h2>

<p>This parameter sets the expected range measurement(in cm) that the range finder should return when the vehicle is on the ground.</p>
<ul>
<li>Range: 5 127</li>
<li>Increment: 1</li>
<li>Units: centimeters</li>
</ul>


<h2>Bus address of sensor (RNGFND_ADDR)</h2>

<p>This sets the bus address of the sensor, where applicable. Used for the LightWare I2C sensor to allow for multiple sensors on different addresses. A value of 0 disables the sensor.</p>
<ul>
<li>Range: 0 127</li>
<li>Increment: 1</li>
</ul>


<h2> X position offset (RNGFND_POS_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>X position of the first rangefinder in body frame. Positive X is forward of the origin. Use the zero range datum point if supplied.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Y position offset (RNGFND_POS_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Y position of the first rangefinder in body frame. Positive Y is to the right of the origin. Use the zero range datum point if supplied.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Z position offset (RNGFND_POS_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Z position of the first rangefinder in body frame. Positive Z is down from the origin. Use the zero range datum point if supplied.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Rangefinder orientation (RNGFND_ORIENT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Orientation of rangefinder</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Forward</td></tr>
<tr><td> 1</td><td>Forward-Right</td></tr>
<tr><td> 2</td><td>Right</td></tr>
<tr><td> 3</td><td>Back-Right</td></tr>
<tr><td> 4</td><td>Back</td></tr>
<tr><td> 5</td><td>Back-Left</td></tr>
<tr><td> 6</td><td>Left</td></tr>
<tr><td> 7</td><td>Forward-Left</td></tr>
<tr><td> 24</td><td>Up</td></tr>
<tr><td> 25</td><td>Down</td></tr>
</table>
</ul>


<h2>Second Rangefinder type (RNGFND2_TYPE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>What type of rangefinder device that is connected</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>Analog</td></tr>
<tr><td>2</td><td>MaxbotixI2C</td></tr>
<tr><td>3</td><td>LidarLiteV2-I2C</td></tr>
<tr><td>5</td><td>PX4-PWM</td></tr>
<tr><td>6</td><td>BBB-PRU</td></tr>
<tr><td>7</td><td>LightWareI2C</td></tr>
<tr><td>8</td><td>LightWareSerial</td></tr>
<tr><td>9</td><td>Bebop</td></tr>
<tr><td>10</td><td>MAVLink</td></tr>
<tr><td>11</td><td>uLanding</td></tr>
<tr><td>12</td><td>LeddarOne</td></tr>
<tr><td>13</td><td>MaxbotixSerial</td></tr>
<tr><td>14</td><td>TeraRangerI2C</td></tr>
<tr><td>15</td><td>LidarLiteV3-I2C</td></tr>
<tr><td>16</td><td>VL53L0X</td></tr>
<tr><td>17</td><td>NMEA</td></tr>
<tr><td>18</td><td>WASP-LRF</td></tr>
<tr><td>19</td><td>BenewakeTF02</td></tr>
<tr><td>20</td><td>BenewakeTFmini</td></tr>
<tr><td>21</td><td>LidarLiteV3HP-I2C</td></tr>
<tr><td>25</td><td>BenewakeTFMiniPlus</td></tr>
</table>
</ul>


<h2>Rangefinder pin (RNGFND2_PIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Analog pin that rangefinder is connected to. Set this to 0..9 for the APM2 analog pins. Set to 64 on an APM1 for the dedicated 'airspeed' port on the end of the board. Set to 11 on PX4 for the analog 'airspeed' port. Set to 15 on the Pixhawk for the analog 'airspeed' port.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>Not Used</td></tr>
<tr><td> 0</td><td>APM2-A0</td></tr>
<tr><td> 1</td><td>APM2-A1</td></tr>
<tr><td> 2</td><td>APM2-A2</td></tr>
<tr><td> 3</td><td>APM2-A3</td></tr>
<tr><td> 4</td><td>APM2-A4</td></tr>
<tr><td> 5</td><td>APM2-A5</td></tr>
<tr><td> 6</td><td>APM2-A6</td></tr>
<tr><td> 7</td><td>APM2-A7</td></tr>
<tr><td> 8</td><td>APM2-A8</td></tr>
<tr><td> 9</td><td>APM2-A9</td></tr>
<tr><td> 11</td><td>PX4-airspeed port</td></tr>
<tr><td> 15</td><td>Pixhawk-airspeed port</td></tr>
<tr><td> 64</td><td>APM1-airspeed port</td></tr>
</table>
</ul>


<h2>Rangefinder scaling (RNGFND2_SCALING)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Scaling factor between rangefinder reading and distance. For the linear and inverted functions this is in meters per volt. For the hyperbolic function the units are meterVolts.</p>
<ul>
<li>Increment: 0.001</li>
<li>Units: meters per volt</li>
</ul>


<h2>rangefinder offset (RNGFND2_OFFSET)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Offset in volts for zero distance</p>
<ul>
<li>Increment: 0.001</li>
<li>Units: volt</li>
</ul>


<h2>Rangefinder function (RNGFND2_FUNCTION)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Control over what function is used to calculate distance. For a linear function, the distance is (voltage-offset)*scaling. For a inverted function the distance is (offset-voltage)*scaling. For a hyperbolic function the distance is scaling/(voltage-offset). The functions return the distance in meters.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Linear</td></tr>
<tr><td>1</td><td>Inverted</td></tr>
<tr><td>2</td><td>Hyperbolic</td></tr>
</table>
</ul>


<h2>Rangefinder minimum distance (RNGFND2_MIN_CM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Minimum distance in centimeters that rangefinder can reliably read</p>
<ul>
<li>Increment: 1</li>
<li>Units: centimeters</li>
</ul>


<h2>Rangefinder maximum distance (RNGFND2_MAX_CM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Maximum distance in centimeters that rangefinder can reliably read</p>
<ul>
<li>Increment: 1</li>
<li>Units: centimeters</li>
</ul>


<h2>Rangefinder stop pin (RNGFND2_STOP_PIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Digital pin that enables/disables rangefinder measurement for an analog rangefinder. A value of -1 means no pin. If this is set, then the pin is set to 1 to enable the rangefinder and set to 0 to disable it. This can be used to ensure that multiple sonar rangefinders don't interfere with each other.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>Not Used</td></tr>
<tr><td>50</td><td>Pixhawk AUXOUT1</td></tr>
<tr><td>51</td><td>Pixhawk AUXOUT2</td></tr>
<tr><td>52</td><td>Pixhawk AUXOUT3</td></tr>
<tr><td>53</td><td>Pixhawk AUXOUT4</td></tr>
<tr><td>54</td><td>Pixhawk AUXOUT5</td></tr>
<tr><td>55</td><td>Pixhawk AUXOUT6</td></tr>
<tr><td>111</td><td>PX4 FMU Relay1</td></tr>
<tr><td>112</td><td>PX4 FMU Relay2</td></tr>
<tr><td>113</td><td>PX4IO Relay1</td></tr>
<tr><td>114</td><td>PX4IO Relay2</td></tr>
<tr><td>115</td><td>PX4IO ACC1</td></tr>
<tr><td>116</td><td>PX4IO ACC2</td></tr>
</table>
</ul>


<h2>Sonar settle time (RNGFND2_SETTLE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>The time in milliseconds that the rangefinder reading takes to settle. This is only used when a STOP_PIN is specified. It determines how long we have to wait for the rangefinder to give a reading after we set the STOP_PIN high. For a sonar rangefinder with a range of around 7m this would need to be around 50 milliseconds to allow for the sonar pulse to travel to the target and back again.</p>
<ul>
<li>Increment: 1</li>
<li>Units: milliseconds</li>
</ul>


<h2>Ratiometric (RNGFND2_RMETRIC)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This parameter sets whether an analog rangefinder is ratiometric. Most analog rangefinders are ratiometric, meaning that their output voltage is influenced by the supply voltage. Some analog rangefinders (such as the SF/02) have their own internal voltage regulators so they are not ratiometric.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>No</td></tr>
<tr><td>1</td><td>Yes</td></tr>
</table>
</ul>


<h2>Distance (in cm) from the second range finder to the ground (RNGFND2_GNDCLEAR)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This parameter sets the expected range measurement(in cm) that the second range finder should return when the vehicle is on the ground.</p>
<ul>
<li>Range: 0 127</li>
<li>Increment: 1</li>
<li>Units: centimeters</li>
</ul>


<h2>Bus address of second rangefinder (RNGFND2_ADDR)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the bus address of the sensor, where applicable. Used for the LightWare I2C sensor to allow for multiple sensors on different addresses. A value of 0 disables the sensor.</p>
<ul>
<li>Range: 0 127</li>
<li>Increment: 1</li>
</ul>


<h2> X position offset (RNGFND2_POS_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>X position of the second rangefinder in body frame. Positive X is forward of the origin. Use the zero range datum point if supplied.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Y position offset (RNGFND2_POS_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Y position of the second rangefinder in body frame. Positive Y is to the right of the origin. Use the zero range datum point if supplied.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Z position offset (RNGFND2_POS_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Z position of the second rangefinder in body frame. Positive Z is down from the origin. Use the zero range datum point if supplied.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Rangefinder 2 orientation (RNGFND2_ORIENT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Orientation of 2nd rangefinder</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Forward</td></tr>
<tr><td> 1</td><td>Forward-Right</td></tr>
<tr><td> 2</td><td>Right</td></tr>
<tr><td> 3</td><td>Back-Right</td></tr>
<tr><td> 4</td><td>Back</td></tr>
<tr><td> 5</td><td>Back-Left</td></tr>
<tr><td> 6</td><td>Left</td></tr>
<tr><td> 7</td><td>Forward-Left</td></tr>
<tr><td> 24</td><td>Up</td></tr>
<tr><td> 25</td><td>Down</td></tr>
</table>
</ul>


<h2>Third Rangefinder type (RNGFND3_TYPE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>What type of rangefinder device that is connected</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>Analog</td></tr>
<tr><td>2</td><td>MaxbotixI2C</td></tr>
<tr><td>3</td><td>LidarLiteV2-I2C</td></tr>
<tr><td>5</td><td>PX4-PWM</td></tr>
<tr><td>6</td><td>BBB-PRU</td></tr>
<tr><td>7</td><td>LightWareI2C</td></tr>
<tr><td>8</td><td>LightWareSerial</td></tr>
<tr><td>9</td><td>Bebop</td></tr>
<tr><td>10</td><td>MAVLink</td></tr>
<tr><td>11</td><td>uLanding</td></tr>
<tr><td>12</td><td>LeddarOne</td></tr>
<tr><td>13</td><td>MaxbotixSerial</td></tr>
<tr><td>14</td><td>TeraRangerI2C</td></tr>
<tr><td>15</td><td>LidarLiteV3-I2C</td></tr>
<tr><td>16</td><td>VL53L0X</td></tr>
<tr><td>17</td><td>NMEA</td></tr>
<tr><td>18</td><td>WASP-LRF</td></tr>
<tr><td>19</td><td>BenewakeTF02</td></tr>
<tr><td>20</td><td>BenewakeTFmini</td></tr>
<tr><td>21</td><td>LidarLiteV3HP-I2C</td></tr>
<tr><td>25</td><td>BenewakeTFMiniPlus</td></tr>
</table>
</ul>


<h2>Rangefinder pin (RNGFND3_PIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Analog pin that rangefinder is connected to. Set this to 0..9 for the APM2 analog pins. Set to 64 on an APM1 for the dedicated 'airspeed' port on the end of the board. Set to 11 on PX4 for the analog 'airspeed' port. Set to 15 on the Pixhawk for the analog 'airspeed' port.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>Not Used</td></tr>
<tr><td> 0</td><td>APM2-A0</td></tr>
<tr><td> 1</td><td>APM2-A1</td></tr>
<tr><td> 2</td><td>APM2-A2</td></tr>
<tr><td> 3</td><td>APM2-A3</td></tr>
<tr><td> 4</td><td>APM2-A4</td></tr>
<tr><td> 5</td><td>APM2-A5</td></tr>
<tr><td> 6</td><td>APM2-A6</td></tr>
<tr><td> 7</td><td>APM2-A7</td></tr>
<tr><td> 8</td><td>APM2-A8</td></tr>
<tr><td> 9</td><td>APM2-A9</td></tr>
<tr><td> 11</td><td>PX4-airspeed port</td></tr>
<tr><td> 15</td><td>Pixhawk-airspeed port</td></tr>
<tr><td> 64</td><td>APM1-airspeed port</td></tr>
</table>
</ul>


<h2>Rangefinder scaling (RNGFND3_SCALING)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Scaling factor between rangefinder reading and distance. For the linear and inverted functions this is in meters per volt. For the hyperbolic function the units are meterVolts.</p>
<ul>
<li>Increment: 0.001</li>
<li>Units: meters per volt</li>
</ul>


<h2>rangefinder offset (RNGFND3_OFFSET)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Offset in volts for zero distance</p>
<ul>
<li>Increment: 0.001</li>
<li>Units: volt</li>
</ul>


<h2>Rangefinder function (RNGFND3_FUNCTION)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Control over what function is used to calculate distance. For a linear function, the distance is (voltage-offset)*scaling. For a inverted function the distance is (offset-voltage)*scaling. For a hyperbolic function the distance is scaling/(voltage-offset). The functions return the distance in meters.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Linear</td></tr>
<tr><td>1</td><td>Inverted</td></tr>
<tr><td>2</td><td>Hyperbolic</td></tr>
</table>
</ul>


<h2>Rangefinder minimum distance (RNGFND3_MIN_CM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Minimum distance in centimeters that rangefinder can reliably read</p>
<ul>
<li>Increment: 1</li>
<li>Units: centimeters</li>
</ul>


<h2>Rangefinder maximum distance (RNGFND3_MAX_CM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Maximum distance in centimeters that rangefinder can reliably read</p>
<ul>
<li>Increment: 1</li>
<li>Units: centimeters</li>
</ul>


<h2>Rangefinder stop pin (RNGFND3_STOP_PIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Digital pin that enables/disables rangefinder measurement for an analog rangefinder. A value of -1 means no pin. If this is set, then the pin is set to 1 to enable the rangefinder and set to 0 to disable it. This can be used to ensure that multiple sonar rangefinders don't interfere with each other.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>Not Used</td></tr>
<tr><td>50</td><td>Pixhawk AUXOUT1</td></tr>
<tr><td>51</td><td>Pixhawk AUXOUT2</td></tr>
<tr><td>52</td><td>Pixhawk AUXOUT3</td></tr>
<tr><td>53</td><td>Pixhawk AUXOUT4</td></tr>
<tr><td>54</td><td>Pixhawk AUXOUT5</td></tr>
<tr><td>55</td><td>Pixhawk AUXOUT6</td></tr>
<tr><td>111</td><td>PX4 FMU Relay1</td></tr>
<tr><td>112</td><td>PX4 FMU Relay2</td></tr>
<tr><td>113</td><td>PX4IO Relay1</td></tr>
<tr><td>114</td><td>PX4IO Relay2</td></tr>
<tr><td>115</td><td>PX4IO ACC1</td></tr>
<tr><td>116</td><td>PX4IO ACC2</td></tr>
</table>
</ul>


<h2>Sonar settle time (RNGFND3_SETTLE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>The time in milliseconds that the rangefinder reading takes to settle. This is only used when a STOP_PIN is specified. It determines how long we have to wait for the rangefinder to give a reading after we set the STOP_PIN high. For a sonar rangefinder with a range of around 7m this would need to be around 50 milliseconds to allow for the sonar pulse to travel to the target and back again.</p>
<ul>
<li>Increment: 1</li>
<li>Units: milliseconds</li>
</ul>


<h2>Ratiometric (RNGFND3_RMETRIC)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This parameter sets whether an analog rangefinder is ratiometric. Most analog rangefinders are ratiometric, meaning that their output voltage is influenced by the supply voltage. Some analog rangefinders (such as the SF/02) have their own internal voltage regulators so they are not ratiometric.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>No</td></tr>
<tr><td>1</td><td>Yes</td></tr>
</table>
</ul>


<h2>Distance (in cm) from the third range finder to the ground (RNGFND3_GNDCLEAR)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This parameter sets the expected range measurement(in cm) that the third range finder should return when the vehicle is on the ground.</p>
<ul>
<li>Range: 0 127</li>
<li>Increment: 1</li>
<li>Units: centimeters</li>
</ul>


<h2>Bus address of third rangefinder (RNGFND3_ADDR)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the bus address of the sensor, where applicable. Used for the LightWare I2C sensor to allow for multiple sensors on different addresses. A value of 0 disables the sensor.</p>
<ul>
<li>Range: 0 127</li>
<li>Increment: 1</li>
</ul>


<h2> X position offset (RNGFND3_POS_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>X position of the third rangefinder in body frame. Positive X is forward of the origin. Use the zero range datum point if supplied.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Y position offset (RNGFND3_POS_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Y position of the third rangefinder in body frame. Positive Y is to the right of the origin. Use the zero range datum point if supplied.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Z position offset (RNGFND3_POS_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Z position of the third rangefinder in body frame. Positive Z is down from the origin. Use the zero range datum point if supplied.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Rangefinder 3 orientation (RNGFND3_ORIENT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Orientation of 3rd rangefinder</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Forward</td></tr>
<tr><td> 1</td><td>Forward-Right</td></tr>
<tr><td> 2</td><td>Right</td></tr>
<tr><td> 3</td><td>Back-Right</td></tr>
<tr><td> 4</td><td>Back</td></tr>
<tr><td> 5</td><td>Back-Left</td></tr>
<tr><td> 6</td><td>Left</td></tr>
<tr><td> 7</td><td>Forward-Left</td></tr>
<tr><td> 24</td><td>Up</td></tr>
<tr><td> 25</td><td>Down</td></tr>
</table>
</ul>


<h2>Fourth Rangefinder type (RNGFND4_TYPE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>What type of rangefinder device that is connected</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>Analog</td></tr>
<tr><td>2</td><td>MaxbotixI2C</td></tr>
<tr><td>3</td><td>LidarLiteV2-I2C</td></tr>
<tr><td>5</td><td>PX4-PWM</td></tr>
<tr><td>6</td><td>BBB-PRU</td></tr>
<tr><td>7</td><td>LightWareI2C</td></tr>
<tr><td>8</td><td>LightWareSerial</td></tr>
<tr><td>9</td><td>Bebop</td></tr>
<tr><td>10</td><td>MAVLink</td></tr>
<tr><td>11</td><td>uLanding</td></tr>
<tr><td>12</td><td>LeddarOne</td></tr>
<tr><td>13</td><td>MaxbotixSerial</td></tr>
<tr><td>14</td><td>TeraRangerI2C</td></tr>
<tr><td>15</td><td>LidarLiteV3-I2C</td></tr>
<tr><td>16</td><td>VL53L0X</td></tr>
<tr><td>17</td><td>NMEA</td></tr>
<tr><td>18</td><td>WASP-LRF</td></tr>
<tr><td>19</td><td>BenewakeTF02</td></tr>
<tr><td>20</td><td>BenewakeTFmini</td></tr>
<tr><td>21</td><td>LidarLiteV3HP-I2C</td></tr>
<tr><td>25</td><td>BenewakeTFMiniPlus</td></tr>
</table>
</ul>


<h2>Rangefinder pin (RNGFND4_PIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Analog pin that rangefinder is connected to. Set this to 0..9 for the APM2 analog pins. Set to 64 on an APM1 for the dedicated 'airspeed' port on the end of the board. Set to 11 on PX4 for the analog 'airspeed' port. Set to 15 on the Pixhawk for the analog 'airspeed' port.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>Not Used</td></tr>
<tr><td> 0</td><td>APM2-A0</td></tr>
<tr><td> 1</td><td>APM2-A1</td></tr>
<tr><td> 2</td><td>APM2-A2</td></tr>
<tr><td> 3</td><td>APM2-A3</td></tr>
<tr><td> 4</td><td>APM2-A4</td></tr>
<tr><td> 5</td><td>APM2-A5</td></tr>
<tr><td> 6</td><td>APM2-A6</td></tr>
<tr><td> 7</td><td>APM2-A7</td></tr>
<tr><td> 8</td><td>APM2-A8</td></tr>
<tr><td> 9</td><td>APM2-A9</td></tr>
<tr><td> 11</td><td>PX4-airspeed port</td></tr>
<tr><td> 15</td><td>Pixhawk-airspeed port</td></tr>
<tr><td> 64</td><td>APM1-airspeed port</td></tr>
</table>
</ul>


<h2>Rangefinder scaling (RNGFND4_SCALING)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Scaling factor between rangefinder reading and distance. For the linear and inverted functions this is in meters per volt. For the hyperbolic function the units are meterVolts.</p>
<ul>
<li>Increment: 0.001</li>
<li>Units: meters per volt</li>
</ul>


<h2>rangefinder offset (RNGFND4_OFFSET)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Offset in volts for zero distance</p>
<ul>
<li>Increment: 0.001</li>
<li>Units: volt</li>
</ul>


<h2>Rangefinder function (RNGFND4_FUNCTION)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Control over what function is used to calculate distance. For a linear function, the distance is (voltage-offset)*scaling. For a inverted function the distance is (offset-voltage)*scaling. For a hyperbolic function the distance is scaling/(voltage-offset). The functions return the distance in meters.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Linear</td></tr>
<tr><td>1</td><td>Inverted</td></tr>
<tr><td>2</td><td>Hyperbolic</td></tr>
</table>
</ul>


<h2>Rangefinder minimum distance (RNGFND4_MIN_CM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Minimum distance in centimeters that rangefinder can reliably read</p>
<ul>
<li>Increment: 1</li>
<li>Units: centimeters</li>
</ul>


<h2>Rangefinder maximum distance (RNGFND4_MAX_CM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Maximum distance in centimeters that rangefinder can reliably read</p>
<ul>
<li>Increment: 1</li>
<li>Units: centimeters</li>
</ul>


<h2>Rangefinder stop pin (RNGFND4_STOP_PIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Digital pin that enables/disables rangefinder measurement for an analog rangefinder. A value of -1 means no pin. If this is set, then the pin is set to 1 to enable the rangefinder and set to 0 to disable it. This can be used to ensure that multiple sonar rangefinders don't interfere with each other.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>Not Used</td></tr>
<tr><td>50</td><td>Pixhawk AUXOUT1</td></tr>
<tr><td>51</td><td>Pixhawk AUXOUT2</td></tr>
<tr><td>52</td><td>Pixhawk AUXOUT3</td></tr>
<tr><td>53</td><td>Pixhawk AUXOUT4</td></tr>
<tr><td>54</td><td>Pixhawk AUXOUT5</td></tr>
<tr><td>55</td><td>Pixhawk AUXOUT6</td></tr>
<tr><td>111</td><td>PX4 FMU Relay1</td></tr>
<tr><td>112</td><td>PX4 FMU Relay2</td></tr>
<tr><td>113</td><td>PX4IO Relay1</td></tr>
<tr><td>114</td><td>PX4IO Relay2</td></tr>
<tr><td>115</td><td>PX4IO ACC1</td></tr>
<tr><td>116</td><td>PX4IO ACC2</td></tr>
</table>
</ul>


<h2>Sonar settle time (RNGFND4_SETTLE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>The time in milliseconds that the rangefinder reading takes to settle. This is only used when a STOP_PIN is specified. It determines how long we have to wait for the rangefinder to give a reading after we set the STOP_PIN high. For a sonar rangefinder with a range of around 7m this would need to be around 50 milliseconds to allow for the sonar pulse to travel to the target and back again.</p>
<ul>
<li>Increment: 1</li>
<li>Units: milliseconds</li>
</ul>


<h2>Ratiometric (RNGFND4_RMETRIC)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This parameter sets whether an analog rangefinder is ratiometric. Most analog rangefinders are ratiometric, meaning that their output voltage is influenced by the supply voltage. Some analog rangefinders (such as the SF/02) have their own internal voltage regulators so they are not ratiometric.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>No</td></tr>
<tr><td>1</td><td>Yes</td></tr>
</table>
</ul>


<h2>Distance (in cm) from the fourth range finder to the ground (RNGFND4_GNDCLEAR)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This parameter sets the expected range measurement(in cm) that the fourth range finder should return when the vehicle is on the ground.</p>
<ul>
<li>Range: 0 127</li>
<li>Increment: 1</li>
<li>Units: centimeters</li>
</ul>


<h2>Bus address of fourth rangefinder (RNGFND4_ADDR)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the bus address of the sensor, where applicable. Used for the LightWare I2C sensor to allow for multiple sensors on different addresses. A value of 0 disables the sensor.</p>
<ul>
<li>Range: 0 127</li>
<li>Increment: 1</li>
</ul>


<h2> X position offset (RNGFND4_POS_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>X position of the fourth rangefinder in body frame. Use the zero range datum point if supplied.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Y position offset (RNGFND4_POS_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Y position of the fourth rangefinder in body frame. Use the zero range datum point if supplied.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Z position offset (RNGFND4_POS_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Z position of the fourth rangefinder in body frame. Use the zero range datum point if supplied.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Rangefinder 4 orientation (RNGFND4_ORIENT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Orientation of 4th range finder</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Forward</td></tr>
<tr><td> 1</td><td>Forward-Right</td></tr>
<tr><td> 2</td><td>Right</td></tr>
<tr><td> 3</td><td>Back-Right</td></tr>
<tr><td> 4</td><td>Back</td></tr>
<tr><td> 5</td><td>Back-Left</td></tr>
<tr><td> 6</td><td>Left</td></tr>
<tr><td> 7</td><td>Forward-Left</td></tr>
<tr><td> 24</td><td>Up</td></tr>
<tr><td> 25</td><td>Down</td></tr>
</table>
</ul>


<h1>RNGFND2_ Parameters</h1>


<h2>Moving Average Range (RNGFND2_WSP_MAVG)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Sets the number of historic range results to use for calculating the current range result. When MAVG is greater than 1, the current range result will be the current measured value averaged with the N-1 previous results</p>
<ul>
<li>Range: 0 255</li>
</ul>


<h2>Moving Median Filter (RNGFND2_WSP_MEDF)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Sets the window size for the real-time median filter. When MEDF is greater than 0 the median filter is active</p>
<ul>
<li>Range: 0 255</li>
</ul>


<h2>Frequency (RNGFND2_WSP_FRQ)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Sets the repetition frequency of the ranging operation in Hertz. Upon entering the desired frequency the system will calculate the nearest frequency that it can handle according to the resolution of internal timers.</p>
<ul>
<li>Range: 0 10000</li>
</ul>


<h2>Multi-pulse averages (RNGFND2_WSP_AVG)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Sets the number of pulses to be used in multi-pulse averaging mode. In this mode, a sequence of rapid fire ranges are taken and then averaged to improve the accuracy of the measurement</p>
<ul>
<li>Range: 0 255</li>
</ul>


<h2>Sensitivity threshold (RNGFND2_WSP_THR)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Sets the system sensitivity. Larger values of THR represent higher sensitivity. The system may limit the maximum value of THR to prevent excessive false alarm rates based on settings made at the factory. Set to -1 for automatic threshold adjustments</p>
<ul>
<li>Range: -1 255</li>
</ul>


<h2>Baud rate (RNGFND2_WSP_BAUD)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Desired baud rate</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Low Speed</td></tr>
<tr><td>1</td><td>High Speed</td></tr>
</table>
</ul>


<h1>RNGFND3_ Parameters</h1>


<h2>Moving Average Range (RNGFND3_WSP_MAVG)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Sets the number of historic range results to use for calculating the current range result. When MAVG is greater than 1, the current range result will be the current measured value averaged with the N-1 previous results</p>
<ul>
<li>Range: 0 255</li>
</ul>


<h2>Moving Median Filter (RNGFND3_WSP_MEDF)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Sets the window size for the real-time median filter. When MEDF is greater than 0 the median filter is active</p>
<ul>
<li>Range: 0 255</li>
</ul>


<h2>Frequency (RNGFND3_WSP_FRQ)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Sets the repetition frequency of the ranging operation in Hertz. Upon entering the desired frequency the system will calculate the nearest frequency that it can handle according to the resolution of internal timers.</p>
<ul>
<li>Range: 0 10000</li>
</ul>


<h2>Multi-pulse averages (RNGFND3_WSP_AVG)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Sets the number of pulses to be used in multi-pulse averaging mode. In this mode, a sequence of rapid fire ranges are taken and then averaged to improve the accuracy of the measurement</p>
<ul>
<li>Range: 0 255</li>
</ul>


<h2>Sensitivity threshold (RNGFND3_WSP_THR)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Sets the system sensitivity. Larger values of THR represent higher sensitivity. The system may limit the maximum value of THR to prevent excessive false alarm rates based on settings made at the factory. Set to -1 for automatic threshold adjustments</p>
<ul>
<li>Range: -1 255</li>
</ul>


<h2>Baud rate (RNGFND3_WSP_BAUD)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Desired baud rate</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Low Speed</td></tr>
<tr><td>1</td><td>High Speed</td></tr>
</table>
</ul>


<h1>RNGFND4_ Parameters</h1>


<h2>Moving Average Range (RNGFND4_WSP_MAVG)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Sets the number of historic range results to use for calculating the current range result. When MAVG is greater than 1, the current range result will be the current measured value averaged with the N-1 previous results</p>
<ul>
<li>Range: 0 255</li>
</ul>


<h2>Moving Median Filter (RNGFND4_WSP_MEDF)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Sets the window size for the real-time median filter. When MEDF is greater than 0 the median filter is active</p>
<ul>
<li>Range: 0 255</li>
</ul>


<h2>Frequency (RNGFND4_WSP_FRQ)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Sets the repetition frequency of the ranging operation in Hertz. Upon entering the desired frequency the system will calculate the nearest frequency that it can handle according to the resolution of internal timers.</p>
<ul>
<li>Range: 0 10000</li>
</ul>


<h2>Multi-pulse averages (RNGFND4_WSP_AVG)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Sets the number of pulses to be used in multi-pulse averaging mode. In this mode, a sequence of rapid fire ranges are taken and then averaged to improve the accuracy of the measurement</p>
<ul>
<li>Range: 0 255</li>
</ul>


<h2>Sensitivity threshold (RNGFND4_WSP_THR)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Sets the system sensitivity. Larger values of THR represent higher sensitivity. The system may limit the maximum value of THR to prevent excessive false alarm rates based on settings made at the factory. Set to -1 for automatic threshold adjustments</p>
<ul>
<li>Range: -1 255</li>
</ul>


<h2>Baud rate (RNGFND4_WSP_BAUD)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Desired baud rate</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Low Speed</td></tr>
<tr><td>1</td><td>High Speed</td></tr>
</table>
</ul>


<h1>RNGFND_ Parameters</h1>


<h2>Moving Average Range (RNGFND_WSP_MAVG)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Sets the number of historic range results to use for calculating the current range result. When MAVG is greater than 1, the current range result will be the current measured value averaged with the N-1 previous results</p>
<ul>
<li>Range: 0 255</li>
</ul>


<h2>Moving Median Filter (RNGFND_WSP_MEDF)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Sets the window size for the real-time median filter. When MEDF is greater than 0 the median filter is active</p>
<ul>
<li>Range: 0 255</li>
</ul>


<h2>Frequency (RNGFND_WSP_FRQ)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Sets the repetition frequency of the ranging operation in Hertz. Upon entering the desired frequency the system will calculate the nearest frequency that it can handle according to the resolution of internal timers.</p>
<ul>
<li>Range: 0 10000</li>
</ul>


<h2>Multi-pulse averages (RNGFND_WSP_AVG)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Sets the number of pulses to be used in multi-pulse averaging mode. In this mode, a sequence of rapid fire ranges are taken and then averaged to improve the accuracy of the measurement</p>
<ul>
<li>Range: 0 255</li>
</ul>


<h2>Sensitivity threshold (RNGFND_WSP_THR)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Sets the system sensitivity. Larger values of THR represent higher sensitivity. The system may limit the maximum value of THR to prevent excessive false alarm rates based on settings made at the factory. Set to -1 for automatic threshold adjustments</p>
<ul>
<li>Range: -1 255</li>
</ul>


<h2>Baud rate (RNGFND_WSP_BAUD)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Desired baud rate</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Low Speed</td></tr>
<tr><td>1</td><td>High Speed</td></tr>
</table>
</ul>


<h1>RPM Parameters</h1>


<h2>RPM type (RPM_TYPE)</h2>

<p>What type of RPM sensor is connected</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>PX4-PWM</td></tr>
<tr><td>2</td><td>AUXPIN</td></tr>
</table>
</ul>


<h2>RPM scaling (RPM_SCALING)</h2>

<p>Scaling factor between sensor reading and RPM.</p>
<ul>
<li>Increment: 0.001</li>
</ul>


<h2>Maximum RPM (RPM_MAX)</h2>

<p>Maximum RPM to report</p>
<ul>
<li>Increment: 1</li>
</ul>


<h2>Minimum RPM (RPM_MIN)</h2>

<p>Minimum RPM to report</p>
<ul>
<li>Increment: 1</li>
</ul>


<h2>Minimum Quality (RPM_MIN_QUAL)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Minimum data quality to be used</p>
<ul>
<li>Increment: 0.1</li>
</ul>


<h2>Input pin number (RPM_PIN)</h2>

<p>Which pin to use</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>Disabled</td></tr>
<tr><td>50</td><td>PixhawkAUX1</td></tr>
<tr><td>51</td><td>PixhawkAUX2</td></tr>
<tr><td>52</td><td>PixhawkAUX3</td></tr>
<tr><td>53</td><td>PixhawkAUX4</td></tr>
<tr><td>54</td><td>PixhawkAUX5</td></tr>
<tr><td>55</td><td>PixhawkAUX6</td></tr>
</table>
</ul>


<h2>Second RPM type (RPM2_TYPE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>What type of RPM sensor is connected</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>PX4-PWM</td></tr>
<tr><td>2</td><td>AUXPIN</td></tr>
</table>
</ul>


<h2>RPM scaling (RPM2_SCALING)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Scaling factor between sensor reading and RPM.</p>
<ul>
<li>Increment: 0.001</li>
</ul>


<h2>RPM2 input pin number (RPM2_PIN)</h2>

<p>Which pin to use</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>Disabled</td></tr>
<tr><td>50</td><td>PixhawkAUX1</td></tr>
<tr><td>51</td><td>PixhawkAUX2</td></tr>
<tr><td>52</td><td>PixhawkAUX3</td></tr>
<tr><td>53</td><td>PixhawkAUX4</td></tr>
<tr><td>54</td><td>PixhawkAUX5</td></tr>
<tr><td>55</td><td>PixhawkAUX6</td></tr>
</table>
</ul>


<h1>RSSI_ Parameters</h1>


<h2>RSSI Type (RSSI_TYPE)</h2>

<p>Radio Receiver RSSI type. If your radio receiver supports RSSI of some kind, set it here, then set its associated RSSI_XXXXX parameters, if any.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>AnalogPin</td></tr>
<tr><td>2</td><td>RCChannelPwmValue</td></tr>
<tr><td>3</td><td>ReceiverProtocol</td></tr>
<tr><td>4</td><td>PWMInputPin</td></tr>
</table>
</ul>


<h2>Receiver RSSI sensing pin (RSSI_ANA_PIN)</h2>

<p>Pin used to read the RSSI voltage or PWM value</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>8</td><td>V5 Nano</td></tr>
<tr><td>11</td><td>Pixracer</td></tr>
<tr><td>13</td><td>Pixhawk ADC4</td></tr>
<tr><td>14</td><td>Pixhawk ADC3</td></tr>
<tr><td>15</td><td>Pixhawk ADC6</td></tr>
<tr><td>15</td><td>Pixhawk2 ADC</td></tr>
<tr><td>50</td><td>PixhawkAUX1</td></tr>
<tr><td>51</td><td>PixhawkAUX2</td></tr>
<tr><td>52</td><td>PixhawkAUX3</td></tr>
<tr><td>53</td><td>PixhawkAUX4</td></tr>
<tr><td>54</td><td>PixhawkAUX5</td></tr>
<tr><td>55</td><td>PixhawkAUX6</td></tr>
<tr><td>103</td><td>Pixhawk SBUS</td></tr>
</table>
</ul>


<h2>RSSI pin's lowest voltage (RSSI_PIN_LOW)</h2>

<p>RSSI pin's voltage received on the RSSI_ANA_PIN when the signal strength is the weakest. Some radio receivers put out inverted values so this value may be higher than RSSI_PIN_HIGH</p>
<ul>
<li>Range: 0 5.0</li>
<li>Increment: 0.01</li>
<li>Units: volt</li>
</ul>


<h2>RSSI pin's highest voltage (RSSI_PIN_HIGH)</h2>

<p>RSSI pin's voltage received on the RSSI_ANA_PIN when the signal strength is the strongest. Some radio receivers put out inverted values so this value may be lower than RSSI_PIN_LOW</p>
<ul>
<li>Range: 0 5.0</li>
<li>Increment: 0.01</li>
<li>Units: volt</li>
</ul>


<h2>Receiver RSSI channel number (RSSI_CHANNEL)</h2>

<p>The channel number where RSSI will be output by the radio receiver (5 and above).</p>
<ul>
<li>Range: 0 16</li>
</ul>


<h2>RSSI PWM low value (RSSI_CHAN_LOW)</h2>

<p>PWM value that the radio receiver will put on the RSSI_CHANNEL or RSSI_ANA_PIN when the signal strength is the weakest. Some radio receivers output inverted values so this value may be lower than RSSI_CHAN_HIGH</p>
<ul>
<li>Range: 0 2000</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Receiver RSSI PWM high value (RSSI_CHAN_HIGH)</h2>

<p>PWM value that the radio receiver will put on the RSSI_CHANNEL or RSSI_ANA_PIN when the signal strength is the strongest. Some radio receivers output inverted values so this value may be higher than RSSI_CHAN_LOW</p>
<ul>
<li>Range: 0 2000</li>
<li>Units: PWM in microseconds</li>
</ul>


<h1>SCHED_ Parameters</h1>


<h2>Scheduler debug level (SCHED_DEBUG)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Set to non-zero to enable scheduler debug messages. When set to show "Slips" the scheduler will display a message whenever a scheduled task is delayed due to too much CPU load. When set to ShowOverruns the scheduled will display a message whenever a task takes longer than the limit promised in the task table.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>2</td><td>ShowSlips</td></tr>
<tr><td>3</td><td>ShowOverruns</td></tr>
</table>
</ul>


<h2>Scheduling main loop rate (SCHED_LOOP_RATE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This controls the rate of the main control loop in Hz. This should only be changed by developers. This only takes effect on restart. Values over 400 are considered highly experimental.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>50</td><td>50Hz</td></tr>
<tr><td>100</td><td>100Hz</td></tr>
<tr><td>200</td><td>200Hz</td></tr>
<tr><td>250</td><td>250Hz</td></tr>
<tr><td>300</td><td>300Hz</td></tr>
<tr><td>400</td><td>400Hz</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h1>SERIAL Parameters</h1>


<h2>Serial0 baud rate (SERIAL0_BAUD)</h2>

<p>The baud rate used on the USB console. The APM2 can support all baudrates up to 115, and also can support 500. The PX4 can support rates of up to 1500. If you setup a rate you cannot support on APM2 and then can't connect to your board you should load a firmware from a different vehicle type. That will reset all your parameters to defaults.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>1</td><td>1200</td></tr>
<tr><td>2</td><td>2400</td></tr>
<tr><td>4</td><td>4800</td></tr>
<tr><td>9</td><td>9600</td></tr>
<tr><td>19</td><td>19200</td></tr>
<tr><td>38</td><td>38400</td></tr>
<tr><td>57</td><td>57600</td></tr>
<tr><td>111</td><td>111100</td></tr>
<tr><td>115</td><td>115200</td></tr>
<tr><td>460</td><td>460800</td></tr>
<tr><td>500</td><td>500000</td></tr>
<tr><td>921</td><td>921600</td></tr>
<tr><td>1500</td><td>1500000</td></tr>
</table>
</ul>


<h2>Console protocol selection (SERIAL0_PROTOCOL)</h2>

<p>Control what protocol to use on the console. </p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>1</td><td>MAVlink1</td></tr>
<tr><td> 2</td><td>MAVLink2</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Telem1 protocol selection (SERIAL1_PROTOCOL)</h2>

<p>Control what protocol to use on the Telem1 port. Note that the Frsky options require external converter hardware. See the wiki for details.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>None</td></tr>
<tr><td> 1</td><td>MAVLink1</td></tr>
<tr><td> 2</td><td>MAVLink2</td></tr>
<tr><td> 3</td><td>Frsky D</td></tr>
<tr><td> 4</td><td>Frsky SPort</td></tr>
<tr><td> 5</td><td>GPS</td></tr>
<tr><td> 7</td><td>Alexmos Gimbal Serial</td></tr>
<tr><td> 8</td><td>SToRM32 Gimbal Serial</td></tr>
<tr><td> 9</td><td>Rangefinder</td></tr>
<tr><td> 10</td><td>FrSky SPort Passthrough (OpenTX)</td></tr>
<tr><td> 11</td><td>Lidar360</td></tr>
<tr><td> 13</td><td>Beacon</td></tr>
<tr><td> 14</td><td>Volz servo out</td></tr>
<tr><td> 15</td><td>SBus servo out</td></tr>
<tr><td> 16</td><td>ESC Telemetry</td></tr>
<tr><td> 17</td><td>Devo Telemetry</td></tr>
<tr><td> 18</td><td>OpticalFlow</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Telem1 Baud Rate (SERIAL1_BAUD)</h2>

<p>The baud rate used on the Telem1 port. The APM2 can support all baudrates up to 115, and also can support 500. The PX4 can support rates of up to 1500. If you setup a rate you cannot support on APM2 and then can't connect to your board you should load a firmware from a different vehicle type. That will reset all your parameters to defaults.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>1</td><td>1200</td></tr>
<tr><td>2</td><td>2400</td></tr>
<tr><td>4</td><td>4800</td></tr>
<tr><td>9</td><td>9600</td></tr>
<tr><td>19</td><td>19200</td></tr>
<tr><td>38</td><td>38400</td></tr>
<tr><td>57</td><td>57600</td></tr>
<tr><td>111</td><td>111100</td></tr>
<tr><td>115</td><td>115200</td></tr>
<tr><td>500</td><td>500000</td></tr>
<tr><td>921</td><td>921600</td></tr>
<tr><td>1500</td><td>1500000</td></tr>
</table>
</ul>


<h2>Telemetry 2 protocol selection (SERIAL2_PROTOCOL)</h2>

<p>Control what protocol to use on the Telem2 port. Note that the Frsky options require external converter hardware. See the wiki for details.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>None</td></tr>
<tr><td> 1</td><td>MAVLink1</td></tr>
<tr><td> 2</td><td>MAVLink2</td></tr>
<tr><td> 3</td><td>Frsky D</td></tr>
<tr><td> 4</td><td>Frsky SPort</td></tr>
<tr><td> 5</td><td>GPS</td></tr>
<tr><td> 7</td><td>Alexmos Gimbal Serial</td></tr>
<tr><td> 8</td><td>SToRM32 Gimbal Serial</td></tr>
<tr><td> 9</td><td>Rangefinder</td></tr>
<tr><td> 10</td><td>FrSky SPort Passthrough (OpenTX)</td></tr>
<tr><td> 11</td><td>Lidar360</td></tr>
<tr><td> 13</td><td>Beacon</td></tr>
<tr><td> 14</td><td>Volz servo out</td></tr>
<tr><td> 15</td><td>SBus servo out</td></tr>
<tr><td> 16</td><td>ESC Telemetry</td></tr>
<tr><td> 17</td><td>Devo Telemetry</td></tr>
<tr><td> 18</td><td>OpticalFlow</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Telemetry 2 Baud Rate (SERIAL2_BAUD)</h2>

<p>The baud rate of the Telem2 port. The APM2 can support all baudrates up to 115, and also can support 500. The PX4 can support rates of up to 1500. If you setup a rate you cannot support on APM2 and then can't connect to your board you should load a firmware from a different vehicle type. That will reset all your parameters to defaults.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>1</td><td>1200</td></tr>
<tr><td>2</td><td>2400</td></tr>
<tr><td>4</td><td>4800</td></tr>
<tr><td>9</td><td>9600</td></tr>
<tr><td>19</td><td>19200</td></tr>
<tr><td>38</td><td>38400</td></tr>
<tr><td>57</td><td>57600</td></tr>
<tr><td>111</td><td>111100</td></tr>
<tr><td>115</td><td>115200</td></tr>
<tr><td>500</td><td>500000</td></tr>
<tr><td>921</td><td>921600</td></tr>
<tr><td>1500</td><td>1500000</td></tr>
</table>
</ul>


<h2>Serial 3 (GPS) protocol selection (SERIAL3_PROTOCOL)</h2>

<p>Control what protocol Serial 3 (GPS) should be used for. Note that the Frsky options require external converter hardware. See the wiki for details.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>None</td></tr>
<tr><td> 1</td><td>MAVLink1</td></tr>
<tr><td> 2</td><td>MAVLink2</td></tr>
<tr><td> 3</td><td>Frsky D</td></tr>
<tr><td> 4</td><td>Frsky SPort</td></tr>
<tr><td> 5</td><td>GPS</td></tr>
<tr><td> 7</td><td>Alexmos Gimbal Serial</td></tr>
<tr><td> 8</td><td>SToRM32 Gimbal Serial</td></tr>
<tr><td> 9</td><td>Rangefinder</td></tr>
<tr><td> 10</td><td>FrSky SPort Passthrough (OpenTX)</td></tr>
<tr><td> 11</td><td>Lidar360</td></tr>
<tr><td> 13</td><td>Beacon</td></tr>
<tr><td> 14</td><td>Volz servo out</td></tr>
<tr><td> 15</td><td>SBus servo out</td></tr>
<tr><td> 16</td><td>ESC Telemetry</td></tr>
<tr><td> 17</td><td>Devo Telemetry</td></tr>
<tr><td> 18</td><td>OpticalFlow</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Serial 3 (GPS) Baud Rate (SERIAL3_BAUD)</h2>

<p>The baud rate used for the Serial 3 (GPS). The APM2 can support all baudrates up to 115, and also can support 500. The PX4 can support rates of up to 1500. If you setup a rate you cannot support on APM2 and then can't connect to your board you should load a firmware from a different vehicle type. That will reset all your parameters to defaults.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>1</td><td>1200</td></tr>
<tr><td>2</td><td>2400</td></tr>
<tr><td>4</td><td>4800</td></tr>
<tr><td>9</td><td>9600</td></tr>
<tr><td>19</td><td>19200</td></tr>
<tr><td>38</td><td>38400</td></tr>
<tr><td>57</td><td>57600</td></tr>
<tr><td>111</td><td>111100</td></tr>
<tr><td>115</td><td>115200</td></tr>
<tr><td>500</td><td>500000</td></tr>
<tr><td>921</td><td>921600</td></tr>
<tr><td>1500</td><td>1500000</td></tr>
</table>
</ul>


<h2>Serial4 protocol selection (SERIAL4_PROTOCOL)</h2>

<p>Control what protocol Serial4 port should be used for. Note that the Frsky options require external converter hardware. See the wiki for details.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>None</td></tr>
<tr><td> 1</td><td>MAVLink1</td></tr>
<tr><td> 2</td><td>MAVLink2</td></tr>
<tr><td> 3</td><td>Frsky D</td></tr>
<tr><td> 4</td><td>Frsky SPort</td></tr>
<tr><td> 5</td><td>GPS</td></tr>
<tr><td> 7</td><td>Alexmos Gimbal Serial</td></tr>
<tr><td> 8</td><td>SToRM32 Gimbal Serial</td></tr>
<tr><td> 9</td><td>Rangefinder</td></tr>
<tr><td> 10</td><td>FrSky SPort Passthrough (OpenTX)</td></tr>
<tr><td> 11</td><td>Lidar360</td></tr>
<tr><td> 13</td><td>Beacon</td></tr>
<tr><td> 14</td><td>Volz servo out</td></tr>
<tr><td> 15</td><td>SBus servo out</td></tr>
<tr><td> 16</td><td>ESC Telemetry</td></tr>
<tr><td> 17</td><td>Devo Telemetry</td></tr>
<tr><td> 18</td><td>OpticalFlow</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Serial 4 Baud Rate (SERIAL4_BAUD)</h2>

<p>The baud rate used for Serial4. The APM2 can support all baudrates up to 115, and also can support 500. The PX4 can support rates of up to 1500. If you setup a rate you cannot support on APM2 and then can't connect to your board you should load a firmware from a different vehicle type. That will reset all your parameters to defaults.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>1</td><td>1200</td></tr>
<tr><td>2</td><td>2400</td></tr>
<tr><td>4</td><td>4800</td></tr>
<tr><td>9</td><td>9600</td></tr>
<tr><td>19</td><td>19200</td></tr>
<tr><td>38</td><td>38400</td></tr>
<tr><td>57</td><td>57600</td></tr>
<tr><td>111</td><td>111100</td></tr>
<tr><td>115</td><td>115200</td></tr>
<tr><td>500</td><td>500000</td></tr>
<tr><td>921</td><td>921600</td></tr>
<tr><td>1500</td><td>1500000</td></tr>
</table>
</ul>


<h2>Serial5 protocol selection (SERIAL5_PROTOCOL)</h2>

<p>Control what protocol Serial5 port should be used for. Note that the Frsky options require external converter hardware. See the wiki for details.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>None</td></tr>
<tr><td> 1</td><td>MAVLink1</td></tr>
<tr><td> 2</td><td>MAVLink2</td></tr>
<tr><td> 3</td><td>Frsky D</td></tr>
<tr><td> 4</td><td>Frsky SPort</td></tr>
<tr><td> 5</td><td>GPS</td></tr>
<tr><td> 7</td><td>Alexmos Gimbal Serial</td></tr>
<tr><td> 8</td><td>SToRM32 Gimbal Serial</td></tr>
<tr><td> 9</td><td>Rangefinder</td></tr>
<tr><td> 10</td><td>FrSky SPort Passthrough (OpenTX)</td></tr>
<tr><td> 11</td><td>Lidar360</td></tr>
<tr><td> 13</td><td>Beacon</td></tr>
<tr><td> 14</td><td>Volz servo out</td></tr>
<tr><td> 15</td><td>SBus servo out</td></tr>
<tr><td> 16</td><td>ESC Telemetry</td></tr>
<tr><td> 17</td><td>Devo Telemetry</td></tr>
<tr><td> 18</td><td>OpticalFlow</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Serial 5 Baud Rate (SERIAL5_BAUD)</h2>

<p>The baud rate used for Serial5. The APM2 can support all baudrates up to 115, and also can support 500. The PX4 can support rates of up to 1500. If you setup a rate you cannot support on APM2 and then can't connect to your board you should load a firmware from a different vehicle type. That will reset all your parameters to defaults.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>1</td><td>1200</td></tr>
<tr><td>2</td><td>2400</td></tr>
<tr><td>4</td><td>4800</td></tr>
<tr><td>9</td><td>9600</td></tr>
<tr><td>19</td><td>19200</td></tr>
<tr><td>38</td><td>38400</td></tr>
<tr><td>57</td><td>57600</td></tr>
<tr><td>111</td><td>111100</td></tr>
<tr><td>115</td><td>115200</td></tr>
<tr><td>500</td><td>500000</td></tr>
<tr><td>921</td><td>921600</td></tr>
<tr><td>1500</td><td>1500000</td></tr>
</table>
</ul>


<h2>Serial6 protocol selection (SERIAL6_PROTOCOL)</h2>

<p>Control what protocol Serial6 port should be used for. Note that the Frsky options require external converter hardware. See the wiki for details.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>None</td></tr>
<tr><td> 1</td><td>MAVLink1</td></tr>
<tr><td> 2</td><td>MAVLink2</td></tr>
<tr><td> 3</td><td>Frsky D</td></tr>
<tr><td> 4</td><td>Frsky SPort</td></tr>
<tr><td> 5</td><td>GPS</td></tr>
<tr><td> 7</td><td>Alexmos Gimbal Serial</td></tr>
<tr><td> 8</td><td>SToRM32 Gimbal Serial</td></tr>
<tr><td> 9</td><td>Rangefinder</td></tr>
<tr><td> 10</td><td>FrSky SPort Passthrough (OpenTX)</td></tr>
<tr><td> 11</td><td>Lidar360</td></tr>
<tr><td> 13</td><td>Beacon</td></tr>
<tr><td> 14</td><td>Volz servo out</td></tr>
<tr><td> 15</td><td>SBus servo out</td></tr>
<tr><td> 16</td><td>ESC Telemetry</td></tr>
<tr><td> 17</td><td>Devo Telemetry</td></tr>
<tr><td> 18</td><td>OpticalFlow</td></tr>
</table>
<li>RebootRequired: True</li>
</ul>


<h2>Serial 6 Baud Rate (SERIAL6_BAUD)</h2>

<p>The baud rate used for Serial6. The APM2 can support all baudrates up to 115, and also can support 500. The PX4 can support rates of up to 1500. If you setup a rate you cannot support on APM2 and then can't connect to your board you should load a firmware from a different vehicle type. That will reset all your parameters to defaults.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>1</td><td>1200</td></tr>
<tr><td>2</td><td>2400</td></tr>
<tr><td>4</td><td>4800</td></tr>
<tr><td>9</td><td>9600</td></tr>
<tr><td>19</td><td>19200</td></tr>
<tr><td>38</td><td>38400</td></tr>
<tr><td>57</td><td>57600</td></tr>
<tr><td>111</td><td>111100</td></tr>
<tr><td>115</td><td>115200</td></tr>
<tr><td>500</td><td>500000</td></tr>
<tr><td>921</td><td>921600</td></tr>
<tr><td>1500</td><td>1500000</td></tr>
</table>
</ul>


<h1>SERVO Parameters</h1>


<h2>Automatic servo trim (SERVO_AUTO_TRIM)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This enables automatic servo trim in flight. Servos will be trimed in stabilized flight modes when the aircraft is close to level. Changes to servo trim will be saved every 10 seconds and will persist between flights.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disable</td></tr>
<tr><td>1</td><td>Enable</td></tr>
</table>
</ul>


<h2>Servo default output rate (SERVO_RATE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the default output rate in Hz for all outputs.</p>
<ul>
<li>Range: 25 400</li>
<li>Units: hertz</li>
</ul>


<h1>SERVO10_ Parameters</h1>


<h2>Minimum PWM (SERVO10_MIN)</h2>

<p>minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 500 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Maximum PWM (SERVO10_MAX)</h2>

<p>maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Trim PWM (SERVO10_TRIM)</h2>

<p>Trim PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Servo reverse (SERVO10_REVERSED)</h2>

<p>Reverse servo operation. Set to 0 for normal operation. Set to 1 to reverse this output channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>Servo output function (SERVO10_FUNCTION)</h2>

<p>Function assigned to this servo. Seeing this to Disabled(0) will setup this output for control by auto missions or MAVLink servo set commands. any other value will enable the corresponding function</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>RCPassThru</td></tr>
<tr><td>2</td><td>Flap</td></tr>
<tr><td>3</td><td>Flap_auto</td></tr>
<tr><td>4</td><td>Aileron</td></tr>
<tr><td>6</td><td>mount_pan</td></tr>
<tr><td>7</td><td>mount_tilt</td></tr>
<tr><td>8</td><td>mount_roll</td></tr>
<tr><td>9</td><td>mount_open</td></tr>
<tr><td>10</td><td>camera_trigger</td></tr>
<tr><td>11</td><td>release</td></tr>
<tr><td>12</td><td>mount2_pan</td></tr>
<tr><td>13</td><td>mount2_tilt</td></tr>
<tr><td>14</td><td>mount2_roll</td></tr>
<tr><td>15</td><td>mount2_open</td></tr>
<tr><td>16</td><td>DifferentialSpoilerLeft1</td></tr>
<tr><td>17</td><td>DifferentialSpoilerRight1</td></tr>
<tr><td>86</td><td>DifferentialSpoilerLeft2</td></tr>
<tr><td>87</td><td>DifferentialSpoilerRight2</td></tr>
<tr><td>19</td><td>Elevator</td></tr>
<tr><td>21</td><td>Rudder</td></tr>
<tr><td>24</td><td>FlaperonLeft</td></tr>
<tr><td>25</td><td>FlaperonRight</td></tr>
<tr><td>26</td><td>GroundSteering</td></tr>
<tr><td>27</td><td>Parachute</td></tr>
<tr><td>28</td><td>EPM</td></tr>
<tr><td>29</td><td>LandingGear</td></tr>
<tr><td>30</td><td>EngineRunEnable</td></tr>
<tr><td>31</td><td>HeliThrottle</td></tr>
<tr><td>32</td><td>HeliThrottle2</td></tr>
<tr><td>33</td><td>Motor1</td></tr>
<tr><td>34</td><td>Motor2</td></tr>
<tr><td>35</td><td>Motor3</td></tr>
<tr><td>36</td><td>Motor4</td></tr>
<tr><td>37</td><td>Motor5</td></tr>
<tr><td>38</td><td>Motor6</td></tr>
<tr><td>39</td><td>Motor7</td></tr>
<tr><td>40</td><td>Motor8</td></tr>
<tr><td>41</td><td>MotorTilt</td></tr>
<tr><td>51</td><td>RCIN1</td></tr>
<tr><td>52</td><td>RCIN2</td></tr>
<tr><td>53</td><td>RCIN3</td></tr>
<tr><td>54</td><td>RCIN4</td></tr>
<tr><td>55</td><td>RCIN5</td></tr>
<tr><td>56</td><td>RCIN6</td></tr>
<tr><td>57</td><td>RCIN7</td></tr>
<tr><td>58</td><td>RCIN8</td></tr>
<tr><td>59</td><td>RCIN9</td></tr>
<tr><td>60</td><td>RCIN10</td></tr>
<tr><td>61</td><td>RCIN11</td></tr>
<tr><td>62</td><td>RCIN12</td></tr>
<tr><td>63</td><td>RCIN13</td></tr>
<tr><td>64</td><td>RCIN14</td></tr>
<tr><td>65</td><td>RCIN15</td></tr>
<tr><td>66</td><td>RCIN16</td></tr>
<tr><td>67</td><td>Ignition</td></tr>
<tr><td>68</td><td>Choke</td></tr>
<tr><td>69</td><td>Starter</td></tr>
<tr><td>70</td><td>Throttle</td></tr>
<tr><td>71</td><td>TrackerYaw</td></tr>
<tr><td>72</td><td>TrackerPitch</td></tr>
<tr><td>73</td><td>ThrottleLeft</td></tr>
<tr><td>74</td><td>ThrottleRight</td></tr>
<tr><td>75</td><td>tiltMotorLeft</td></tr>
<tr><td>76</td><td>tiltMotorRight</td></tr>
<tr><td>77</td><td>ElevonLeft</td></tr>
<tr><td>78</td><td>ElevonRight</td></tr>
<tr><td>79</td><td>VTailLeft</td></tr>
<tr><td>80</td><td>VTailRight</td></tr>
<tr><td>81</td><td>BoostThrottle</td></tr>
<tr><td>82</td><td>Motor9</td></tr>
<tr><td>83</td><td>Motor10</td></tr>
<tr><td>84</td><td>Motor11</td></tr>
<tr><td>85</td><td>Motor12</td></tr>
<tr><td>88</td><td>Winch</td></tr>
</table>
</ul>


<h1>SERVO11_ Parameters</h1>


<h2>Minimum PWM (SERVO11_MIN)</h2>

<p>minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 500 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Maximum PWM (SERVO11_MAX)</h2>

<p>maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Trim PWM (SERVO11_TRIM)</h2>

<p>Trim PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Servo reverse (SERVO11_REVERSED)</h2>

<p>Reverse servo operation. Set to 0 for normal operation. Set to 1 to reverse this output channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>Servo output function (SERVO11_FUNCTION)</h2>

<p>Function assigned to this servo. Seeing this to Disabled(0) will setup this output for control by auto missions or MAVLink servo set commands. any other value will enable the corresponding function</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>RCPassThru</td></tr>
<tr><td>2</td><td>Flap</td></tr>
<tr><td>3</td><td>Flap_auto</td></tr>
<tr><td>4</td><td>Aileron</td></tr>
<tr><td>6</td><td>mount_pan</td></tr>
<tr><td>7</td><td>mount_tilt</td></tr>
<tr><td>8</td><td>mount_roll</td></tr>
<tr><td>9</td><td>mount_open</td></tr>
<tr><td>10</td><td>camera_trigger</td></tr>
<tr><td>11</td><td>release</td></tr>
<tr><td>12</td><td>mount2_pan</td></tr>
<tr><td>13</td><td>mount2_tilt</td></tr>
<tr><td>14</td><td>mount2_roll</td></tr>
<tr><td>15</td><td>mount2_open</td></tr>
<tr><td>16</td><td>DifferentialSpoilerLeft1</td></tr>
<tr><td>17</td><td>DifferentialSpoilerRight1</td></tr>
<tr><td>86</td><td>DifferentialSpoilerLeft2</td></tr>
<tr><td>87</td><td>DifferentialSpoilerRight2</td></tr>
<tr><td>19</td><td>Elevator</td></tr>
<tr><td>21</td><td>Rudder</td></tr>
<tr><td>24</td><td>FlaperonLeft</td></tr>
<tr><td>25</td><td>FlaperonRight</td></tr>
<tr><td>26</td><td>GroundSteering</td></tr>
<tr><td>27</td><td>Parachute</td></tr>
<tr><td>28</td><td>EPM</td></tr>
<tr><td>29</td><td>LandingGear</td></tr>
<tr><td>30</td><td>EngineRunEnable</td></tr>
<tr><td>31</td><td>HeliThrottle</td></tr>
<tr><td>32</td><td>HeliThrottle2</td></tr>
<tr><td>33</td><td>Motor1</td></tr>
<tr><td>34</td><td>Motor2</td></tr>
<tr><td>35</td><td>Motor3</td></tr>
<tr><td>36</td><td>Motor4</td></tr>
<tr><td>37</td><td>Motor5</td></tr>
<tr><td>38</td><td>Motor6</td></tr>
<tr><td>39</td><td>Motor7</td></tr>
<tr><td>40</td><td>Motor8</td></tr>
<tr><td>41</td><td>MotorTilt</td></tr>
<tr><td>51</td><td>RCIN1</td></tr>
<tr><td>52</td><td>RCIN2</td></tr>
<tr><td>53</td><td>RCIN3</td></tr>
<tr><td>54</td><td>RCIN4</td></tr>
<tr><td>55</td><td>RCIN5</td></tr>
<tr><td>56</td><td>RCIN6</td></tr>
<tr><td>57</td><td>RCIN7</td></tr>
<tr><td>58</td><td>RCIN8</td></tr>
<tr><td>59</td><td>RCIN9</td></tr>
<tr><td>60</td><td>RCIN10</td></tr>
<tr><td>61</td><td>RCIN11</td></tr>
<tr><td>62</td><td>RCIN12</td></tr>
<tr><td>63</td><td>RCIN13</td></tr>
<tr><td>64</td><td>RCIN14</td></tr>
<tr><td>65</td><td>RCIN15</td></tr>
<tr><td>66</td><td>RCIN16</td></tr>
<tr><td>67</td><td>Ignition</td></tr>
<tr><td>68</td><td>Choke</td></tr>
<tr><td>69</td><td>Starter</td></tr>
<tr><td>70</td><td>Throttle</td></tr>
<tr><td>71</td><td>TrackerYaw</td></tr>
<tr><td>72</td><td>TrackerPitch</td></tr>
<tr><td>73</td><td>ThrottleLeft</td></tr>
<tr><td>74</td><td>ThrottleRight</td></tr>
<tr><td>75</td><td>tiltMotorLeft</td></tr>
<tr><td>76</td><td>tiltMotorRight</td></tr>
<tr><td>77</td><td>ElevonLeft</td></tr>
<tr><td>78</td><td>ElevonRight</td></tr>
<tr><td>79</td><td>VTailLeft</td></tr>
<tr><td>80</td><td>VTailRight</td></tr>
<tr><td>81</td><td>BoostThrottle</td></tr>
<tr><td>82</td><td>Motor9</td></tr>
<tr><td>83</td><td>Motor10</td></tr>
<tr><td>84</td><td>Motor11</td></tr>
<tr><td>85</td><td>Motor12</td></tr>
<tr><td>88</td><td>Winch</td></tr>
</table>
</ul>


<h1>SERVO12_ Parameters</h1>


<h2>Minimum PWM (SERVO12_MIN)</h2>

<p>minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 500 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Maximum PWM (SERVO12_MAX)</h2>

<p>maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Trim PWM (SERVO12_TRIM)</h2>

<p>Trim PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Servo reverse (SERVO12_REVERSED)</h2>

<p>Reverse servo operation. Set to 0 for normal operation. Set to 1 to reverse this output channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>Servo output function (SERVO12_FUNCTION)</h2>

<p>Function assigned to this servo. Seeing this to Disabled(0) will setup this output for control by auto missions or MAVLink servo set commands. any other value will enable the corresponding function</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>RCPassThru</td></tr>
<tr><td>2</td><td>Flap</td></tr>
<tr><td>3</td><td>Flap_auto</td></tr>
<tr><td>4</td><td>Aileron</td></tr>
<tr><td>6</td><td>mount_pan</td></tr>
<tr><td>7</td><td>mount_tilt</td></tr>
<tr><td>8</td><td>mount_roll</td></tr>
<tr><td>9</td><td>mount_open</td></tr>
<tr><td>10</td><td>camera_trigger</td></tr>
<tr><td>11</td><td>release</td></tr>
<tr><td>12</td><td>mount2_pan</td></tr>
<tr><td>13</td><td>mount2_tilt</td></tr>
<tr><td>14</td><td>mount2_roll</td></tr>
<tr><td>15</td><td>mount2_open</td></tr>
<tr><td>16</td><td>DifferentialSpoilerLeft1</td></tr>
<tr><td>17</td><td>DifferentialSpoilerRight1</td></tr>
<tr><td>86</td><td>DifferentialSpoilerLeft2</td></tr>
<tr><td>87</td><td>DifferentialSpoilerRight2</td></tr>
<tr><td>19</td><td>Elevator</td></tr>
<tr><td>21</td><td>Rudder</td></tr>
<tr><td>24</td><td>FlaperonLeft</td></tr>
<tr><td>25</td><td>FlaperonRight</td></tr>
<tr><td>26</td><td>GroundSteering</td></tr>
<tr><td>27</td><td>Parachute</td></tr>
<tr><td>28</td><td>EPM</td></tr>
<tr><td>29</td><td>LandingGear</td></tr>
<tr><td>30</td><td>EngineRunEnable</td></tr>
<tr><td>31</td><td>HeliThrottle</td></tr>
<tr><td>32</td><td>HeliThrottle2</td></tr>
<tr><td>33</td><td>Motor1</td></tr>
<tr><td>34</td><td>Motor2</td></tr>
<tr><td>35</td><td>Motor3</td></tr>
<tr><td>36</td><td>Motor4</td></tr>
<tr><td>37</td><td>Motor5</td></tr>
<tr><td>38</td><td>Motor6</td></tr>
<tr><td>39</td><td>Motor7</td></tr>
<tr><td>40</td><td>Motor8</td></tr>
<tr><td>41</td><td>MotorTilt</td></tr>
<tr><td>51</td><td>RCIN1</td></tr>
<tr><td>52</td><td>RCIN2</td></tr>
<tr><td>53</td><td>RCIN3</td></tr>
<tr><td>54</td><td>RCIN4</td></tr>
<tr><td>55</td><td>RCIN5</td></tr>
<tr><td>56</td><td>RCIN6</td></tr>
<tr><td>57</td><td>RCIN7</td></tr>
<tr><td>58</td><td>RCIN8</td></tr>
<tr><td>59</td><td>RCIN9</td></tr>
<tr><td>60</td><td>RCIN10</td></tr>
<tr><td>61</td><td>RCIN11</td></tr>
<tr><td>62</td><td>RCIN12</td></tr>
<tr><td>63</td><td>RCIN13</td></tr>
<tr><td>64</td><td>RCIN14</td></tr>
<tr><td>65</td><td>RCIN15</td></tr>
<tr><td>66</td><td>RCIN16</td></tr>
<tr><td>67</td><td>Ignition</td></tr>
<tr><td>68</td><td>Choke</td></tr>
<tr><td>69</td><td>Starter</td></tr>
<tr><td>70</td><td>Throttle</td></tr>
<tr><td>71</td><td>TrackerYaw</td></tr>
<tr><td>72</td><td>TrackerPitch</td></tr>
<tr><td>73</td><td>ThrottleLeft</td></tr>
<tr><td>74</td><td>ThrottleRight</td></tr>
<tr><td>75</td><td>tiltMotorLeft</td></tr>
<tr><td>76</td><td>tiltMotorRight</td></tr>
<tr><td>77</td><td>ElevonLeft</td></tr>
<tr><td>78</td><td>ElevonRight</td></tr>
<tr><td>79</td><td>VTailLeft</td></tr>
<tr><td>80</td><td>VTailRight</td></tr>
<tr><td>81</td><td>BoostThrottle</td></tr>
<tr><td>82</td><td>Motor9</td></tr>
<tr><td>83</td><td>Motor10</td></tr>
<tr><td>84</td><td>Motor11</td></tr>
<tr><td>85</td><td>Motor12</td></tr>
<tr><td>88</td><td>Winch</td></tr>
</table>
</ul>


<h1>SERVO13_ Parameters</h1>


<h2>Minimum PWM (SERVO13_MIN)</h2>

<p>minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 500 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Maximum PWM (SERVO13_MAX)</h2>

<p>maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Trim PWM (SERVO13_TRIM)</h2>

<p>Trim PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Servo reverse (SERVO13_REVERSED)</h2>

<p>Reverse servo operation. Set to 0 for normal operation. Set to 1 to reverse this output channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>Servo output function (SERVO13_FUNCTION)</h2>

<p>Function assigned to this servo. Seeing this to Disabled(0) will setup this output for control by auto missions or MAVLink servo set commands. any other value will enable the corresponding function</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>RCPassThru</td></tr>
<tr><td>2</td><td>Flap</td></tr>
<tr><td>3</td><td>Flap_auto</td></tr>
<tr><td>4</td><td>Aileron</td></tr>
<tr><td>6</td><td>mount_pan</td></tr>
<tr><td>7</td><td>mount_tilt</td></tr>
<tr><td>8</td><td>mount_roll</td></tr>
<tr><td>9</td><td>mount_open</td></tr>
<tr><td>10</td><td>camera_trigger</td></tr>
<tr><td>11</td><td>release</td></tr>
<tr><td>12</td><td>mount2_pan</td></tr>
<tr><td>13</td><td>mount2_tilt</td></tr>
<tr><td>14</td><td>mount2_roll</td></tr>
<tr><td>15</td><td>mount2_open</td></tr>
<tr><td>16</td><td>DifferentialSpoilerLeft1</td></tr>
<tr><td>17</td><td>DifferentialSpoilerRight1</td></tr>
<tr><td>86</td><td>DifferentialSpoilerLeft2</td></tr>
<tr><td>87</td><td>DifferentialSpoilerRight2</td></tr>
<tr><td>19</td><td>Elevator</td></tr>
<tr><td>21</td><td>Rudder</td></tr>
<tr><td>24</td><td>FlaperonLeft</td></tr>
<tr><td>25</td><td>FlaperonRight</td></tr>
<tr><td>26</td><td>GroundSteering</td></tr>
<tr><td>27</td><td>Parachute</td></tr>
<tr><td>28</td><td>EPM</td></tr>
<tr><td>29</td><td>LandingGear</td></tr>
<tr><td>30</td><td>EngineRunEnable</td></tr>
<tr><td>31</td><td>HeliThrottle</td></tr>
<tr><td>32</td><td>HeliThrottle2</td></tr>
<tr><td>33</td><td>Motor1</td></tr>
<tr><td>34</td><td>Motor2</td></tr>
<tr><td>35</td><td>Motor3</td></tr>
<tr><td>36</td><td>Motor4</td></tr>
<tr><td>37</td><td>Motor5</td></tr>
<tr><td>38</td><td>Motor6</td></tr>
<tr><td>39</td><td>Motor7</td></tr>
<tr><td>40</td><td>Motor8</td></tr>
<tr><td>41</td><td>MotorTilt</td></tr>
<tr><td>51</td><td>RCIN1</td></tr>
<tr><td>52</td><td>RCIN2</td></tr>
<tr><td>53</td><td>RCIN3</td></tr>
<tr><td>54</td><td>RCIN4</td></tr>
<tr><td>55</td><td>RCIN5</td></tr>
<tr><td>56</td><td>RCIN6</td></tr>
<tr><td>57</td><td>RCIN7</td></tr>
<tr><td>58</td><td>RCIN8</td></tr>
<tr><td>59</td><td>RCIN9</td></tr>
<tr><td>60</td><td>RCIN10</td></tr>
<tr><td>61</td><td>RCIN11</td></tr>
<tr><td>62</td><td>RCIN12</td></tr>
<tr><td>63</td><td>RCIN13</td></tr>
<tr><td>64</td><td>RCIN14</td></tr>
<tr><td>65</td><td>RCIN15</td></tr>
<tr><td>66</td><td>RCIN16</td></tr>
<tr><td>67</td><td>Ignition</td></tr>
<tr><td>68</td><td>Choke</td></tr>
<tr><td>69</td><td>Starter</td></tr>
<tr><td>70</td><td>Throttle</td></tr>
<tr><td>71</td><td>TrackerYaw</td></tr>
<tr><td>72</td><td>TrackerPitch</td></tr>
<tr><td>73</td><td>ThrottleLeft</td></tr>
<tr><td>74</td><td>ThrottleRight</td></tr>
<tr><td>75</td><td>tiltMotorLeft</td></tr>
<tr><td>76</td><td>tiltMotorRight</td></tr>
<tr><td>77</td><td>ElevonLeft</td></tr>
<tr><td>78</td><td>ElevonRight</td></tr>
<tr><td>79</td><td>VTailLeft</td></tr>
<tr><td>80</td><td>VTailRight</td></tr>
<tr><td>81</td><td>BoostThrottle</td></tr>
<tr><td>82</td><td>Motor9</td></tr>
<tr><td>83</td><td>Motor10</td></tr>
<tr><td>84</td><td>Motor11</td></tr>
<tr><td>85</td><td>Motor12</td></tr>
<tr><td>88</td><td>Winch</td></tr>
</table>
</ul>


<h1>SERVO14_ Parameters</h1>


<h2>Minimum PWM (SERVO14_MIN)</h2>

<p>minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 500 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Maximum PWM (SERVO14_MAX)</h2>

<p>maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Trim PWM (SERVO14_TRIM)</h2>

<p>Trim PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Servo reverse (SERVO14_REVERSED)</h2>

<p>Reverse servo operation. Set to 0 for normal operation. Set to 1 to reverse this output channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>Servo output function (SERVO14_FUNCTION)</h2>

<p>Function assigned to this servo. Seeing this to Disabled(0) will setup this output for control by auto missions or MAVLink servo set commands. any other value will enable the corresponding function</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>RCPassThru</td></tr>
<tr><td>2</td><td>Flap</td></tr>
<tr><td>3</td><td>Flap_auto</td></tr>
<tr><td>4</td><td>Aileron</td></tr>
<tr><td>6</td><td>mount_pan</td></tr>
<tr><td>7</td><td>mount_tilt</td></tr>
<tr><td>8</td><td>mount_roll</td></tr>
<tr><td>9</td><td>mount_open</td></tr>
<tr><td>10</td><td>camera_trigger</td></tr>
<tr><td>11</td><td>release</td></tr>
<tr><td>12</td><td>mount2_pan</td></tr>
<tr><td>13</td><td>mount2_tilt</td></tr>
<tr><td>14</td><td>mount2_roll</td></tr>
<tr><td>15</td><td>mount2_open</td></tr>
<tr><td>16</td><td>DifferentialSpoilerLeft1</td></tr>
<tr><td>17</td><td>DifferentialSpoilerRight1</td></tr>
<tr><td>86</td><td>DifferentialSpoilerLeft2</td></tr>
<tr><td>87</td><td>DifferentialSpoilerRight2</td></tr>
<tr><td>19</td><td>Elevator</td></tr>
<tr><td>21</td><td>Rudder</td></tr>
<tr><td>24</td><td>FlaperonLeft</td></tr>
<tr><td>25</td><td>FlaperonRight</td></tr>
<tr><td>26</td><td>GroundSteering</td></tr>
<tr><td>27</td><td>Parachute</td></tr>
<tr><td>28</td><td>EPM</td></tr>
<tr><td>29</td><td>LandingGear</td></tr>
<tr><td>30</td><td>EngineRunEnable</td></tr>
<tr><td>31</td><td>HeliThrottle</td></tr>
<tr><td>32</td><td>HeliThrottle2</td></tr>
<tr><td>33</td><td>Motor1</td></tr>
<tr><td>34</td><td>Motor2</td></tr>
<tr><td>35</td><td>Motor3</td></tr>
<tr><td>36</td><td>Motor4</td></tr>
<tr><td>37</td><td>Motor5</td></tr>
<tr><td>38</td><td>Motor6</td></tr>
<tr><td>39</td><td>Motor7</td></tr>
<tr><td>40</td><td>Motor8</td></tr>
<tr><td>41</td><td>MotorTilt</td></tr>
<tr><td>51</td><td>RCIN1</td></tr>
<tr><td>52</td><td>RCIN2</td></tr>
<tr><td>53</td><td>RCIN3</td></tr>
<tr><td>54</td><td>RCIN4</td></tr>
<tr><td>55</td><td>RCIN5</td></tr>
<tr><td>56</td><td>RCIN6</td></tr>
<tr><td>57</td><td>RCIN7</td></tr>
<tr><td>58</td><td>RCIN8</td></tr>
<tr><td>59</td><td>RCIN9</td></tr>
<tr><td>60</td><td>RCIN10</td></tr>
<tr><td>61</td><td>RCIN11</td></tr>
<tr><td>62</td><td>RCIN12</td></tr>
<tr><td>63</td><td>RCIN13</td></tr>
<tr><td>64</td><td>RCIN14</td></tr>
<tr><td>65</td><td>RCIN15</td></tr>
<tr><td>66</td><td>RCIN16</td></tr>
<tr><td>67</td><td>Ignition</td></tr>
<tr><td>68</td><td>Choke</td></tr>
<tr><td>69</td><td>Starter</td></tr>
<tr><td>70</td><td>Throttle</td></tr>
<tr><td>71</td><td>TrackerYaw</td></tr>
<tr><td>72</td><td>TrackerPitch</td></tr>
<tr><td>73</td><td>ThrottleLeft</td></tr>
<tr><td>74</td><td>ThrottleRight</td></tr>
<tr><td>75</td><td>tiltMotorLeft</td></tr>
<tr><td>76</td><td>tiltMotorRight</td></tr>
<tr><td>77</td><td>ElevonLeft</td></tr>
<tr><td>78</td><td>ElevonRight</td></tr>
<tr><td>79</td><td>VTailLeft</td></tr>
<tr><td>80</td><td>VTailRight</td></tr>
<tr><td>81</td><td>BoostThrottle</td></tr>
<tr><td>82</td><td>Motor9</td></tr>
<tr><td>83</td><td>Motor10</td></tr>
<tr><td>84</td><td>Motor11</td></tr>
<tr><td>85</td><td>Motor12</td></tr>
<tr><td>88</td><td>Winch</td></tr>
</table>
</ul>


<h1>SERVO15_ Parameters</h1>


<h2>Minimum PWM (SERVO15_MIN)</h2>

<p>minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 500 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Maximum PWM (SERVO15_MAX)</h2>

<p>maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Trim PWM (SERVO15_TRIM)</h2>

<p>Trim PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Servo reverse (SERVO15_REVERSED)</h2>

<p>Reverse servo operation. Set to 0 for normal operation. Set to 1 to reverse this output channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>Servo output function (SERVO15_FUNCTION)</h2>

<p>Function assigned to this servo. Seeing this to Disabled(0) will setup this output for control by auto missions or MAVLink servo set commands. any other value will enable the corresponding function</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>RCPassThru</td></tr>
<tr><td>2</td><td>Flap</td></tr>
<tr><td>3</td><td>Flap_auto</td></tr>
<tr><td>4</td><td>Aileron</td></tr>
<tr><td>6</td><td>mount_pan</td></tr>
<tr><td>7</td><td>mount_tilt</td></tr>
<tr><td>8</td><td>mount_roll</td></tr>
<tr><td>9</td><td>mount_open</td></tr>
<tr><td>10</td><td>camera_trigger</td></tr>
<tr><td>11</td><td>release</td></tr>
<tr><td>12</td><td>mount2_pan</td></tr>
<tr><td>13</td><td>mount2_tilt</td></tr>
<tr><td>14</td><td>mount2_roll</td></tr>
<tr><td>15</td><td>mount2_open</td></tr>
<tr><td>16</td><td>DifferentialSpoilerLeft1</td></tr>
<tr><td>17</td><td>DifferentialSpoilerRight1</td></tr>
<tr><td>86</td><td>DifferentialSpoilerLeft2</td></tr>
<tr><td>87</td><td>DifferentialSpoilerRight2</td></tr>
<tr><td>19</td><td>Elevator</td></tr>
<tr><td>21</td><td>Rudder</td></tr>
<tr><td>24</td><td>FlaperonLeft</td></tr>
<tr><td>25</td><td>FlaperonRight</td></tr>
<tr><td>26</td><td>GroundSteering</td></tr>
<tr><td>27</td><td>Parachute</td></tr>
<tr><td>28</td><td>EPM</td></tr>
<tr><td>29</td><td>LandingGear</td></tr>
<tr><td>30</td><td>EngineRunEnable</td></tr>
<tr><td>31</td><td>HeliThrottle</td></tr>
<tr><td>32</td><td>HeliThrottle2</td></tr>
<tr><td>33</td><td>Motor1</td></tr>
<tr><td>34</td><td>Motor2</td></tr>
<tr><td>35</td><td>Motor3</td></tr>
<tr><td>36</td><td>Motor4</td></tr>
<tr><td>37</td><td>Motor5</td></tr>
<tr><td>38</td><td>Motor6</td></tr>
<tr><td>39</td><td>Motor7</td></tr>
<tr><td>40</td><td>Motor8</td></tr>
<tr><td>41</td><td>MotorTilt</td></tr>
<tr><td>51</td><td>RCIN1</td></tr>
<tr><td>52</td><td>RCIN2</td></tr>
<tr><td>53</td><td>RCIN3</td></tr>
<tr><td>54</td><td>RCIN4</td></tr>
<tr><td>55</td><td>RCIN5</td></tr>
<tr><td>56</td><td>RCIN6</td></tr>
<tr><td>57</td><td>RCIN7</td></tr>
<tr><td>58</td><td>RCIN8</td></tr>
<tr><td>59</td><td>RCIN9</td></tr>
<tr><td>60</td><td>RCIN10</td></tr>
<tr><td>61</td><td>RCIN11</td></tr>
<tr><td>62</td><td>RCIN12</td></tr>
<tr><td>63</td><td>RCIN13</td></tr>
<tr><td>64</td><td>RCIN14</td></tr>
<tr><td>65</td><td>RCIN15</td></tr>
<tr><td>66</td><td>RCIN16</td></tr>
<tr><td>67</td><td>Ignition</td></tr>
<tr><td>68</td><td>Choke</td></tr>
<tr><td>69</td><td>Starter</td></tr>
<tr><td>70</td><td>Throttle</td></tr>
<tr><td>71</td><td>TrackerYaw</td></tr>
<tr><td>72</td><td>TrackerPitch</td></tr>
<tr><td>73</td><td>ThrottleLeft</td></tr>
<tr><td>74</td><td>ThrottleRight</td></tr>
<tr><td>75</td><td>tiltMotorLeft</td></tr>
<tr><td>76</td><td>tiltMotorRight</td></tr>
<tr><td>77</td><td>ElevonLeft</td></tr>
<tr><td>78</td><td>ElevonRight</td></tr>
<tr><td>79</td><td>VTailLeft</td></tr>
<tr><td>80</td><td>VTailRight</td></tr>
<tr><td>81</td><td>BoostThrottle</td></tr>
<tr><td>82</td><td>Motor9</td></tr>
<tr><td>83</td><td>Motor10</td></tr>
<tr><td>84</td><td>Motor11</td></tr>
<tr><td>85</td><td>Motor12</td></tr>
<tr><td>88</td><td>Winch</td></tr>
</table>
</ul>


<h1>SERVO16_ Parameters</h1>


<h2>Minimum PWM (SERVO16_MIN)</h2>

<p>minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 500 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Maximum PWM (SERVO16_MAX)</h2>

<p>maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Trim PWM (SERVO16_TRIM)</h2>

<p>Trim PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Servo reverse (SERVO16_REVERSED)</h2>

<p>Reverse servo operation. Set to 0 for normal operation. Set to 1 to reverse this output channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>Servo output function (SERVO16_FUNCTION)</h2>

<p>Function assigned to this servo. Seeing this to Disabled(0) will setup this output for control by auto missions or MAVLink servo set commands. any other value will enable the corresponding function</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>RCPassThru</td></tr>
<tr><td>2</td><td>Flap</td></tr>
<tr><td>3</td><td>Flap_auto</td></tr>
<tr><td>4</td><td>Aileron</td></tr>
<tr><td>6</td><td>mount_pan</td></tr>
<tr><td>7</td><td>mount_tilt</td></tr>
<tr><td>8</td><td>mount_roll</td></tr>
<tr><td>9</td><td>mount_open</td></tr>
<tr><td>10</td><td>camera_trigger</td></tr>
<tr><td>11</td><td>release</td></tr>
<tr><td>12</td><td>mount2_pan</td></tr>
<tr><td>13</td><td>mount2_tilt</td></tr>
<tr><td>14</td><td>mount2_roll</td></tr>
<tr><td>15</td><td>mount2_open</td></tr>
<tr><td>16</td><td>DifferentialSpoilerLeft1</td></tr>
<tr><td>17</td><td>DifferentialSpoilerRight1</td></tr>
<tr><td>86</td><td>DifferentialSpoilerLeft2</td></tr>
<tr><td>87</td><td>DifferentialSpoilerRight2</td></tr>
<tr><td>19</td><td>Elevator</td></tr>
<tr><td>21</td><td>Rudder</td></tr>
<tr><td>24</td><td>FlaperonLeft</td></tr>
<tr><td>25</td><td>FlaperonRight</td></tr>
<tr><td>26</td><td>GroundSteering</td></tr>
<tr><td>27</td><td>Parachute</td></tr>
<tr><td>28</td><td>EPM</td></tr>
<tr><td>29</td><td>LandingGear</td></tr>
<tr><td>30</td><td>EngineRunEnable</td></tr>
<tr><td>31</td><td>HeliThrottle</td></tr>
<tr><td>32</td><td>HeliThrottle2</td></tr>
<tr><td>33</td><td>Motor1</td></tr>
<tr><td>34</td><td>Motor2</td></tr>
<tr><td>35</td><td>Motor3</td></tr>
<tr><td>36</td><td>Motor4</td></tr>
<tr><td>37</td><td>Motor5</td></tr>
<tr><td>38</td><td>Motor6</td></tr>
<tr><td>39</td><td>Motor7</td></tr>
<tr><td>40</td><td>Motor8</td></tr>
<tr><td>41</td><td>MotorTilt</td></tr>
<tr><td>51</td><td>RCIN1</td></tr>
<tr><td>52</td><td>RCIN2</td></tr>
<tr><td>53</td><td>RCIN3</td></tr>
<tr><td>54</td><td>RCIN4</td></tr>
<tr><td>55</td><td>RCIN5</td></tr>
<tr><td>56</td><td>RCIN6</td></tr>
<tr><td>57</td><td>RCIN7</td></tr>
<tr><td>58</td><td>RCIN8</td></tr>
<tr><td>59</td><td>RCIN9</td></tr>
<tr><td>60</td><td>RCIN10</td></tr>
<tr><td>61</td><td>RCIN11</td></tr>
<tr><td>62</td><td>RCIN12</td></tr>
<tr><td>63</td><td>RCIN13</td></tr>
<tr><td>64</td><td>RCIN14</td></tr>
<tr><td>65</td><td>RCIN15</td></tr>
<tr><td>66</td><td>RCIN16</td></tr>
<tr><td>67</td><td>Ignition</td></tr>
<tr><td>68</td><td>Choke</td></tr>
<tr><td>69</td><td>Starter</td></tr>
<tr><td>70</td><td>Throttle</td></tr>
<tr><td>71</td><td>TrackerYaw</td></tr>
<tr><td>72</td><td>TrackerPitch</td></tr>
<tr><td>73</td><td>ThrottleLeft</td></tr>
<tr><td>74</td><td>ThrottleRight</td></tr>
<tr><td>75</td><td>tiltMotorLeft</td></tr>
<tr><td>76</td><td>tiltMotorRight</td></tr>
<tr><td>77</td><td>ElevonLeft</td></tr>
<tr><td>78</td><td>ElevonRight</td></tr>
<tr><td>79</td><td>VTailLeft</td></tr>
<tr><td>80</td><td>VTailRight</td></tr>
<tr><td>81</td><td>BoostThrottle</td></tr>
<tr><td>82</td><td>Motor9</td></tr>
<tr><td>83</td><td>Motor10</td></tr>
<tr><td>84</td><td>Motor11</td></tr>
<tr><td>85</td><td>Motor12</td></tr>
<tr><td>88</td><td>Winch</td></tr>
</table>
</ul>


<h1>SERVO1_ Parameters</h1>


<h2>Minimum PWM (SERVO1_MIN)</h2>

<p>minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 500 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Maximum PWM (SERVO1_MAX)</h2>

<p>maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Trim PWM (SERVO1_TRIM)</h2>

<p>Trim PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Servo reverse (SERVO1_REVERSED)</h2>

<p>Reverse servo operation. Set to 0 for normal operation. Set to 1 to reverse this output channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>Servo output function (SERVO1_FUNCTION)</h2>

<p>Function assigned to this servo. Seeing this to Disabled(0) will setup this output for control by auto missions or MAVLink servo set commands. any other value will enable the corresponding function</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>RCPassThru</td></tr>
<tr><td>2</td><td>Flap</td></tr>
<tr><td>3</td><td>Flap_auto</td></tr>
<tr><td>4</td><td>Aileron</td></tr>
<tr><td>6</td><td>mount_pan</td></tr>
<tr><td>7</td><td>mount_tilt</td></tr>
<tr><td>8</td><td>mount_roll</td></tr>
<tr><td>9</td><td>mount_open</td></tr>
<tr><td>10</td><td>camera_trigger</td></tr>
<tr><td>11</td><td>release</td></tr>
<tr><td>12</td><td>mount2_pan</td></tr>
<tr><td>13</td><td>mount2_tilt</td></tr>
<tr><td>14</td><td>mount2_roll</td></tr>
<tr><td>15</td><td>mount2_open</td></tr>
<tr><td>16</td><td>DifferentialSpoilerLeft1</td></tr>
<tr><td>17</td><td>DifferentialSpoilerRight1</td></tr>
<tr><td>86</td><td>DifferentialSpoilerLeft2</td></tr>
<tr><td>87</td><td>DifferentialSpoilerRight2</td></tr>
<tr><td>19</td><td>Elevator</td></tr>
<tr><td>21</td><td>Rudder</td></tr>
<tr><td>24</td><td>FlaperonLeft</td></tr>
<tr><td>25</td><td>FlaperonRight</td></tr>
<tr><td>26</td><td>GroundSteering</td></tr>
<tr><td>27</td><td>Parachute</td></tr>
<tr><td>28</td><td>EPM</td></tr>
<tr><td>29</td><td>LandingGear</td></tr>
<tr><td>30</td><td>EngineRunEnable</td></tr>
<tr><td>31</td><td>HeliThrottle</td></tr>
<tr><td>32</td><td>HeliThrottle2</td></tr>
<tr><td>33</td><td>Motor1</td></tr>
<tr><td>34</td><td>Motor2</td></tr>
<tr><td>35</td><td>Motor3</td></tr>
<tr><td>36</td><td>Motor4</td></tr>
<tr><td>37</td><td>Motor5</td></tr>
<tr><td>38</td><td>Motor6</td></tr>
<tr><td>39</td><td>Motor7</td></tr>
<tr><td>40</td><td>Motor8</td></tr>
<tr><td>41</td><td>MotorTilt</td></tr>
<tr><td>51</td><td>RCIN1</td></tr>
<tr><td>52</td><td>RCIN2</td></tr>
<tr><td>53</td><td>RCIN3</td></tr>
<tr><td>54</td><td>RCIN4</td></tr>
<tr><td>55</td><td>RCIN5</td></tr>
<tr><td>56</td><td>RCIN6</td></tr>
<tr><td>57</td><td>RCIN7</td></tr>
<tr><td>58</td><td>RCIN8</td></tr>
<tr><td>59</td><td>RCIN9</td></tr>
<tr><td>60</td><td>RCIN10</td></tr>
<tr><td>61</td><td>RCIN11</td></tr>
<tr><td>62</td><td>RCIN12</td></tr>
<tr><td>63</td><td>RCIN13</td></tr>
<tr><td>64</td><td>RCIN14</td></tr>
<tr><td>65</td><td>RCIN15</td></tr>
<tr><td>66</td><td>RCIN16</td></tr>
<tr><td>67</td><td>Ignition</td></tr>
<tr><td>68</td><td>Choke</td></tr>
<tr><td>69</td><td>Starter</td></tr>
<tr><td>70</td><td>Throttle</td></tr>
<tr><td>71</td><td>TrackerYaw</td></tr>
<tr><td>72</td><td>TrackerPitch</td></tr>
<tr><td>73</td><td>ThrottleLeft</td></tr>
<tr><td>74</td><td>ThrottleRight</td></tr>
<tr><td>75</td><td>tiltMotorLeft</td></tr>
<tr><td>76</td><td>tiltMotorRight</td></tr>
<tr><td>77</td><td>ElevonLeft</td></tr>
<tr><td>78</td><td>ElevonRight</td></tr>
<tr><td>79</td><td>VTailLeft</td></tr>
<tr><td>80</td><td>VTailRight</td></tr>
<tr><td>81</td><td>BoostThrottle</td></tr>
<tr><td>82</td><td>Motor9</td></tr>
<tr><td>83</td><td>Motor10</td></tr>
<tr><td>84</td><td>Motor11</td></tr>
<tr><td>85</td><td>Motor12</td></tr>
<tr><td>88</td><td>Winch</td></tr>
</table>
</ul>


<h1>SERVO2_ Parameters</h1>


<h2>Minimum PWM (SERVO2_MIN)</h2>

<p>minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 500 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Maximum PWM (SERVO2_MAX)</h2>

<p>maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Trim PWM (SERVO2_TRIM)</h2>

<p>Trim PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Servo reverse (SERVO2_REVERSED)</h2>

<p>Reverse servo operation. Set to 0 for normal operation. Set to 1 to reverse this output channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>Servo output function (SERVO2_FUNCTION)</h2>

<p>Function assigned to this servo. Seeing this to Disabled(0) will setup this output for control by auto missions or MAVLink servo set commands. any other value will enable the corresponding function</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>RCPassThru</td></tr>
<tr><td>2</td><td>Flap</td></tr>
<tr><td>3</td><td>Flap_auto</td></tr>
<tr><td>4</td><td>Aileron</td></tr>
<tr><td>6</td><td>mount_pan</td></tr>
<tr><td>7</td><td>mount_tilt</td></tr>
<tr><td>8</td><td>mount_roll</td></tr>
<tr><td>9</td><td>mount_open</td></tr>
<tr><td>10</td><td>camera_trigger</td></tr>
<tr><td>11</td><td>release</td></tr>
<tr><td>12</td><td>mount2_pan</td></tr>
<tr><td>13</td><td>mount2_tilt</td></tr>
<tr><td>14</td><td>mount2_roll</td></tr>
<tr><td>15</td><td>mount2_open</td></tr>
<tr><td>16</td><td>DifferentialSpoilerLeft1</td></tr>
<tr><td>17</td><td>DifferentialSpoilerRight1</td></tr>
<tr><td>86</td><td>DifferentialSpoilerLeft2</td></tr>
<tr><td>87</td><td>DifferentialSpoilerRight2</td></tr>
<tr><td>19</td><td>Elevator</td></tr>
<tr><td>21</td><td>Rudder</td></tr>
<tr><td>24</td><td>FlaperonLeft</td></tr>
<tr><td>25</td><td>FlaperonRight</td></tr>
<tr><td>26</td><td>GroundSteering</td></tr>
<tr><td>27</td><td>Parachute</td></tr>
<tr><td>28</td><td>EPM</td></tr>
<tr><td>29</td><td>LandingGear</td></tr>
<tr><td>30</td><td>EngineRunEnable</td></tr>
<tr><td>31</td><td>HeliThrottle</td></tr>
<tr><td>32</td><td>HeliThrottle2</td></tr>
<tr><td>33</td><td>Motor1</td></tr>
<tr><td>34</td><td>Motor2</td></tr>
<tr><td>35</td><td>Motor3</td></tr>
<tr><td>36</td><td>Motor4</td></tr>
<tr><td>37</td><td>Motor5</td></tr>
<tr><td>38</td><td>Motor6</td></tr>
<tr><td>39</td><td>Motor7</td></tr>
<tr><td>40</td><td>Motor8</td></tr>
<tr><td>41</td><td>MotorTilt</td></tr>
<tr><td>51</td><td>RCIN1</td></tr>
<tr><td>52</td><td>RCIN2</td></tr>
<tr><td>53</td><td>RCIN3</td></tr>
<tr><td>54</td><td>RCIN4</td></tr>
<tr><td>55</td><td>RCIN5</td></tr>
<tr><td>56</td><td>RCIN6</td></tr>
<tr><td>57</td><td>RCIN7</td></tr>
<tr><td>58</td><td>RCIN8</td></tr>
<tr><td>59</td><td>RCIN9</td></tr>
<tr><td>60</td><td>RCIN10</td></tr>
<tr><td>61</td><td>RCIN11</td></tr>
<tr><td>62</td><td>RCIN12</td></tr>
<tr><td>63</td><td>RCIN13</td></tr>
<tr><td>64</td><td>RCIN14</td></tr>
<tr><td>65</td><td>RCIN15</td></tr>
<tr><td>66</td><td>RCIN16</td></tr>
<tr><td>67</td><td>Ignition</td></tr>
<tr><td>68</td><td>Choke</td></tr>
<tr><td>69</td><td>Starter</td></tr>
<tr><td>70</td><td>Throttle</td></tr>
<tr><td>71</td><td>TrackerYaw</td></tr>
<tr><td>72</td><td>TrackerPitch</td></tr>
<tr><td>73</td><td>ThrottleLeft</td></tr>
<tr><td>74</td><td>ThrottleRight</td></tr>
<tr><td>75</td><td>tiltMotorLeft</td></tr>
<tr><td>76</td><td>tiltMotorRight</td></tr>
<tr><td>77</td><td>ElevonLeft</td></tr>
<tr><td>78</td><td>ElevonRight</td></tr>
<tr><td>79</td><td>VTailLeft</td></tr>
<tr><td>80</td><td>VTailRight</td></tr>
<tr><td>81</td><td>BoostThrottle</td></tr>
<tr><td>82</td><td>Motor9</td></tr>
<tr><td>83</td><td>Motor10</td></tr>
<tr><td>84</td><td>Motor11</td></tr>
<tr><td>85</td><td>Motor12</td></tr>
<tr><td>88</td><td>Winch</td></tr>
</table>
</ul>


<h1>SERVO3_ Parameters</h1>


<h2>Minimum PWM (SERVO3_MIN)</h2>

<p>minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 500 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Maximum PWM (SERVO3_MAX)</h2>

<p>maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Trim PWM (SERVO3_TRIM)</h2>

<p>Trim PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Servo reverse (SERVO3_REVERSED)</h2>

<p>Reverse servo operation. Set to 0 for normal operation. Set to 1 to reverse this output channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>Servo output function (SERVO3_FUNCTION)</h2>

<p>Function assigned to this servo. Seeing this to Disabled(0) will setup this output for control by auto missions or MAVLink servo set commands. any other value will enable the corresponding function</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>RCPassThru</td></tr>
<tr><td>2</td><td>Flap</td></tr>
<tr><td>3</td><td>Flap_auto</td></tr>
<tr><td>4</td><td>Aileron</td></tr>
<tr><td>6</td><td>mount_pan</td></tr>
<tr><td>7</td><td>mount_tilt</td></tr>
<tr><td>8</td><td>mount_roll</td></tr>
<tr><td>9</td><td>mount_open</td></tr>
<tr><td>10</td><td>camera_trigger</td></tr>
<tr><td>11</td><td>release</td></tr>
<tr><td>12</td><td>mount2_pan</td></tr>
<tr><td>13</td><td>mount2_tilt</td></tr>
<tr><td>14</td><td>mount2_roll</td></tr>
<tr><td>15</td><td>mount2_open</td></tr>
<tr><td>16</td><td>DifferentialSpoilerLeft1</td></tr>
<tr><td>17</td><td>DifferentialSpoilerRight1</td></tr>
<tr><td>86</td><td>DifferentialSpoilerLeft2</td></tr>
<tr><td>87</td><td>DifferentialSpoilerRight2</td></tr>
<tr><td>19</td><td>Elevator</td></tr>
<tr><td>21</td><td>Rudder</td></tr>
<tr><td>24</td><td>FlaperonLeft</td></tr>
<tr><td>25</td><td>FlaperonRight</td></tr>
<tr><td>26</td><td>GroundSteering</td></tr>
<tr><td>27</td><td>Parachute</td></tr>
<tr><td>28</td><td>EPM</td></tr>
<tr><td>29</td><td>LandingGear</td></tr>
<tr><td>30</td><td>EngineRunEnable</td></tr>
<tr><td>31</td><td>HeliThrottle</td></tr>
<tr><td>32</td><td>HeliThrottle2</td></tr>
<tr><td>33</td><td>Motor1</td></tr>
<tr><td>34</td><td>Motor2</td></tr>
<tr><td>35</td><td>Motor3</td></tr>
<tr><td>36</td><td>Motor4</td></tr>
<tr><td>37</td><td>Motor5</td></tr>
<tr><td>38</td><td>Motor6</td></tr>
<tr><td>39</td><td>Motor7</td></tr>
<tr><td>40</td><td>Motor8</td></tr>
<tr><td>41</td><td>MotorTilt</td></tr>
<tr><td>51</td><td>RCIN1</td></tr>
<tr><td>52</td><td>RCIN2</td></tr>
<tr><td>53</td><td>RCIN3</td></tr>
<tr><td>54</td><td>RCIN4</td></tr>
<tr><td>55</td><td>RCIN5</td></tr>
<tr><td>56</td><td>RCIN6</td></tr>
<tr><td>57</td><td>RCIN7</td></tr>
<tr><td>58</td><td>RCIN8</td></tr>
<tr><td>59</td><td>RCIN9</td></tr>
<tr><td>60</td><td>RCIN10</td></tr>
<tr><td>61</td><td>RCIN11</td></tr>
<tr><td>62</td><td>RCIN12</td></tr>
<tr><td>63</td><td>RCIN13</td></tr>
<tr><td>64</td><td>RCIN14</td></tr>
<tr><td>65</td><td>RCIN15</td></tr>
<tr><td>66</td><td>RCIN16</td></tr>
<tr><td>67</td><td>Ignition</td></tr>
<tr><td>68</td><td>Choke</td></tr>
<tr><td>69</td><td>Starter</td></tr>
<tr><td>70</td><td>Throttle</td></tr>
<tr><td>71</td><td>TrackerYaw</td></tr>
<tr><td>72</td><td>TrackerPitch</td></tr>
<tr><td>73</td><td>ThrottleLeft</td></tr>
<tr><td>74</td><td>ThrottleRight</td></tr>
<tr><td>75</td><td>tiltMotorLeft</td></tr>
<tr><td>76</td><td>tiltMotorRight</td></tr>
<tr><td>77</td><td>ElevonLeft</td></tr>
<tr><td>78</td><td>ElevonRight</td></tr>
<tr><td>79</td><td>VTailLeft</td></tr>
<tr><td>80</td><td>VTailRight</td></tr>
<tr><td>81</td><td>BoostThrottle</td></tr>
<tr><td>82</td><td>Motor9</td></tr>
<tr><td>83</td><td>Motor10</td></tr>
<tr><td>84</td><td>Motor11</td></tr>
<tr><td>85</td><td>Motor12</td></tr>
<tr><td>88</td><td>Winch</td></tr>
</table>
</ul>


<h1>SERVO4_ Parameters</h1>


<h2>Minimum PWM (SERVO4_MIN)</h2>

<p>minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 500 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Maximum PWM (SERVO4_MAX)</h2>

<p>maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Trim PWM (SERVO4_TRIM)</h2>

<p>Trim PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Servo reverse (SERVO4_REVERSED)</h2>

<p>Reverse servo operation. Set to 0 for normal operation. Set to 1 to reverse this output channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>Servo output function (SERVO4_FUNCTION)</h2>

<p>Function assigned to this servo. Seeing this to Disabled(0) will setup this output for control by auto missions or MAVLink servo set commands. any other value will enable the corresponding function</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>RCPassThru</td></tr>
<tr><td>2</td><td>Flap</td></tr>
<tr><td>3</td><td>Flap_auto</td></tr>
<tr><td>4</td><td>Aileron</td></tr>
<tr><td>6</td><td>mount_pan</td></tr>
<tr><td>7</td><td>mount_tilt</td></tr>
<tr><td>8</td><td>mount_roll</td></tr>
<tr><td>9</td><td>mount_open</td></tr>
<tr><td>10</td><td>camera_trigger</td></tr>
<tr><td>11</td><td>release</td></tr>
<tr><td>12</td><td>mount2_pan</td></tr>
<tr><td>13</td><td>mount2_tilt</td></tr>
<tr><td>14</td><td>mount2_roll</td></tr>
<tr><td>15</td><td>mount2_open</td></tr>
<tr><td>16</td><td>DifferentialSpoilerLeft1</td></tr>
<tr><td>17</td><td>DifferentialSpoilerRight1</td></tr>
<tr><td>86</td><td>DifferentialSpoilerLeft2</td></tr>
<tr><td>87</td><td>DifferentialSpoilerRight2</td></tr>
<tr><td>19</td><td>Elevator</td></tr>
<tr><td>21</td><td>Rudder</td></tr>
<tr><td>24</td><td>FlaperonLeft</td></tr>
<tr><td>25</td><td>FlaperonRight</td></tr>
<tr><td>26</td><td>GroundSteering</td></tr>
<tr><td>27</td><td>Parachute</td></tr>
<tr><td>28</td><td>EPM</td></tr>
<tr><td>29</td><td>LandingGear</td></tr>
<tr><td>30</td><td>EngineRunEnable</td></tr>
<tr><td>31</td><td>HeliThrottle</td></tr>
<tr><td>32</td><td>HeliThrottle2</td></tr>
<tr><td>33</td><td>Motor1</td></tr>
<tr><td>34</td><td>Motor2</td></tr>
<tr><td>35</td><td>Motor3</td></tr>
<tr><td>36</td><td>Motor4</td></tr>
<tr><td>37</td><td>Motor5</td></tr>
<tr><td>38</td><td>Motor6</td></tr>
<tr><td>39</td><td>Motor7</td></tr>
<tr><td>40</td><td>Motor8</td></tr>
<tr><td>41</td><td>MotorTilt</td></tr>
<tr><td>51</td><td>RCIN1</td></tr>
<tr><td>52</td><td>RCIN2</td></tr>
<tr><td>53</td><td>RCIN3</td></tr>
<tr><td>54</td><td>RCIN4</td></tr>
<tr><td>55</td><td>RCIN5</td></tr>
<tr><td>56</td><td>RCIN6</td></tr>
<tr><td>57</td><td>RCIN7</td></tr>
<tr><td>58</td><td>RCIN8</td></tr>
<tr><td>59</td><td>RCIN9</td></tr>
<tr><td>60</td><td>RCIN10</td></tr>
<tr><td>61</td><td>RCIN11</td></tr>
<tr><td>62</td><td>RCIN12</td></tr>
<tr><td>63</td><td>RCIN13</td></tr>
<tr><td>64</td><td>RCIN14</td></tr>
<tr><td>65</td><td>RCIN15</td></tr>
<tr><td>66</td><td>RCIN16</td></tr>
<tr><td>67</td><td>Ignition</td></tr>
<tr><td>68</td><td>Choke</td></tr>
<tr><td>69</td><td>Starter</td></tr>
<tr><td>70</td><td>Throttle</td></tr>
<tr><td>71</td><td>TrackerYaw</td></tr>
<tr><td>72</td><td>TrackerPitch</td></tr>
<tr><td>73</td><td>ThrottleLeft</td></tr>
<tr><td>74</td><td>ThrottleRight</td></tr>
<tr><td>75</td><td>tiltMotorLeft</td></tr>
<tr><td>76</td><td>tiltMotorRight</td></tr>
<tr><td>77</td><td>ElevonLeft</td></tr>
<tr><td>78</td><td>ElevonRight</td></tr>
<tr><td>79</td><td>VTailLeft</td></tr>
<tr><td>80</td><td>VTailRight</td></tr>
<tr><td>81</td><td>BoostThrottle</td></tr>
<tr><td>82</td><td>Motor9</td></tr>
<tr><td>83</td><td>Motor10</td></tr>
<tr><td>84</td><td>Motor11</td></tr>
<tr><td>85</td><td>Motor12</td></tr>
<tr><td>88</td><td>Winch</td></tr>
</table>
</ul>


<h1>SERVO5_ Parameters</h1>


<h2>Minimum PWM (SERVO5_MIN)</h2>

<p>minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 500 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Maximum PWM (SERVO5_MAX)</h2>

<p>maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Trim PWM (SERVO5_TRIM)</h2>

<p>Trim PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Servo reverse (SERVO5_REVERSED)</h2>

<p>Reverse servo operation. Set to 0 for normal operation. Set to 1 to reverse this output channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>Servo output function (SERVO5_FUNCTION)</h2>

<p>Function assigned to this servo. Seeing this to Disabled(0) will setup this output for control by auto missions or MAVLink servo set commands. any other value will enable the corresponding function</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>RCPassThru</td></tr>
<tr><td>2</td><td>Flap</td></tr>
<tr><td>3</td><td>Flap_auto</td></tr>
<tr><td>4</td><td>Aileron</td></tr>
<tr><td>6</td><td>mount_pan</td></tr>
<tr><td>7</td><td>mount_tilt</td></tr>
<tr><td>8</td><td>mount_roll</td></tr>
<tr><td>9</td><td>mount_open</td></tr>
<tr><td>10</td><td>camera_trigger</td></tr>
<tr><td>11</td><td>release</td></tr>
<tr><td>12</td><td>mount2_pan</td></tr>
<tr><td>13</td><td>mount2_tilt</td></tr>
<tr><td>14</td><td>mount2_roll</td></tr>
<tr><td>15</td><td>mount2_open</td></tr>
<tr><td>16</td><td>DifferentialSpoilerLeft1</td></tr>
<tr><td>17</td><td>DifferentialSpoilerRight1</td></tr>
<tr><td>86</td><td>DifferentialSpoilerLeft2</td></tr>
<tr><td>87</td><td>DifferentialSpoilerRight2</td></tr>
<tr><td>19</td><td>Elevator</td></tr>
<tr><td>21</td><td>Rudder</td></tr>
<tr><td>24</td><td>FlaperonLeft</td></tr>
<tr><td>25</td><td>FlaperonRight</td></tr>
<tr><td>26</td><td>GroundSteering</td></tr>
<tr><td>27</td><td>Parachute</td></tr>
<tr><td>28</td><td>EPM</td></tr>
<tr><td>29</td><td>LandingGear</td></tr>
<tr><td>30</td><td>EngineRunEnable</td></tr>
<tr><td>31</td><td>HeliThrottle</td></tr>
<tr><td>32</td><td>HeliThrottle2</td></tr>
<tr><td>33</td><td>Motor1</td></tr>
<tr><td>34</td><td>Motor2</td></tr>
<tr><td>35</td><td>Motor3</td></tr>
<tr><td>36</td><td>Motor4</td></tr>
<tr><td>37</td><td>Motor5</td></tr>
<tr><td>38</td><td>Motor6</td></tr>
<tr><td>39</td><td>Motor7</td></tr>
<tr><td>40</td><td>Motor8</td></tr>
<tr><td>41</td><td>MotorTilt</td></tr>
<tr><td>51</td><td>RCIN1</td></tr>
<tr><td>52</td><td>RCIN2</td></tr>
<tr><td>53</td><td>RCIN3</td></tr>
<tr><td>54</td><td>RCIN4</td></tr>
<tr><td>55</td><td>RCIN5</td></tr>
<tr><td>56</td><td>RCIN6</td></tr>
<tr><td>57</td><td>RCIN7</td></tr>
<tr><td>58</td><td>RCIN8</td></tr>
<tr><td>59</td><td>RCIN9</td></tr>
<tr><td>60</td><td>RCIN10</td></tr>
<tr><td>61</td><td>RCIN11</td></tr>
<tr><td>62</td><td>RCIN12</td></tr>
<tr><td>63</td><td>RCIN13</td></tr>
<tr><td>64</td><td>RCIN14</td></tr>
<tr><td>65</td><td>RCIN15</td></tr>
<tr><td>66</td><td>RCIN16</td></tr>
<tr><td>67</td><td>Ignition</td></tr>
<tr><td>68</td><td>Choke</td></tr>
<tr><td>69</td><td>Starter</td></tr>
<tr><td>70</td><td>Throttle</td></tr>
<tr><td>71</td><td>TrackerYaw</td></tr>
<tr><td>72</td><td>TrackerPitch</td></tr>
<tr><td>73</td><td>ThrottleLeft</td></tr>
<tr><td>74</td><td>ThrottleRight</td></tr>
<tr><td>75</td><td>tiltMotorLeft</td></tr>
<tr><td>76</td><td>tiltMotorRight</td></tr>
<tr><td>77</td><td>ElevonLeft</td></tr>
<tr><td>78</td><td>ElevonRight</td></tr>
<tr><td>79</td><td>VTailLeft</td></tr>
<tr><td>80</td><td>VTailRight</td></tr>
<tr><td>81</td><td>BoostThrottle</td></tr>
<tr><td>82</td><td>Motor9</td></tr>
<tr><td>83</td><td>Motor10</td></tr>
<tr><td>84</td><td>Motor11</td></tr>
<tr><td>85</td><td>Motor12</td></tr>
<tr><td>88</td><td>Winch</td></tr>
</table>
</ul>


<h1>SERVO6_ Parameters</h1>


<h2>Minimum PWM (SERVO6_MIN)</h2>

<p>minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 500 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Maximum PWM (SERVO6_MAX)</h2>

<p>maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Trim PWM (SERVO6_TRIM)</h2>

<p>Trim PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Servo reverse (SERVO6_REVERSED)</h2>

<p>Reverse servo operation. Set to 0 for normal operation. Set to 1 to reverse this output channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>Servo output function (SERVO6_FUNCTION)</h2>

<p>Function assigned to this servo. Seeing this to Disabled(0) will setup this output for control by auto missions or MAVLink servo set commands. any other value will enable the corresponding function</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>RCPassThru</td></tr>
<tr><td>2</td><td>Flap</td></tr>
<tr><td>3</td><td>Flap_auto</td></tr>
<tr><td>4</td><td>Aileron</td></tr>
<tr><td>6</td><td>mount_pan</td></tr>
<tr><td>7</td><td>mount_tilt</td></tr>
<tr><td>8</td><td>mount_roll</td></tr>
<tr><td>9</td><td>mount_open</td></tr>
<tr><td>10</td><td>camera_trigger</td></tr>
<tr><td>11</td><td>release</td></tr>
<tr><td>12</td><td>mount2_pan</td></tr>
<tr><td>13</td><td>mount2_tilt</td></tr>
<tr><td>14</td><td>mount2_roll</td></tr>
<tr><td>15</td><td>mount2_open</td></tr>
<tr><td>16</td><td>DifferentialSpoilerLeft1</td></tr>
<tr><td>17</td><td>DifferentialSpoilerRight1</td></tr>
<tr><td>86</td><td>DifferentialSpoilerLeft2</td></tr>
<tr><td>87</td><td>DifferentialSpoilerRight2</td></tr>
<tr><td>19</td><td>Elevator</td></tr>
<tr><td>21</td><td>Rudder</td></tr>
<tr><td>24</td><td>FlaperonLeft</td></tr>
<tr><td>25</td><td>FlaperonRight</td></tr>
<tr><td>26</td><td>GroundSteering</td></tr>
<tr><td>27</td><td>Parachute</td></tr>
<tr><td>28</td><td>EPM</td></tr>
<tr><td>29</td><td>LandingGear</td></tr>
<tr><td>30</td><td>EngineRunEnable</td></tr>
<tr><td>31</td><td>HeliThrottle</td></tr>
<tr><td>32</td><td>HeliThrottle2</td></tr>
<tr><td>33</td><td>Motor1</td></tr>
<tr><td>34</td><td>Motor2</td></tr>
<tr><td>35</td><td>Motor3</td></tr>
<tr><td>36</td><td>Motor4</td></tr>
<tr><td>37</td><td>Motor5</td></tr>
<tr><td>38</td><td>Motor6</td></tr>
<tr><td>39</td><td>Motor7</td></tr>
<tr><td>40</td><td>Motor8</td></tr>
<tr><td>41</td><td>MotorTilt</td></tr>
<tr><td>51</td><td>RCIN1</td></tr>
<tr><td>52</td><td>RCIN2</td></tr>
<tr><td>53</td><td>RCIN3</td></tr>
<tr><td>54</td><td>RCIN4</td></tr>
<tr><td>55</td><td>RCIN5</td></tr>
<tr><td>56</td><td>RCIN6</td></tr>
<tr><td>57</td><td>RCIN7</td></tr>
<tr><td>58</td><td>RCIN8</td></tr>
<tr><td>59</td><td>RCIN9</td></tr>
<tr><td>60</td><td>RCIN10</td></tr>
<tr><td>61</td><td>RCIN11</td></tr>
<tr><td>62</td><td>RCIN12</td></tr>
<tr><td>63</td><td>RCIN13</td></tr>
<tr><td>64</td><td>RCIN14</td></tr>
<tr><td>65</td><td>RCIN15</td></tr>
<tr><td>66</td><td>RCIN16</td></tr>
<tr><td>67</td><td>Ignition</td></tr>
<tr><td>68</td><td>Choke</td></tr>
<tr><td>69</td><td>Starter</td></tr>
<tr><td>70</td><td>Throttle</td></tr>
<tr><td>71</td><td>TrackerYaw</td></tr>
<tr><td>72</td><td>TrackerPitch</td></tr>
<tr><td>73</td><td>ThrottleLeft</td></tr>
<tr><td>74</td><td>ThrottleRight</td></tr>
<tr><td>75</td><td>tiltMotorLeft</td></tr>
<tr><td>76</td><td>tiltMotorRight</td></tr>
<tr><td>77</td><td>ElevonLeft</td></tr>
<tr><td>78</td><td>ElevonRight</td></tr>
<tr><td>79</td><td>VTailLeft</td></tr>
<tr><td>80</td><td>VTailRight</td></tr>
<tr><td>81</td><td>BoostThrottle</td></tr>
<tr><td>82</td><td>Motor9</td></tr>
<tr><td>83</td><td>Motor10</td></tr>
<tr><td>84</td><td>Motor11</td></tr>
<tr><td>85</td><td>Motor12</td></tr>
<tr><td>88</td><td>Winch</td></tr>
</table>
</ul>


<h1>SERVO7_ Parameters</h1>


<h2>Minimum PWM (SERVO7_MIN)</h2>

<p>minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 500 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Maximum PWM (SERVO7_MAX)</h2>

<p>maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Trim PWM (SERVO7_TRIM)</h2>

<p>Trim PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Servo reverse (SERVO7_REVERSED)</h2>

<p>Reverse servo operation. Set to 0 for normal operation. Set to 1 to reverse this output channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>Servo output function (SERVO7_FUNCTION)</h2>

<p>Function assigned to this servo. Seeing this to Disabled(0) will setup this output for control by auto missions or MAVLink servo set commands. any other value will enable the corresponding function</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>RCPassThru</td></tr>
<tr><td>2</td><td>Flap</td></tr>
<tr><td>3</td><td>Flap_auto</td></tr>
<tr><td>4</td><td>Aileron</td></tr>
<tr><td>6</td><td>mount_pan</td></tr>
<tr><td>7</td><td>mount_tilt</td></tr>
<tr><td>8</td><td>mount_roll</td></tr>
<tr><td>9</td><td>mount_open</td></tr>
<tr><td>10</td><td>camera_trigger</td></tr>
<tr><td>11</td><td>release</td></tr>
<tr><td>12</td><td>mount2_pan</td></tr>
<tr><td>13</td><td>mount2_tilt</td></tr>
<tr><td>14</td><td>mount2_roll</td></tr>
<tr><td>15</td><td>mount2_open</td></tr>
<tr><td>16</td><td>DifferentialSpoilerLeft1</td></tr>
<tr><td>17</td><td>DifferentialSpoilerRight1</td></tr>
<tr><td>86</td><td>DifferentialSpoilerLeft2</td></tr>
<tr><td>87</td><td>DifferentialSpoilerRight2</td></tr>
<tr><td>19</td><td>Elevator</td></tr>
<tr><td>21</td><td>Rudder</td></tr>
<tr><td>24</td><td>FlaperonLeft</td></tr>
<tr><td>25</td><td>FlaperonRight</td></tr>
<tr><td>26</td><td>GroundSteering</td></tr>
<tr><td>27</td><td>Parachute</td></tr>
<tr><td>28</td><td>EPM</td></tr>
<tr><td>29</td><td>LandingGear</td></tr>
<tr><td>30</td><td>EngineRunEnable</td></tr>
<tr><td>31</td><td>HeliThrottle</td></tr>
<tr><td>32</td><td>HeliThrottle2</td></tr>
<tr><td>33</td><td>Motor1</td></tr>
<tr><td>34</td><td>Motor2</td></tr>
<tr><td>35</td><td>Motor3</td></tr>
<tr><td>36</td><td>Motor4</td></tr>
<tr><td>37</td><td>Motor5</td></tr>
<tr><td>38</td><td>Motor6</td></tr>
<tr><td>39</td><td>Motor7</td></tr>
<tr><td>40</td><td>Motor8</td></tr>
<tr><td>41</td><td>MotorTilt</td></tr>
<tr><td>51</td><td>RCIN1</td></tr>
<tr><td>52</td><td>RCIN2</td></tr>
<tr><td>53</td><td>RCIN3</td></tr>
<tr><td>54</td><td>RCIN4</td></tr>
<tr><td>55</td><td>RCIN5</td></tr>
<tr><td>56</td><td>RCIN6</td></tr>
<tr><td>57</td><td>RCIN7</td></tr>
<tr><td>58</td><td>RCIN8</td></tr>
<tr><td>59</td><td>RCIN9</td></tr>
<tr><td>60</td><td>RCIN10</td></tr>
<tr><td>61</td><td>RCIN11</td></tr>
<tr><td>62</td><td>RCIN12</td></tr>
<tr><td>63</td><td>RCIN13</td></tr>
<tr><td>64</td><td>RCIN14</td></tr>
<tr><td>65</td><td>RCIN15</td></tr>
<tr><td>66</td><td>RCIN16</td></tr>
<tr><td>67</td><td>Ignition</td></tr>
<tr><td>68</td><td>Choke</td></tr>
<tr><td>69</td><td>Starter</td></tr>
<tr><td>70</td><td>Throttle</td></tr>
<tr><td>71</td><td>TrackerYaw</td></tr>
<tr><td>72</td><td>TrackerPitch</td></tr>
<tr><td>73</td><td>ThrottleLeft</td></tr>
<tr><td>74</td><td>ThrottleRight</td></tr>
<tr><td>75</td><td>tiltMotorLeft</td></tr>
<tr><td>76</td><td>tiltMotorRight</td></tr>
<tr><td>77</td><td>ElevonLeft</td></tr>
<tr><td>78</td><td>ElevonRight</td></tr>
<tr><td>79</td><td>VTailLeft</td></tr>
<tr><td>80</td><td>VTailRight</td></tr>
<tr><td>81</td><td>BoostThrottle</td></tr>
<tr><td>82</td><td>Motor9</td></tr>
<tr><td>83</td><td>Motor10</td></tr>
<tr><td>84</td><td>Motor11</td></tr>
<tr><td>85</td><td>Motor12</td></tr>
<tr><td>88</td><td>Winch</td></tr>
</table>
</ul>


<h1>SERVO8_ Parameters</h1>


<h2>Minimum PWM (SERVO8_MIN)</h2>

<p>minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 500 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Maximum PWM (SERVO8_MAX)</h2>

<p>maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Trim PWM (SERVO8_TRIM)</h2>

<p>Trim PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Servo reverse (SERVO8_REVERSED)</h2>

<p>Reverse servo operation. Set to 0 for normal operation. Set to 1 to reverse this output channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>Servo output function (SERVO8_FUNCTION)</h2>

<p>Function assigned to this servo. Seeing this to Disabled(0) will setup this output for control by auto missions or MAVLink servo set commands. any other value will enable the corresponding function</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>RCPassThru</td></tr>
<tr><td>2</td><td>Flap</td></tr>
<tr><td>3</td><td>Flap_auto</td></tr>
<tr><td>4</td><td>Aileron</td></tr>
<tr><td>6</td><td>mount_pan</td></tr>
<tr><td>7</td><td>mount_tilt</td></tr>
<tr><td>8</td><td>mount_roll</td></tr>
<tr><td>9</td><td>mount_open</td></tr>
<tr><td>10</td><td>camera_trigger</td></tr>
<tr><td>11</td><td>release</td></tr>
<tr><td>12</td><td>mount2_pan</td></tr>
<tr><td>13</td><td>mount2_tilt</td></tr>
<tr><td>14</td><td>mount2_roll</td></tr>
<tr><td>15</td><td>mount2_open</td></tr>
<tr><td>16</td><td>DifferentialSpoilerLeft1</td></tr>
<tr><td>17</td><td>DifferentialSpoilerRight1</td></tr>
<tr><td>86</td><td>DifferentialSpoilerLeft2</td></tr>
<tr><td>87</td><td>DifferentialSpoilerRight2</td></tr>
<tr><td>19</td><td>Elevator</td></tr>
<tr><td>21</td><td>Rudder</td></tr>
<tr><td>24</td><td>FlaperonLeft</td></tr>
<tr><td>25</td><td>FlaperonRight</td></tr>
<tr><td>26</td><td>GroundSteering</td></tr>
<tr><td>27</td><td>Parachute</td></tr>
<tr><td>28</td><td>EPM</td></tr>
<tr><td>29</td><td>LandingGear</td></tr>
<tr><td>30</td><td>EngineRunEnable</td></tr>
<tr><td>31</td><td>HeliThrottle</td></tr>
<tr><td>32</td><td>HeliThrottle2</td></tr>
<tr><td>33</td><td>Motor1</td></tr>
<tr><td>34</td><td>Motor2</td></tr>
<tr><td>35</td><td>Motor3</td></tr>
<tr><td>36</td><td>Motor4</td></tr>
<tr><td>37</td><td>Motor5</td></tr>
<tr><td>38</td><td>Motor6</td></tr>
<tr><td>39</td><td>Motor7</td></tr>
<tr><td>40</td><td>Motor8</td></tr>
<tr><td>41</td><td>MotorTilt</td></tr>
<tr><td>51</td><td>RCIN1</td></tr>
<tr><td>52</td><td>RCIN2</td></tr>
<tr><td>53</td><td>RCIN3</td></tr>
<tr><td>54</td><td>RCIN4</td></tr>
<tr><td>55</td><td>RCIN5</td></tr>
<tr><td>56</td><td>RCIN6</td></tr>
<tr><td>57</td><td>RCIN7</td></tr>
<tr><td>58</td><td>RCIN8</td></tr>
<tr><td>59</td><td>RCIN9</td></tr>
<tr><td>60</td><td>RCIN10</td></tr>
<tr><td>61</td><td>RCIN11</td></tr>
<tr><td>62</td><td>RCIN12</td></tr>
<tr><td>63</td><td>RCIN13</td></tr>
<tr><td>64</td><td>RCIN14</td></tr>
<tr><td>65</td><td>RCIN15</td></tr>
<tr><td>66</td><td>RCIN16</td></tr>
<tr><td>67</td><td>Ignition</td></tr>
<tr><td>68</td><td>Choke</td></tr>
<tr><td>69</td><td>Starter</td></tr>
<tr><td>70</td><td>Throttle</td></tr>
<tr><td>71</td><td>TrackerYaw</td></tr>
<tr><td>72</td><td>TrackerPitch</td></tr>
<tr><td>73</td><td>ThrottleLeft</td></tr>
<tr><td>74</td><td>ThrottleRight</td></tr>
<tr><td>75</td><td>tiltMotorLeft</td></tr>
<tr><td>76</td><td>tiltMotorRight</td></tr>
<tr><td>77</td><td>ElevonLeft</td></tr>
<tr><td>78</td><td>ElevonRight</td></tr>
<tr><td>79</td><td>VTailLeft</td></tr>
<tr><td>80</td><td>VTailRight</td></tr>
<tr><td>81</td><td>BoostThrottle</td></tr>
<tr><td>82</td><td>Motor9</td></tr>
<tr><td>83</td><td>Motor10</td></tr>
<tr><td>84</td><td>Motor11</td></tr>
<tr><td>85</td><td>Motor12</td></tr>
<tr><td>88</td><td>Winch</td></tr>
</table>
</ul>


<h1>SERVO9_ Parameters</h1>


<h2>Minimum PWM (SERVO9_MIN)</h2>

<p>minimum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 500 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Maximum PWM (SERVO9_MAX)</h2>

<p>maximum PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Trim PWM (SERVO9_TRIM)</h2>

<p>Trim PWM pulse width in microseconds. Typically 1000 is lower limit, 1500 is neutral and 2000 is upper limit.</p>
<ul>
<li>Range: 800 2200</li>
<li>Increment: 1</li>
<li>Units: PWM in microseconds</li>
</ul>


<h2>Servo reverse (SERVO9_REVERSED)</h2>

<p>Reverse servo operation. Set to 0 for normal operation. Set to 1 to reverse this output channel.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Normal</td></tr>
<tr><td>1</td><td>Reversed</td></tr>
</table>
</ul>


<h2>Servo output function (SERVO9_FUNCTION)</h2>

<p>Function assigned to this servo. Seeing this to Disabled(0) will setup this output for control by auto missions or MAVLink servo set commands. any other value will enable the corresponding function</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>RCPassThru</td></tr>
<tr><td>2</td><td>Flap</td></tr>
<tr><td>3</td><td>Flap_auto</td></tr>
<tr><td>4</td><td>Aileron</td></tr>
<tr><td>6</td><td>mount_pan</td></tr>
<tr><td>7</td><td>mount_tilt</td></tr>
<tr><td>8</td><td>mount_roll</td></tr>
<tr><td>9</td><td>mount_open</td></tr>
<tr><td>10</td><td>camera_trigger</td></tr>
<tr><td>11</td><td>release</td></tr>
<tr><td>12</td><td>mount2_pan</td></tr>
<tr><td>13</td><td>mount2_tilt</td></tr>
<tr><td>14</td><td>mount2_roll</td></tr>
<tr><td>15</td><td>mount2_open</td></tr>
<tr><td>16</td><td>DifferentialSpoilerLeft1</td></tr>
<tr><td>17</td><td>DifferentialSpoilerRight1</td></tr>
<tr><td>86</td><td>DifferentialSpoilerLeft2</td></tr>
<tr><td>87</td><td>DifferentialSpoilerRight2</td></tr>
<tr><td>19</td><td>Elevator</td></tr>
<tr><td>21</td><td>Rudder</td></tr>
<tr><td>24</td><td>FlaperonLeft</td></tr>
<tr><td>25</td><td>FlaperonRight</td></tr>
<tr><td>26</td><td>GroundSteering</td></tr>
<tr><td>27</td><td>Parachute</td></tr>
<tr><td>28</td><td>EPM</td></tr>
<tr><td>29</td><td>LandingGear</td></tr>
<tr><td>30</td><td>EngineRunEnable</td></tr>
<tr><td>31</td><td>HeliThrottle</td></tr>
<tr><td>32</td><td>HeliThrottle2</td></tr>
<tr><td>33</td><td>Motor1</td></tr>
<tr><td>34</td><td>Motor2</td></tr>
<tr><td>35</td><td>Motor3</td></tr>
<tr><td>36</td><td>Motor4</td></tr>
<tr><td>37</td><td>Motor5</td></tr>
<tr><td>38</td><td>Motor6</td></tr>
<tr><td>39</td><td>Motor7</td></tr>
<tr><td>40</td><td>Motor8</td></tr>
<tr><td>41</td><td>MotorTilt</td></tr>
<tr><td>51</td><td>RCIN1</td></tr>
<tr><td>52</td><td>RCIN2</td></tr>
<tr><td>53</td><td>RCIN3</td></tr>
<tr><td>54</td><td>RCIN4</td></tr>
<tr><td>55</td><td>RCIN5</td></tr>
<tr><td>56</td><td>RCIN6</td></tr>
<tr><td>57</td><td>RCIN7</td></tr>
<tr><td>58</td><td>RCIN8</td></tr>
<tr><td>59</td><td>RCIN9</td></tr>
<tr><td>60</td><td>RCIN10</td></tr>
<tr><td>61</td><td>RCIN11</td></tr>
<tr><td>62</td><td>RCIN12</td></tr>
<tr><td>63</td><td>RCIN13</td></tr>
<tr><td>64</td><td>RCIN14</td></tr>
<tr><td>65</td><td>RCIN15</td></tr>
<tr><td>66</td><td>RCIN16</td></tr>
<tr><td>67</td><td>Ignition</td></tr>
<tr><td>68</td><td>Choke</td></tr>
<tr><td>69</td><td>Starter</td></tr>
<tr><td>70</td><td>Throttle</td></tr>
<tr><td>71</td><td>TrackerYaw</td></tr>
<tr><td>72</td><td>TrackerPitch</td></tr>
<tr><td>73</td><td>ThrottleLeft</td></tr>
<tr><td>74</td><td>ThrottleRight</td></tr>
<tr><td>75</td><td>tiltMotorLeft</td></tr>
<tr><td>76</td><td>tiltMotorRight</td></tr>
<tr><td>77</td><td>ElevonLeft</td></tr>
<tr><td>78</td><td>ElevonRight</td></tr>
<tr><td>79</td><td>VTailLeft</td></tr>
<tr><td>80</td><td>VTailRight</td></tr>
<tr><td>81</td><td>BoostThrottle</td></tr>
<tr><td>82</td><td>Motor9</td></tr>
<tr><td>83</td><td>Motor10</td></tr>
<tr><td>84</td><td>Motor11</td></tr>
<tr><td>85</td><td>Motor12</td></tr>
<tr><td>88</td><td>Winch</td></tr>
</table>
</ul>


<h1>SERVO_BLH_ Parameters</h1>


<h2>Channel Bitmask (SERVO_BLH_MASK)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Enable of BLHeli pass-thru servo protocol support to specific channels. This mask is in addition to motors enabled using SERVO_BLH_AUTO (if any)</p>
<ul>
<li>Bitmask: 0:Channel1,1:Channel2,2:Channel3,3:Channel4,4:Channel5,5:Channel6,6:Channel7,7:Channel8,8:Channel9,9:Channel10,10:Channel11,11:Channel12,12:Channel13,13:Channel14,14:Channel15,15:Channel16</li>
</ul>


<h2>auto-enable for multicopter motors (SERVO_BLH_AUTO)</h2>

<p>If set to 1 this auto-enables BLHeli pass-thru support for all multicopter motors</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>internal test of BLHeli interface (SERVO_BLH_TEST)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Setting SERVO_BLH_TEST to a motor number enables an internal test of the BLHeli ESC protocol to the corresponding ESC. The debug output is displayed on the USB console.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>TestMotor1</td></tr>
<tr><td>2</td><td>TestMotor2</td></tr>
<tr><td>3</td><td>TestMotor3</td></tr>
<tr><td>4</td><td>TestMotor4</td></tr>
<tr><td>5</td><td>TestMotor5</td></tr>
<tr><td>6</td><td>TestMotor6</td></tr>
<tr><td>7</td><td>TestMotor7</td></tr>
<tr><td>8</td><td>TestMotor8</td></tr>
</table>
</ul>


<h2>BLHeli protocol timeout (SERVO_BLH_TMOUT)</h2>

<p>This sets the inactivity timeout for the BLHeli protocol in seconds. If no packets are received in this time normal MAVLink operations are resumed. A value of 0 means no timeout</p>
<ul>
<li>Range: 0 300</li>
<li>Units: seconds</li>
</ul>


<h2>BLHeli telemetry rate (SERVO_BLH_TRATE)</h2>

<p>This sets the rate in Hz for requesting telemetry from ESCs. It is the rate per ESC. Setting to zero disables telemetry requests</p>
<ul>
<li>Range: 0 500</li>
<li>Units: hertz</li>
</ul>


<h2>BLHeli debug level (SERVO_BLH_DEBUG)</h2>

<p>When set to 1 this enabled verbose debugging output over MAVLink when the blheli protocol is active. This can be used to diagnose failures.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Output type override (SERVO_BLH_OTYPE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>When set to a non-zero value this overrides the output type for the output channels given by SERVO_BLH_MASK. This can be used to enable DShot on outputs that are not part of the multicopter motors group.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>OneShot</td></tr>
<tr><td>2</td><td>OneShot125</td></tr>
<tr><td>3</td><td>Brushed</td></tr>
<tr><td>4</td><td>DShot150</td></tr>
<tr><td>5</td><td>DShot300</td></tr>
<tr><td>6</td><td>DShot600</td></tr>
<tr><td>7</td><td>DShot1200</td></tr>
</table>
</ul>


<h2>Control port (SERVO_BLH_PORT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the telemetry port to use for blheli pass-thru</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Console</td></tr>
<tr><td>1</td><td>Telem1</td></tr>
<tr><td>2</td><td>Telem2</td></tr>
<tr><td>3</td><td>Telem3</td></tr>
<tr><td>4</td><td>Telem4</td></tr>
<tr><td>5</td><td>Telem5</td></tr>
</table>
</ul>


<h1>SERVO_SBUS_ Parameters</h1>


<h2>SBUS default output rate (SERVO_SBUS_RATE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the SBUS output frame rate in Hz.</p>
<ul>
<li>Range: 25 250</li>
<li>Units: hertz</li>
</ul>


<h1>SERVO_VOLZ_ Parameters</h1>


<h2>Channel Bitmask (SERVO_VOLZ_MASK)</h2>

<p>Enable of volz servo protocol to specific channels</p>
<ul>
<li>Bitmask: 0:Channel1,1:Channel2,2:Channel3,3:Channel4,4:Channel5,5:Channel6,6:Channel7,7:Channel8,8:Channel9,9:Channel10,10:Channel11,11:Channel12,12:Channel13,13:Channel14,14:Channel15,15:Channel16</li>
</ul>


<h1>SPRAY_ Parameters</h1>


<h2>Sprayer enable/disable (SPRAY_ENABLE)</h2>

<p>Allows you to enable (1) or disable (0) the sprayer</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Pump speed (SPRAY_PUMP_RATE)</h2>

<p>Desired pump speed when traveling 1m/s expressed as a percentage</p>
<ul>
<li>Range: 0 100</li>
<li>Units: percent</li>
</ul>


<h2>Spinner rotation speed (SPRAY_SPINNER)</h2>

<p>Spinner's rotation speed in PWM (a higher rate will disperse the spray over a wider area horizontally)</p>
<ul>
<li>Range: 1000 2000</li>
<li>Units: milliseconds</li>
</ul>


<h2>Speed minimum (SPRAY_SPEED_MIN)</h2>

<p>Speed minimum at which we will begin spraying</p>
<ul>
<li>Range: 0 1000</li>
<li>Units: centimeters per second</li>
</ul>


<h2>Pump speed minimum (SPRAY_PUMP_MIN)</h2>

<p>Minimum pump speed expressed as a percentage</p>
<ul>
<li>Range: 0 100</li>
<li>Units: percent</li>
</ul>


<h1>SR0_ Parameters</h1>


<h2>Raw sensor stream rate (SR0_RAW_SENS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of RAW_IMU, SCALED_IMU2, SCALED_IMU3, SCALED_PRESSURE, SCALED_PRESSURE2, SCALED_PRESSURE3 and SENSOR_OFFSETS to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Extended status stream rate to ground station (SR0_EXT_STAT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of SYS_STATUS, POWER_STATUS, MEMINFO, CURRENT_WAYPOINT, GPS_RAW_INT, GPS_RTK (if available), GPS2_RAW (if available), GPS2_RTK (if available), NAV_CONTROLLER_OUTPUT, and FENCE_STATUS to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>RC Channel stream rate to ground station (SR0_RC_CHAN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of SERVO_OUTPUT_RAW and RC_CHANNELS to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Raw Control stream rate to ground station (SR0_RAW_CTRL)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of RC_CHANNELS_SCALED (HIL only) to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Position stream rate to ground station (SR0_POSITION)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of GLOBAL_POSITION_INT and LOCAL_POSITION_NED to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Extra data type 1 stream rate to ground station (SR0_EXTRA1)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of ATTITUDE, SIMSTATE (SITL only), AHRS2 and PID_TUNING to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Extra data type 2 stream rate to ground station (SR0_EXTRA2)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of VFR_HUD to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Extra data type 3 stream rate to ground station (SR0_EXTRA3)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of AHRS, HWSTATUS, SYSTEM_TIME, RANGEFINDER, DISTANCE_SENSOR, TERRAIN_REQUEST, BATTERY2, MOUNT_STATUS, OPTICAL_FLOW, GIMBAL_REPORT, MAG_CAL_REPORT, MAG_CAL_PROGRESS, EKF_STATUS_REPORT, VIBRATION and RPM to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Parameter stream rate to ground station (SR0_PARAMS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of PARAM_VALUE to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>ADSB stream rate to ground station (SR0_ADSB)</h2><em>Note: This parameter is for advanced users</em><br>

<p>ADSB stream rate to ground station</p>
<ul>
<li>Range: 0 50</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h1>SR1_ Parameters</h1>


<h2>Raw sensor stream rate (SR1_RAW_SENS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of RAW_IMU, SCALED_IMU2, SCALED_IMU3, SCALED_PRESSURE, SCALED_PRESSURE2, SCALED_PRESSURE3 and SENSOR_OFFSETS to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Extended status stream rate to ground station (SR1_EXT_STAT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of SYS_STATUS, POWER_STATUS, MEMINFO, CURRENT_WAYPOINT, GPS_RAW_INT, GPS_RTK (if available), GPS2_RAW (if available), GPS2_RTK (if available), NAV_CONTROLLER_OUTPUT, and FENCE_STATUS to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>RC Channel stream rate to ground station (SR1_RC_CHAN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of SERVO_OUTPUT_RAW and RC_CHANNELS to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Raw Control stream rate to ground station (SR1_RAW_CTRL)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of RC_CHANNELS_SCALED (HIL only) to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Position stream rate to ground station (SR1_POSITION)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of GLOBAL_POSITION_INT and LOCAL_POSITION_NED to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Extra data type 1 stream rate to ground station (SR1_EXTRA1)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of ATTITUDE, SIMSTATE (SITL only), AHRS2 and PID_TUNING to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Extra data type 2 stream rate to ground station (SR1_EXTRA2)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of VFR_HUD to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Extra data type 3 stream rate to ground station (SR1_EXTRA3)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of AHRS, HWSTATUS, SYSTEM_TIME, RANGEFINDER, DISTANCE_SENSOR, TERRAIN_REQUEST, BATTERY2, MOUNT_STATUS, OPTICAL_FLOW, GIMBAL_REPORT, MAG_CAL_REPORT, MAG_CAL_PROGRESS, EKF_STATUS_REPORT, VIBRATION and RPM to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Parameter stream rate to ground station (SR1_PARAMS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of PARAM_VALUE to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>ADSB stream rate to ground station (SR1_ADSB)</h2><em>Note: This parameter is for advanced users</em><br>

<p>ADSB stream rate to ground station</p>
<ul>
<li>Range: 0 50</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h1>SR2_ Parameters</h1>


<h2>Raw sensor stream rate (SR2_RAW_SENS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of RAW_IMU, SCALED_IMU2, SCALED_IMU3, SCALED_PRESSURE, SCALED_PRESSURE2, SCALED_PRESSURE3 and SENSOR_OFFSETS to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Extended status stream rate to ground station (SR2_EXT_STAT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of SYS_STATUS, POWER_STATUS, MEMINFO, CURRENT_WAYPOINT, GPS_RAW_INT, GPS_RTK (if available), GPS2_RAW (if available), GPS2_RTK (if available), NAV_CONTROLLER_OUTPUT, and FENCE_STATUS to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>RC Channel stream rate to ground station (SR2_RC_CHAN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of SERVO_OUTPUT_RAW and RC_CHANNELS to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Raw Control stream rate to ground station (SR2_RAW_CTRL)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of RC_CHANNELS_SCALED (HIL only) to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Position stream rate to ground station (SR2_POSITION)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of GLOBAL_POSITION_INT and LOCAL_POSITION_NED to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Extra data type 1 stream rate to ground station (SR2_EXTRA1)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of ATTITUDE, SIMSTATE (SITL only), AHRS2 and PID_TUNING to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Extra data type 2 stream rate to ground station (SR2_EXTRA2)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of VFR_HUD to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Extra data type 3 stream rate to ground station (SR2_EXTRA3)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of AHRS, HWSTATUS, SYSTEM_TIME, RANGEFINDER, DISTANCE_SENSOR, TERRAIN_REQUEST, BATTERY2, MOUNT_STATUS, OPTICAL_FLOW, GIMBAL_REPORT, MAG_CAL_REPORT, MAG_CAL_PROGRESS, EKF_STATUS_REPORT, VIBRATION and RPM to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Parameter stream rate to ground station (SR2_PARAMS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of PARAM_VALUE to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>ADSB stream rate to ground station (SR2_ADSB)</h2><em>Note: This parameter is for advanced users</em><br>

<p>ADSB stream rate to ground station</p>
<ul>
<li>Range: 0 50</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h1>SR3_ Parameters</h1>


<h2>Raw sensor stream rate (SR3_RAW_SENS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of RAW_IMU, SCALED_IMU2, SCALED_IMU3, SCALED_PRESSURE, SCALED_PRESSURE2, SCALED_PRESSURE3 and SENSOR_OFFSETS to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Extended status stream rate to ground station (SR3_EXT_STAT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of SYS_STATUS, POWER_STATUS, MEMINFO, CURRENT_WAYPOINT, GPS_RAW_INT, GPS_RTK (if available), GPS2_RAW (if available), GPS2_RTK (if available), NAV_CONTROLLER_OUTPUT, and FENCE_STATUS to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>RC Channel stream rate to ground station (SR3_RC_CHAN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of SERVO_OUTPUT_RAW and RC_CHANNELS to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Raw Control stream rate to ground station (SR3_RAW_CTRL)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of RC_CHANNELS_SCALED (HIL only) to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Position stream rate to ground station (SR3_POSITION)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of GLOBAL_POSITION_INT and LOCAL_POSITION_NED to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Extra data type 1 stream rate to ground station (SR3_EXTRA1)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of ATTITUDE, SIMSTATE (SITL only), AHRS2 and PID_TUNING to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Extra data type 2 stream rate to ground station (SR3_EXTRA2)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of VFR_HUD to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Extra data type 3 stream rate to ground station (SR3_EXTRA3)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of AHRS, HWSTATUS, SYSTEM_TIME, RANGEFINDER, DISTANCE_SENSOR, TERRAIN_REQUEST, BATTERY2, MOUNT_STATUS, OPTICAL_FLOW, GIMBAL_REPORT, MAG_CAL_REPORT, MAG_CAL_PROGRESS, EKF_STATUS_REPORT, VIBRATION and RPM to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>Parameter stream rate to ground station (SR3_PARAMS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Stream rate of PARAM_VALUE to ground station</p>
<ul>
<li>Range: 0 10</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h2>ADSB stream rate to ground station (SR3_ADSB)</h2><em>Note: This parameter is for advanced users</em><br>

<p>ADSB stream rate to ground station</p>
<ul>
<li>Range: 0 50</li>
<li>Increment: 1</li>
<li>Units: hertz</li>
</ul>


<h1>SRTL_ Parameters</h1>


<h2>SmartRTL accuracy (SRTL_ACCURACY)</h2><em>Note: This parameter is for advanced users</em><br>

<p>SmartRTL accuracy. The minimum distance between points.</p>
<ul>
<li>Range: 0 10</li>
<li>Units: meters</li>
</ul>


<h2>SmartRTL maximum number of points on path (SRTL_POINTS)</h2><em>Note: This parameter is for advanced users</em><br>

<p>SmartRTL maximum number of points on path. Set to 0 to disable SmartRTL.  100 points consumes about 3k of memory.</p>
<ul>
<li>Range: 0 500</li>
<li>RebootRequired: True</li>
</ul>


<h1>STAT Parameters</h1>


<h2>Boot Count (STAT_BOOTCNT)</h2>

<p>Number of times board has been booted</p>
<ul>
<li>ReadOnly: True</li>
</ul>


<h2>Total FlightTime (STAT_FLTTIME)</h2>

<p>Total FlightTime (seconds)</p>
<ul>
<li>ReadOnly: True</li>
<li>Units: seconds</li>
</ul>


<h2>Total RunTime (STAT_RUNTIME)</h2>

<p>Total time autopilot has run</p>
<ul>
<li>ReadOnly: True</li>
<li>Units: seconds</li>
</ul>


<h2>Reset time (STAT_RESET)</h2>

<p>Seconds since January 1st 2016 (Unix epoch+1451606400) since reset (set to 0 to reset statistics)</p>
<ul>
<li>ReadOnly: True</li>
<li>Units: seconds</li>
</ul>


<h1>TCAL Parameters</h1>


<h2>Temperature calibration enable (TCALENABLED)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Enable temperature calibration. Set to 0 to disable. Set to 1 to use learned values. Set to 2 to learn new values and use the values</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>Enabled</td></tr>
<tr><td>2</td><td>EnableAndLearn</td></tr>
</table>
</ul>


<h2>Min learned temperature (TCALTEMP_MIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Minimum learned temperature. This is automatically set by the learning process</p>
<ul>
<li>ReadOnly: True</li>
<li>Volatile: True</li>
<li>Units: degrees Celsius</li>
</ul>


<h2>Min learned temperature (TCALTEMP_MIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Minimum learned temperature. This is automatically set by the learning process</p>
<ul>
<li>ReadOnly: True</li>
<li>Volatile: True</li>
<li>Units: degrees Celsius</li>
</ul>


<h2>Max learned temperature (TCALTEMP_MAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Maximum learned temperature. This is automatically set by the learning process</p>
<ul>
<li>ReadOnly: True</li>
<li>Volatile: True</li>
<li>Units: degrees Celsius</li>
</ul>


<h2>Barometer exponent (TCALBARO_EXP)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Learned exponent for barometer temperature correction</p>
<ul>
<li>ReadOnly: True</li>
<li>Volatile: True</li>
</ul>


<h1>TERRAIN_ Parameters</h1>


<h2>Terrain data enable (TERRAIN_ENABLE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>enable terrain data. This enables the vehicle storing a database of terrain data on the SD card. The terrain data is requested from the ground station as needed, and stored for later use on the SD card. To be useful the ground station must support TERRAIN_REQUEST messages and have access to a terrain database, such as the SRTM database.</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disable</td></tr>
<tr><td>1</td><td>Enable</td></tr>
</table>
</ul>


<h2>Terrain grid spacing (TERRAIN_SPACING)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Distance between terrain grid points in meters. This controls the horizontal resolution of the terrain data that is stored on te SD card and requested from the ground station. If your GCS is using the worldwide SRTM database then a resolution of 100 meters is appropriate. Some parts of the world may have higher resolution data available, such as 30 meter data available in the SRTM database in the USA. The grid spacing also controls how much data is kept in memory during flight. A larger grid spacing will allow for a larger amount of data in memory. A grid spacing of 100 meters results in the vehicle keeping 12 grid squares in memory with each grid square having a size of 2.7 kilometers by 3.2 kilometers. Any additional grid squares are stored on the SD once they are fetched from the GCS and will be demand loaded as needed.</p>
<ul>
<li>Increment: 1</li>
<li>Units: meters</li>
</ul>


<h1>TMODE Parameters</h1>


<h2>tmode enable  (TMODE_ENABLE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>tmode (or "toy" mode) gives a simplified user interface designed for mass market drones. Version1 is for the SkyViper V2450GPS. Version2 is for the F412 based boards</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td>1</td><td>EnableVersion1</td></tr>
<tr><td>2</td><td>EnableVersion2</td></tr>
</table>
</ul>


<h2>Tmode first mode (TMODE_MODE1)</h2>

<p>This is the initial mode when the vehicle is first turned on. This mode is assumed to not require GPS</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Stabilize</td></tr>
<tr><td>1</td><td>Acro</td></tr>
<tr><td>2</td><td>AltHold</td></tr>
<tr><td>3</td><td>Auto</td></tr>
<tr><td>4</td><td>Guided</td></tr>
<tr><td>5</td><td>Loiter</td></tr>
<tr><td>6</td><td>RTL</td></tr>
<tr><td>7</td><td>Circle</td></tr>
<tr><td>9</td><td>Land</td></tr>
<tr><td>11</td><td>Drift</td></tr>
<tr><td>13</td><td>Sport</td></tr>
<tr><td>14</td><td>Flip</td></tr>
<tr><td>15</td><td>AutoTune</td></tr>
<tr><td>16</td><td>PosHold</td></tr>
<tr><td>17</td><td>Brake</td></tr>
<tr><td>18</td><td>Throw</td></tr>
<tr><td>19</td><td>Avoid_ADSB</td></tr>
<tr><td>20</td><td>Guided_NoGPS</td></tr>
<tr><td>21</td><td>FlowHold</td></tr>
</table>
</ul>


<h2>Tmode second mode (TMODE_MODE2)</h2>

<p>This is the secondary mode. This mode is assumed to require GPS</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Stabilize</td></tr>
<tr><td>1</td><td>Acro</td></tr>
<tr><td>2</td><td>AltHold</td></tr>
<tr><td>3</td><td>Auto</td></tr>
<tr><td>4</td><td>Guided</td></tr>
<tr><td>5</td><td>Loiter</td></tr>
<tr><td>6</td><td>RTL</td></tr>
<tr><td>7</td><td>Circle</td></tr>
<tr><td>9</td><td>Land</td></tr>
<tr><td>11</td><td>Drift</td></tr>
<tr><td>13</td><td>Sport</td></tr>
<tr><td>14</td><td>Flip</td></tr>
<tr><td>15</td><td>AutoTune</td></tr>
<tr><td>16</td><td>PosHold</td></tr>
<tr><td>17</td><td>Brake</td></tr>
<tr><td>18</td><td>Throw</td></tr>
<tr><td>19</td><td>Avoid_ADSB</td></tr>
<tr><td>20</td><td>Guided_NoGPS</td></tr>
<tr><td>21</td><td>FlowHold</td></tr>
</table>
</ul>


<h2>Tmode action 1 (TMODE_ACTION1)</h2>

<p>This is the action taken for the left action button</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>TakePhoto</td></tr>
<tr><td>2</td><td>ToggleVideo</td></tr>
<tr><td>3</td><td>ModeAcro</td></tr>
<tr><td>4</td><td>ModeAltHold</td></tr>
<tr><td>5</td><td>ModeAuto</td></tr>
<tr><td>6</td><td>ModeLoiter</td></tr>
<tr><td>7</td><td>ModeRTL</td></tr>
<tr><td>8</td><td>ModeCircle</td></tr>
<tr><td>9</td><td>ModeLand</td></tr>
<tr><td>10</td><td>ModeDrift</td></tr>
<tr><td>11</td><td>ModeSport</td></tr>
<tr><td>12</td><td>ModeAutoTune</td></tr>
<tr><td>13</td><td>ModePosHold</td></tr>
<tr><td>14</td><td>ModeBrake</td></tr>
<tr><td>15</td><td>ModeThrow</td></tr>
<tr><td>16</td><td>Flip</td></tr>
<tr><td>17</td><td>ModeStabilize</td></tr>
<tr><td>18</td><td>Disarm</td></tr>
<tr><td>19</td><td>ToggleMode</td></tr>
<tr><td>20</td><td>Arm-Land-RTL</td></tr>
<tr><td>21</td><td>ToggleSimpleMode</td></tr>
<tr><td>22</td><td>ToggleSuperSimpleMode</td></tr>
<tr><td>23</td><td>MotorLoadTest</td></tr>
<tr><td>24</td><td>ModeFlowHold</td></tr>
</table>
</ul>


<h2>Tmode action 2 (TMODE_ACTION2)</h2>

<p>This is the action taken for the right action button</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>TakePhoto</td></tr>
<tr><td>2</td><td>ToggleVideo</td></tr>
<tr><td>3</td><td>ModeAcro</td></tr>
<tr><td>4</td><td>ModeAltHold</td></tr>
<tr><td>5</td><td>ModeAuto</td></tr>
<tr><td>6</td><td>ModeLoiter</td></tr>
<tr><td>7</td><td>ModeRTL</td></tr>
<tr><td>8</td><td>ModeCircle</td></tr>
<tr><td>9</td><td>ModeLand</td></tr>
<tr><td>10</td><td>ModeDrift</td></tr>
<tr><td>11</td><td>ModeSport</td></tr>
<tr><td>12</td><td>ModeAutoTune</td></tr>
<tr><td>13</td><td>ModePosHold</td></tr>
<tr><td>14</td><td>ModeBrake</td></tr>
<tr><td>15</td><td>ModeThrow</td></tr>
<tr><td>16</td><td>Flip</td></tr>
<tr><td>17</td><td>ModeStabilize</td></tr>
<tr><td>18</td><td>Disarm</td></tr>
<tr><td>19</td><td>ToggleMode</td></tr>
<tr><td>20</td><td>Arm-Land-RTL</td></tr>
<tr><td>21</td><td>ToggleSimpleMode</td></tr>
<tr><td>22</td><td>ToggleSuperSimpleMode</td></tr>
<tr><td>23</td><td>MotorLoadTest</td></tr>
<tr><td>24</td><td>ModeFlowHold</td></tr>
</table>
</ul>


<h2>Tmode action 3 (TMODE_ACTION3)</h2>

<p>This is the action taken for the power button</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>TakePhoto</td></tr>
<tr><td>2</td><td>ToggleVideo</td></tr>
<tr><td>3</td><td>ModeAcro</td></tr>
<tr><td>4</td><td>ModeAltHold</td></tr>
<tr><td>5</td><td>ModeAuto</td></tr>
<tr><td>6</td><td>ModeLoiter</td></tr>
<tr><td>7</td><td>ModeRTL</td></tr>
<tr><td>8</td><td>ModeCircle</td></tr>
<tr><td>9</td><td>ModeLand</td></tr>
<tr><td>10</td><td>ModeDrift</td></tr>
<tr><td>11</td><td>ModeSport</td></tr>
<tr><td>12</td><td>ModeAutoTune</td></tr>
<tr><td>13</td><td>ModePosHold</td></tr>
<tr><td>14</td><td>ModeBrake</td></tr>
<tr><td>15</td><td>ModeThrow</td></tr>
<tr><td>16</td><td>Flip</td></tr>
<tr><td>17</td><td>ModeStabilize</td></tr>
<tr><td>18</td><td>Disarm</td></tr>
<tr><td>19</td><td>ToggleMode</td></tr>
<tr><td>20</td><td>Arm-Land-RTL</td></tr>
<tr><td>21</td><td>ToggleSimpleMode</td></tr>
<tr><td>22</td><td>ToggleSuperSimpleMode</td></tr>
<tr><td>23</td><td>MotorLoadTest</td></tr>
<tr><td>24</td><td>ModeFlowHold</td></tr>
</table>
</ul>


<h2>Tmode action 4 (TMODE_ACTION4)</h2>

<p>This is the action taken for the left action button while the mode button is pressed</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>TakePhoto</td></tr>
<tr><td>2</td><td>ToggleVideo</td></tr>
<tr><td>3</td><td>ModeAcro</td></tr>
<tr><td>4</td><td>ModeAltHold</td></tr>
<tr><td>5</td><td>ModeAuto</td></tr>
<tr><td>6</td><td>ModeLoiter</td></tr>
<tr><td>7</td><td>ModeRTL</td></tr>
<tr><td>8</td><td>ModeCircle</td></tr>
<tr><td>9</td><td>ModeLand</td></tr>
<tr><td>10</td><td>ModeDrift</td></tr>
<tr><td>11</td><td>ModeSport</td></tr>
<tr><td>12</td><td>ModeAutoTune</td></tr>
<tr><td>13</td><td>ModePosHold</td></tr>
<tr><td>14</td><td>ModeBrake</td></tr>
<tr><td>15</td><td>ModeThrow</td></tr>
<tr><td>16</td><td>Flip</td></tr>
<tr><td>17</td><td>ModeStabilize</td></tr>
<tr><td>18</td><td>Disarm</td></tr>
<tr><td>19</td><td>ToggleMode</td></tr>
<tr><td>20</td><td>Arm-Land-RTL</td></tr>
<tr><td>21</td><td>ToggleSimpleMode</td></tr>
<tr><td>22</td><td>ToggleSuperSimpleMode</td></tr>
<tr><td>23</td><td>MotorLoadTest</td></tr>
<tr><td>24</td><td>ModeFlowHold</td></tr>
</table>
</ul>


<h2>Tmode action 5 (TMODE_ACTION5)</h2>

<p>This is the action taken for the right action button while the mode button is pressed</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>TakePhoto</td></tr>
<tr><td>2</td><td>ToggleVideo</td></tr>
<tr><td>3</td><td>ModeAcro</td></tr>
<tr><td>4</td><td>ModeAltHold</td></tr>
<tr><td>5</td><td>ModeAuto</td></tr>
<tr><td>6</td><td>ModeLoiter</td></tr>
<tr><td>7</td><td>ModeRTL</td></tr>
<tr><td>8</td><td>ModeCircle</td></tr>
<tr><td>9</td><td>ModeLand</td></tr>
<tr><td>10</td><td>ModeDrift</td></tr>
<tr><td>11</td><td>ModeSport</td></tr>
<tr><td>12</td><td>ModeAutoTune</td></tr>
<tr><td>13</td><td>ModePosHold</td></tr>
<tr><td>14</td><td>ModeBrake</td></tr>
<tr><td>15</td><td>ModeThrow</td></tr>
<tr><td>16</td><td>Flip</td></tr>
<tr><td>17</td><td>ModeStabilize</td></tr>
<tr><td>18</td><td>Disarm</td></tr>
<tr><td>19</td><td>ToggleMode</td></tr>
<tr><td>20</td><td>Arm-Land-RTL</td></tr>
<tr><td>21</td><td>ToggleSimpleMode</td></tr>
<tr><td>22</td><td>ToggleSuperSimpleMode</td></tr>
<tr><td>23</td><td>MotorLoadTest</td></tr>
<tr><td>24</td><td>ModeFlowHold</td></tr>
</table>
</ul>


<h2>Tmode action 6 (TMODE_ACTION6)</h2>

<p>This is the action taken for the power button while the mode button is pressed</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>TakePhoto</td></tr>
<tr><td>2</td><td>ToggleVideo</td></tr>
<tr><td>3</td><td>ModeAcro</td></tr>
<tr><td>4</td><td>ModeAltHold</td></tr>
<tr><td>5</td><td>ModeAuto</td></tr>
<tr><td>6</td><td>ModeLoiter</td></tr>
<tr><td>7</td><td>ModeRTL</td></tr>
<tr><td>8</td><td>ModeCircle</td></tr>
<tr><td>9</td><td>ModeLand</td></tr>
<tr><td>10</td><td>ModeDrift</td></tr>
<tr><td>11</td><td>ModeSport</td></tr>
<tr><td>12</td><td>ModeAutoTune</td></tr>
<tr><td>13</td><td>ModePosHold</td></tr>
<tr><td>14</td><td>ModeBrake</td></tr>
<tr><td>15</td><td>ModeThrow</td></tr>
<tr><td>16</td><td>Flip</td></tr>
<tr><td>17</td><td>ModeStabilize</td></tr>
<tr><td>18</td><td>Disarm</td></tr>
<tr><td>19</td><td>ToggleMode</td></tr>
<tr><td>20</td><td>Arm-Land-RTL</td></tr>
<tr><td>21</td><td>ToggleSimpleMode</td></tr>
<tr><td>22</td><td>ToggleSuperSimpleMode</td></tr>
<tr><td>23</td><td>MotorLoadTest</td></tr>
<tr><td>24</td><td>ModeFlowHold</td></tr>
</table>
</ul>


<h2>Tmode left action (TMODE_LEFT)</h2>

<p>This is the action taken for the left button (mode button) being pressed</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>TakePhoto</td></tr>
<tr><td>2</td><td>ToggleVideo</td></tr>
<tr><td>3</td><td>ModeAcro</td></tr>
<tr><td>4</td><td>ModeAltHold</td></tr>
<tr><td>5</td><td>ModeAuto</td></tr>
<tr><td>6</td><td>ModeLoiter</td></tr>
<tr><td>7</td><td>ModeRTL</td></tr>
<tr><td>8</td><td>ModeCircle</td></tr>
<tr><td>9</td><td>ModeLand</td></tr>
<tr><td>10</td><td>ModeDrift</td></tr>
<tr><td>11</td><td>ModeSport</td></tr>
<tr><td>12</td><td>ModeAutoTune</td></tr>
<tr><td>13</td><td>ModePosHold</td></tr>
<tr><td>14</td><td>ModeBrake</td></tr>
<tr><td>15</td><td>ModeThrow</td></tr>
<tr><td>16</td><td>Flip</td></tr>
<tr><td>17</td><td>ModeStabilize</td></tr>
<tr><td>18</td><td>Disarm</td></tr>
<tr><td>19</td><td>ToggleMode</td></tr>
<tr><td>20</td><td>Arm-Land-RTL</td></tr>
<tr><td>21</td><td>ToggleSimpleMode</td></tr>
<tr><td>22</td><td>ToggleSuperSimpleMode</td></tr>
<tr><td>23</td><td>MotorLoadTest</td></tr>
<tr><td>24</td><td>ModeFlowHold</td></tr>
</table>
</ul>


<h2>Tmode left long action (TMODE_LEFT_LONG)</h2>

<p>This is the action taken for a long press of the left button (home button)</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>TakePhoto</td></tr>
<tr><td>2</td><td>ToggleVideo</td></tr>
<tr><td>3</td><td>ModeAcro</td></tr>
<tr><td>4</td><td>ModeAltHold</td></tr>
<tr><td>5</td><td>ModeAuto</td></tr>
<tr><td>6</td><td>ModeLoiter</td></tr>
<tr><td>7</td><td>ModeRTL</td></tr>
<tr><td>8</td><td>ModeCircle</td></tr>
<tr><td>9</td><td>ModeLand</td></tr>
<tr><td>10</td><td>ModeDrift</td></tr>
<tr><td>11</td><td>ModeSport</td></tr>
<tr><td>12</td><td>ModeAutoTune</td></tr>
<tr><td>13</td><td>ModePosHold</td></tr>
<tr><td>14</td><td>ModeBrake</td></tr>
<tr><td>15</td><td>ModeThrow</td></tr>
<tr><td>16</td><td>Flip</td></tr>
<tr><td>17</td><td>ModeStabilize</td></tr>
<tr><td>18</td><td>Disarm</td></tr>
<tr><td>19</td><td>ToggleMode</td></tr>
<tr><td>20</td><td>Arm-Land-RTL</td></tr>
<tr><td>21</td><td>ToggleSimpleMode</td></tr>
<tr><td>22</td><td>ToggleSuperSimpleMode</td></tr>
<tr><td>23</td><td>MotorLoadTest</td></tr>
<tr><td>24</td><td>ModeFlowHold</td></tr>
</table>
</ul>


<h2>Stick auto trim limit (TMODE_TRIM_AUTO)</h2>

<p>This is the amount of automatic stick trim that can be applied when disarmed with sticks not moving. It is a PWM limit value away from 1500</p>
<ul>
<li>Range: 0 100</li>
</ul>


<h2>Tmode right action (TMODE_RIGHT)</h2>

<p>This is the action taken for the right button (RTL) being pressed</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>TakePhoto</td></tr>
<tr><td>2</td><td>ToggleVideo</td></tr>
<tr><td>3</td><td>ModeAcro</td></tr>
<tr><td>4</td><td>ModeAltHold</td></tr>
<tr><td>5</td><td>ModeAuto</td></tr>
<tr><td>6</td><td>ModeLoiter</td></tr>
<tr><td>7</td><td>ModeRTL</td></tr>
<tr><td>8</td><td>ModeCircle</td></tr>
<tr><td>9</td><td>ModeLand</td></tr>
<tr><td>10</td><td>ModeDrift</td></tr>
<tr><td>11</td><td>ModeSport</td></tr>
<tr><td>12</td><td>ModeAutoTune</td></tr>
<tr><td>13</td><td>ModePosHold</td></tr>
<tr><td>14</td><td>ModeBrake</td></tr>
<tr><td>15</td><td>ModeThrow</td></tr>
<tr><td>16</td><td>Flip</td></tr>
<tr><td>17</td><td>ModeStabilize</td></tr>
<tr><td>18</td><td>Disarm</td></tr>
<tr><td>19</td><td>ToggleMode</td></tr>
<tr><td>20</td><td>Arm-Land-RTL</td></tr>
<tr><td>21</td><td>ToggleSimpleMode</td></tr>
<tr><td>22</td><td>ToggleSuperSimpleMode</td></tr>
<tr><td>23</td><td>MotorLoadTest</td></tr>
</table>
</ul>


<h2>Tmode flags (TMODE_FLAGS)</h2>

<p>Bitmask of flags to change the behaviour of tmode. DisarmOnLowThrottle means to disarm if throttle is held down for 1 second when landed. ArmOnHighThrottle means to arm if throttle is above 80% for 1 second. UpgradeToLoiter means to allow takeoff in LOITER mode by switching to ALT_HOLD, then auto-upgrading to LOITER once GPS is available. RTLStickCancel means that on large stick inputs in RTL mode that LOITER mode is engaged</p>
<ul>
<li>Bitmask: 0:DisarmOnLowThrottle,1:ArmOnHighThrottle,2:UpgradeToLoiter,3:RTLStickCancel</li>
</ul>


<h2>Min voltage for output limiting (TMODE_VMIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the battery voltage below which no output limiting is done</p>
<ul>
<li>Range: 0 5</li>
<li>Increment: 0.01</li>
</ul>


<h2>Max voltage for output limiting (TMODE_VMAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This is the battery voltage above which thrust min is used</p>
<ul>
<li>Range: 0 5</li>
<li>Increment: 0.01</li>
</ul>


<h2>Min thrust multiplier (TMODE_TMIN)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the thrust multiplier when voltage is high</p>
<ul>
<li>Range: 0 1</li>
<li>Increment: 0.01</li>
</ul>


<h2>Max thrust multiplier (TMODE_TMAX)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the thrust multiplier when voltage is low</p>
<ul>
<li>Range: 0 1</li>
<li>Increment: 0.01</li>
</ul>


<h2>Load test multiplier (TMODE_LOAD_MUL)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This scales the load test output, as a value between 0 and 1</p>
<ul>
<li>Range: 0 1</li>
<li>Increment: 0.01</li>
</ul>


<h2>Load test filter (TMODE_LOAD_FILT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This filters the load test output. A value of 1 means no filter. 2 means values are repeated once. 3 means values are repeated 3 times, etc</p>
<ul>
<li>Range: 0 100</li>
</ul>


<h2>Load test type (TMODE_LOAD_TYPE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This sets the type of load test</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>ConstantThrust</td></tr>
<tr><td>1</td><td>LogReplay1</td></tr>
<tr><td>2</td><td>LogReplay2</td></tr>
</table>
</ul>


<h1>VISO Parameters</h1>


<h2>Visual odometry camera connection type (VISO_TYPE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Visual odometry camera connection type</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>MAV</td></tr>
</table>
</ul>


<h2>Visual odometry camera X position offset (VISO_POS_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>X position of the camera in body frame. Positive X is forward of the origin.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Visual odometry camera Y position offset (VISO_POS_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Y position of the camera in body frame. Positive Y is to the right of the origin.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Visual odometry camera Z position offset (VISO_POS_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Z position of the camera in body frame. Positive Z is down from the origin.</p>
<ul>
<li>Units: meters</li>
</ul>


<h2>Visual odometery camera orientation (VISO_ORIENT)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Visual odometery camera orientation</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Forward</td></tr>
<tr><td> 2</td><td>Right</td></tr>
<tr><td> 4</td><td>Back</td></tr>
<tr><td> 6</td><td>Left</td></tr>
<tr><td> 24</td><td>Up</td></tr>
<tr><td> 25</td><td>Down</td></tr>
</table>
</ul>


<h1>WENC Parameters</h1>


<h2>WheelEncoder type (WENC_TYPE)</h2>

<p>What type of WheelEncoder is connected</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>Quadrature</td></tr>
</table>
</ul>


<h2>WheelEncoder counts per revolution (WENC_CPR)</h2>

<p>WheelEncoder counts per full revolution of the wheel</p>
<ul>
<li>Increment: 1</li>
</ul>


<h2>Wheel radius in meters (WENC_RADIUS)</h2>

<p>Wheel radius in meters</p>
<ul>
<li>Increment: 0.001</li>
</ul>


<h2>Wheel's X position offset (WENC_POS_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>X position of the center of the wheel in body frame. Positive X is forward of the origin.</p>
<ul>
<li>Increment: 0.01</li>
<li>Units: meters</li>
</ul>


<h2>Wheel's Y position offset (WENC_POS_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Y position of the center of the wheel in body frame. Positive Y is to the right of the origin.</p>
<ul>
<li>Increment: 0.01</li>
<li>Units: meters</li>
</ul>


<h2>Wheel's Z position offset (WENC_POS_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Z position of the center of the wheel in body frame. Positive Z is down from the origin.</p>
<ul>
<li>Increment: 0.01</li>
<li>Units: meters</li>
</ul>


<h2>Input Pin A (WENC_PINA)</h2>

<p>Input Pin A</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>Disabled</td></tr>
<tr><td>50</td><td>PixhawkAUX1</td></tr>
<tr><td>51</td><td>PixhawkAUX2</td></tr>
<tr><td>52</td><td>PixhawkAUX3</td></tr>
<tr><td>53</td><td>PixhawkAUX4</td></tr>
<tr><td>54</td><td>PixhawkAUX5</td></tr>
<tr><td>55</td><td>PixhawkAUX6</td></tr>
</table>
</ul>


<h2>Input Pin B (WENC_PINB)</h2>

<p>Input Pin B</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>Disabled</td></tr>
<tr><td>50</td><td>PixhawkAUX1</td></tr>
<tr><td>51</td><td>PixhawkAUX2</td></tr>
<tr><td>52</td><td>PixhawkAUX3</td></tr>
<tr><td>53</td><td>PixhawkAUX4</td></tr>
<tr><td>54</td><td>PixhawkAUX5</td></tr>
<tr><td>55</td><td>PixhawkAUX6</td></tr>
</table>
</ul>


<h2>Second WheelEncoder type (WENC2_TYPE)</h2>

<p>What type of WheelEncoder sensor is connected</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>None</td></tr>
<tr><td>1</td><td>Quadrature</td></tr>
</table>
</ul>


<h2>WheelEncoder 2 counts per revolution (WENC2_CPR)</h2>

<p>WheelEncoder 2 counts per full revolution of the wheel</p>
<ul>
<li>Increment: 1</li>
</ul>


<h2>Wheel2's radius in meters (WENC2_RADIUS)</h2>

<p>Wheel2's radius in meters</p>
<ul>
<li>Increment: 0.001</li>
</ul>


<h2>Wheel2's X position offset (WENC2_POS_X)</h2><em>Note: This parameter is for advanced users</em><br>

<p>X position of the center of the second wheel in body frame. Positive X is forward of the origin.</p>
<ul>
<li>Increment: 0.01</li>
<li>Units: meters</li>
</ul>


<h2>Wheel2's Y position offset (WENC2_POS_Y)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Y position of the center of the second wheel in body frame. Positive Y is to the right of the origin.</p>
<ul>
<li>Increment: 0.01</li>
<li>Units: meters</li>
</ul>


<h2>Wheel2's Z position offset (WENC2_POS_Z)</h2><em>Note: This parameter is for advanced users</em><br>

<p>Z position of the center of the second wheel in body frame. Positive Z is down from the origin.</p>
<ul>
<li>Increment: 0.01</li>
<li>Units: meters</li>
</ul>


<h2>Second Encoder Input Pin A (WENC2_PINA)</h2>

<p>Second Encoder Input Pin A</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>Disabled</td></tr>
<tr><td>50</td><td>PixhawkAUX1</td></tr>
<tr><td>51</td><td>PixhawkAUX2</td></tr>
<tr><td>52</td><td>PixhawkAUX3</td></tr>
<tr><td>53</td><td>PixhawkAUX4</td></tr>
<tr><td>54</td><td>PixhawkAUX5</td></tr>
<tr><td>55</td><td>PixhawkAUX6</td></tr>
</table>
</ul>


<h2>Second Encoder Input Pin B (WENC2_PINB)</h2>

<p>Second Encoder Input Pin B</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>-1</td><td>Disabled</td></tr>
<tr><td>50</td><td>PixhawkAUX1</td></tr>
<tr><td>51</td><td>PixhawkAUX2</td></tr>
<tr><td>52</td><td>PixhawkAUX3</td></tr>
<tr><td>53</td><td>PixhawkAUX4</td></tr>
<tr><td>54</td><td>PixhawkAUX5</td></tr>
<tr><td>55</td><td>PixhawkAUX6</td></tr>
</table>
</ul>


<h1>WINCH_ Parameters</h1>


<h2>Winch enable/disable (WINCH_ENABLE)</h2>

<p>Winch enable/disable</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disabled</td></tr>
<tr><td> 1</td><td>Enabled</td></tr>
</table>
</ul>


<h2>Winch Type (WINCH_TYPE)</h2>

<p>Winch Type</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>1</td><td>Servo with encoder</td></tr>
</table>
</ul>


<h2>Winch deploy or retract rate maximum (WINCH__RATE_MAX)</h2>

<p>Winch deploy or retract rate maximum.  Set to maximum rate with no load.</p>
<ul>
<li>Range: 0 10</li>
<li>Units: meters per second</li>
</ul>


<h2>Winch control position error P gain (WINCH__POS_P)</h2>

<p>Winch control position error P gain</p>
<ul>
<li>Range: 0.01 10.0</li>
</ul>


<h2>Winch control rate P gain (WINCH__RATE_P)</h2>

<p>Winch control rate P gain.  Converts rate error (in radians/sec) to pwm output (in the range -1 to +1)</p>
<ul>
<li>Range: 0.100 2.000</li>
</ul>


<h2>Winch control I gain (WINCH__RATE_I)</h2>

<p>Winch control I gain.  Corrects long term error between the desired rate (in rad/s) and actual</p>
<ul>
<li>Range: 0.000 2.000</li>
</ul>


<h2>Winch control I gain maximum (WINCH__RATE_IMAX)</h2>

<p>Winch control I gain maximum.  Constrains the output (range -1 to +1) that the I term will generate</p>
<ul>
<li>Range: 0.000 1.000</li>
</ul>


<h2>Winch control D gain (WINCH__RATE_D)</h2>

<p>Winch control D gain.  Compensates for short-term change in desired rate vs actual</p>
<ul>
<li>Range: 0.000 0.400</li>
</ul>


<h2>Winch control filter frequency (WINCH__RATE_FILT)</h2>

<p>Winch control input filter.  Lower values reduce noise but add delay.</p>
<ul>
<li>Range: 1.000 100.000</li>
<li>Units: hertz</li>
</ul>


<h1>WPNAV_ Parameters</h1>


<h2>Waypoint Horizontal Speed Target (WPNAV_SPEED)</h2>

<p>Defines the speed in cm/s which the aircraft will attempt to maintain horizontally during a WP mission</p>
<ul>
<li>Range: 20 2000</li>
<li>Increment: 50</li>
<li>Units: centimeters per second</li>
</ul>


<h2>Waypoint Radius (WPNAV_RADIUS)</h2>

<p>Defines the distance from a waypoint, that when crossed indicates the wp has been hit.</p>
<ul>
<li>Range: 10 1000</li>
<li>Increment: 1</li>
<li>Units: centimeters</li>
</ul>


<h2>Waypoint Climb Speed Target (WPNAV_SPEED_UP)</h2>

<p>Defines the speed in cm/s which the aircraft will attempt to maintain while climbing during a WP mission</p>
<ul>
<li>Range: 10 1000</li>
<li>Increment: 50</li>
<li>Units: centimeters per second</li>
</ul>


<h2>Waypoint Descent Speed Target (WPNAV_SPEED_DN)</h2>

<p>Defines the speed in cm/s which the aircraft will attempt to maintain while descending during a WP mission</p>
<ul>
<li>Range: 10 500</li>
<li>Increment: 10</li>
<li>Units: centimeters per second</li>
</ul>


<h2>Waypoint Acceleration  (WPNAV_ACCEL)</h2>

<p>Defines the horizontal acceleration in cm/s/s used during missions</p>
<ul>
<li>Range: 50 500</li>
<li>Increment: 10</li>
<li>Units: centimeters per square second</li>
</ul>


<h2>Waypoint Vertical Acceleration (WPNAV_ACCEL_Z)</h2>

<p>Defines the vertical acceleration in cm/s/s used during missions</p>
<ul>
<li>Range: 50 500</li>
<li>Increment: 10</li>
<li>Units: centimeters per square second</li>
</ul>


<h2>Waypoint missions use rangefinder for terrain following (WPNAV_RFND_USE)</h2><em>Note: This parameter is for advanced users</em><br>

<p>This controls if waypoint missions use rangefinder for terrain following</p>
<ul>
<table><th>Value</th><th>Meaning</th>
<tr><td>0</td><td>Disable</td></tr>
<tr><td>1</td><td>Enable</td></tr>
</table>
</ul>