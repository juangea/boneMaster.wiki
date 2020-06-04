1. Make sure you can compile Blender master and follow all the Blender wiki instructions:

[https://wiki.blender.org/wiki/Building_Blender](https://wiki.blender.org/wiki/Building_Blender)

2. Add our github as a remote:

`git remote add boneMaster https://github.com/juangea/boneMaster`

3. Create a new branch for BoneMaster

`git checkout -b boneMaster`

4. Confirm you are on BoneMaster branch

`git branch`

5. Make a pull to download our version of the code

`git pull boneMaster boneMaster`

Use the correct branch, for example boneMaster_290 or boneMaster_283

`git pull boneMaster boneMaster_290`

Or even better, make a full hard reset:

`git reset --hard boneMaster/boneMaster_290`

6. run `cmake-gui` to configure your build

6.A Put the folder of the source code as the source code folder (well... obviously... ) usually `blender-git/blender`
6.B Create an entirely new folder where you want to have your boneMaster build and point to that as the "Where to buiuld the binaries" folder

7.A After that, if you are on linux you can go to the "where to build the binaries" folder and do:

`Make -j 16`

16 is the number of cores in your CPU, so replace it by your correct core amount

`Make install -j 16`

6.B - If you are on windows open the project with visual studio from `cmake-gui`after prepairing the project (you will be able to open it with the button inside `cmake-gui`)

Be sure to change the build type from `Debug`to `Release` in case it's configured as debug

And now you will have your build in the bin folder.

7. When you want to check if there is any update just make an update against our repo with this:

`git pull boneMaster boneMaster`

- NOTE TO LINUX USERS:

You will need OpenImage Denoiser library, to get it just go to the blender git repo (usually `blender-git/blender/`) and do `make deps`, everything should go smoothly and you should have OpenImage Denoise library

- NOTE TO WINDOWS USERS

You will need OpenImage Denoiser library, but make deps don't work as smoothly on windows as on Linux, so better if you just download the OpenImage Denoiser library zip that is there in the releases folder on our github.

Check the instructions and get the zip file here:
[https://github.com/juangea/boneMaster/releases](https://github.com/juangea/boneMaster/releases)