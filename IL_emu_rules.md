# IL EMU ruleset

### Timer start

Timer starts on the first frame, when the level is __fully rendered__, including __HUD__ and __skybox__ (where applicable). It isn't started when the user assumes control of a player.

![](https://speedrun.com/static/blob/1n59jdmz.jpg)

> *One frame before timer start: HUD is already fully rendered*

---

![](https://speedrun.com/static/blob/1n7qv40z.jpg)

> *__Timer starts here:__ Level is fully rendered along with the HUD (first frame of your run)*

---

### Timer end

After ending an IL (e.g. pressing exit switch), the timer ends on a first frame, when screen goes into full black screen after you finish the level.

![](https://speedrun.com/static/blob/7n68v6je.jpg)
> *One frame before timer end: HUD might replaced by a black bar. (Please note, that this frame might be skipped, but if it's in your run, don't use it as timer end).*

---

![](https://speedrun.com/static/blob/rnqxv6rz.jpg)
> *__Timer ends here__: This is the first frame where screen goes fully black after level is finished (final time: 7.800s - see examples below)*

---

### Run & emulation rules

- __Frame Rate:__
  - __PAL:__ Must be recorded at an exact integer of __50 FPS__.
  - __NTSC:__ Must be recorded at an exact integer of __60 FPS__.
- __Capture Settings:__ Recordings must use a __Constant Frame Rate__ with zero dropped or skipped frames during capture.
- __Game Speed:__ Speeding up PAL versions to run at 60 Hz is strictly prohibited; the game must run at __100% native emulation speed__. *(Note: Setting&#x20;*&#x73;s.region_autodetect 1 *in your &#x20;*&#x6D;ednafen.cf&#x67;*&#x20;file ensures this.)*
- __Individual Level (IL) Requirements:__
  - Runs must be __Pistol Start__ only.
  - Pausing during an IL is prohibited
  - Recordings must include the level selection prior to the run via these options
    - the main menu
    - level reset through pause menu
    - cheat level select menu
- *Tip: OBS is recommended for recording, as it allows you to easily set exact integer FPS values in the video settings.*
- *IL runs taken from full game runs are accepted, as long as they comply with all rules*

### Final time calculation

You can use the timeline in DaVinci Resolve to calculate the final time. Timeline framerate __MUST__ be in sync with recorded video framerate. Final time is always rounded into __3 decimal places__. You can either calculate time using total frames in your run like this:

__PAL__

- __(endFrame - startFrame) / 50__
- __Example__:*&#x20;*__940 / 50 = 18.800s&#xA0;__

__NTSC__

- __(endFrame - startFrame) / 60__
- __Example__: __1189 / 60 = 19.817s&#xA0;__

Alternatively just simply take hours, minutes and seconds from the timecode. Formula for milliseconds for total leftover frame count that is lower than timeline framerate is calculated like this:

__PAL__

- __time w/o ms + (frames / 50)__
- __Example__:*&#x20;*__19 + (31 / 50) = 19.620s&#xA0;__

__NTSC__

- __time w/o ms + (frames / 60)__
- __Examples__
  - &#xA0;*&#x20;19 + (31 / 60) = 19.517s*__&#xA0;__
  - &#xA0;*&#x20;1 minute 19 seconds + (31 / 60) = 1:19.517*__&#x20;__*(1 m, 19 s and 517 ms)*

### If you are unsure about your time, don’t worry and submit your run. We’ll retime it if necessary.
