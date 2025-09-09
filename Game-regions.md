**[Fairtris 2](https://github.com/furious-programming/Fairtris-2-UC)** supports exactly the same regional versions as **[Nintendo Tetris®](https://en.wikipedia.org/wiki/Tetris_(NES_video_game))**, i.e. **NTSC** and **PAL**. Changing the region in the **[Gameplay setup](Gameplay-setup)** screen results in an immediate change of the game framerate, which is valid both in the gameplay screen and in all menus. The game has separate sound sets for the **[NTSC](#ntsc)** and **[PAL](#pal)** regions that are respected by the selected game region.

&nbsp;

# NTSC

The `NTSC` region is the equivalent to original **NTSC** version, without any major modifications, running at 60 frames per second. Take advantage of this region if you've played the original **NTSC** before. This version supports a transition calculation bug, so transition to level `19` occurs after clearing `130` lines. Since level `19` speed is the highest supported (the piece drops by one row every two frames), it is maintained at all higher levels.

&nbsp;

# PAL

The `PAL` region is the equivalent to the original **PAL** version, without any significant mechanics modifications, works at 50 frames per second. Just like the original, it has a wrong gravity calculation, which makes the gameplay almost half the time due to the presence of transition to level `19` after clearing `130` lines. Because the **PAL** version has a lower framerate, at the highest speed the piece drops by one row every frame of the game, making this version more difficult than **[NTSC](#ntsc)**.