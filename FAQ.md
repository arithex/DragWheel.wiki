Welcome to the DragWheel wiki!

# FAQ #

#### Q: Will it affect performance? How much CPU does this consume?
A: DragWheel.exe uses about 2 seconds of CPU time, per hour of flight.

#### Q: How do the mouse sensitivity settings in Windows (or BMS) affect DragWheel?
A: They don't -- the motion of the throttle in response to mouse movement is determined solely by the MouseSensitivity setting in `DragWheel.exe.config`, your mouse hardware DPI, and the physical distance you drag the mouse.  You may adjust your BMS mouselook sensitivity (on the in-app settings page) and the clickable-cockpit mouse cursor speed (the `g_fMouseSensitivity` setting in the 'falcon bms.cfg' file) however you like, independent of DragWheel.

#### Q: Can I swap left and right buttons?
A: DragWheel (and BMS) both support the SM_SWAPBUTTON user preference. If you have mouse buttons swapped, in Windows desktop control panel, then button #0 is the right-button and button #1 is the left-button.