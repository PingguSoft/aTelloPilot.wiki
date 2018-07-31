# aTelloPilot Version History

## Version 0.4
1. **`Disable auto connection`** in Settings for registration skip (default:off)
    - if your device can not scan WiFi even though **`Location`** service is turned on
    - it enables you to connect Tello with current connected WiFi as official Tello app
 2. Video lagging issue fixed
    - was reported on some android devices such as HTC u11, GS8+
 3. Position tracking issue fixed
    - tracking regardless of drone heading
4. Return to home feature added
    - navigate to home where drone is turned on
 5. Reported minor bugs fixed
 

## Version 0.3
1. **`Video Process`** switch in Settings for low tier devices (`**default:off**`)
    * turn **`Video Process`** on in Settings for face tracking
    * if your device does not support required feature, it is turned off internally
    * `face tracking is deactivated when it is off`
    * if your device is slow when it is on, turn it off
 2. Video artifacts are improved
    * drop broken video packets
 3. Fixed bugs
    * some minor bugs reported

## Version 0.2
1. Video artifacts are improved
2. **`HeadFree`** feature is supported
    * easier to control the drone with the physical head towards anywhere
    * **no need to consider drone orientation**
3. Manual button on init screen opens aTelloPilot wiki
4. Fixed bugs
   * forward trim button issue
   * some minor bugs reported

## Version 0.1
1. Tello supported
2. Several controllers supported
   * Bluetooth / USB game controllers
   * Parrot FlyPad
   * OSD controller with Gyro
3. Photo / Video supported
    * Capturing and recording
    * Viewer
4. Extra features supported
    * Face tracking
    * Head tracking
    * Flight route and Position tracking
5. Tweaks supported
    * ALT limit up to 30m
    * Flight log saving
   