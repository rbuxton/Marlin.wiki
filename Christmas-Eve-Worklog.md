Welcome to the Bob's Delta wiki!

1. Configuration.h of the latest Marlin firmware has a header upfront talking about DELTA Printers. It says they have an example configurations for deltas in a directory.
   * [Delta Example Directory](https://github.com/rbuxton/Marlin/tree/xmas-setup-1.0.2-2/Marlin/example_configurations/delta)
   * Let's copy the files over and look at the diff in github.
2. Copying the files over changed our MOTHERBOARD value from BOARD_RAMBO to some ramps thing. I have unstaged that change, and am going to make a commit with their defaults. I unstaged it by toggling the margin from blue to red and green in the Github Desktop Changes view for Marlin\Configuration.h
3. After committing the changes to take just the defaults of delta printer settings, I discarded the changes to the MOTHERBOARD value, then cleaned up the git status of files by ignoring MarlinOlder.ino changes, and by committing the deletion of MarlineOlder.pde. The ino and pde changes may have been just noise from the Arduino IDE. I dunno, but, now our work space is free of confusing file diffs.
4. The changes to Configuration.h and Configuration_adv.h indicate some of the steps we may need to complete in order to get going with the printer. We have some TODOs setup in the project, lets make sure they're more specific.
5. I've been reviewing the changes from copying over the example configuration files, and I've been making TODO items in the Bob's Delta project corresponding to what should need attention.
6. I've identified a resource for calibrating delta printers, [A blog post explaining 3 point calibration](http://minow.blogspot.com/index.html#4918805519571907051). It was in the source code near the spot to enable the menu item in LCD controllers.
7. The blogpost identified some preconditions to proceeding with calibration. It suggests that the distance from the columns, the rod lengths and so on will be adjusted in firmware throughout the procedure. It specified as preconditions:
   1. Endstops working properly.
   2. Steps per inch configured properly for each of carriage motors and extruder motors.
   3. Able to connect and control with pronterface.
8. Starting to try and connect to the board with pronterface.
   * The windows binaries haven't been update since February 2015. Proceeding with Windows setup for [running Printrun from source.](https://github.com/kliment/Printrun#windows-1)
   * pyglet 1.1.4 link was broken, downloading the tag from bitbucket...
   * The windows release bat file needs a dll I don't have, and also needs slic3r... I wonder if there were some remotes I needed to initialize... anyways trying toe feb2015 release for now.
   * The binary download ran immediately, and I was able to connect to the board using port `COM7` @ `250000`