Terraria has a limit on how small you can resize its windows, so you may not be able to fit all your windows on a screen. Creating a virtual super resolution will fake a higher screen resolution.

## On AMD GPUs
1. AMD settings -> Display -> check Virtual Super Resolution and GPU scaling. Then set the resolution to something like 2560x1440 in Windows display settings

## On NVIDIA GPUs
1. Right click desktop -> NVIDIA Control Panel
2. Open Display -> Change Resolution -> click Customize -> click Create custom resolution
3. ﻿To set resolution to X by Y, set Horizontal Pixels to X and Vertical lines to Y (I would recommend either 2560 by 1440 or 3840 by 2160)
4. Click Test -> Yes to changes -> Ok
5. In the list of resolutions, select your new custom resolution, click Apply -> Yes to changes
6. Done. If you want to quickly switch between resolutions now, you can go to Windows settings -> Display -> Resolution

## On Intel GPUs

1. Right-click desktop -> Graphics Properties -> Display
2. Open Custom Resolutions -> Add
3. Set Width to new width in pixels and Height to new height in pixels. (I would recommend either 2560 by 1440 or 3840 by 2160). Set Refresh Rate to 60
4. Open General Settings and select your new custom resolution in the Resolution menu
5. If you get an error 'This resolution exceeds the maximum bandwidth capacity', try updating your display drivers. If this does not fix it, try plugging in your laptop/computer into a secondary monitor, then use the AMD/NVIDIA instructions depending on which discrete GPU you have
