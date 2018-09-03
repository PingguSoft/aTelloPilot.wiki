# aTelloPilot Version History

## Version 0.5.1
1. **`hot fix`** flight menu enablement bug fix 
    - permissions on Android 5.0 (Lollipop) fix

## Version 0.5
1. **`audio recording`** supported (default:off) 
    - Tello video stream + audio from device microphone for MP4 video format 
    - [Click here to go to the item in the Settings](https://github.com/PingguSoft/aTelloPilot/wiki/02.-Settings#g-audio-recording-available-from-v-05-release)
2. **`GameSir T1D`** controller supported 
    - GameSir T1D can be registered in Settings 
    - [Click here to go to the item in the Settings](https://github.com/PingguSoft/aTelloPilot/wiki/02.-Settings#e-flypadgamesir-gamesir-available-from-v-05-release)
3. yaw control option in face tracking supported 
    - if you move left or right, Tello can turn its heading to focus you 
    - [Click here to go to the item in the Settings](https://github.com/PingguSoft/aTelloPilot/wiki/06.-Face-tracking#tracking-mode)
4. improved head free 
    - even if you move or turn while head free is enabled, it always works 

5. minor changes 
    - video startup option added in Settings  
    - fix PS4 left stick issue 
    - route grid scale increase 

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
   