1. Make sure you can compile Blender master and follow all the Blender wiki instructions

2. Add our github as a remote:

`git remote add boneMaster https://github.com/juangea/boneMaster`

3. Create a new branch for BoneMaster

`git checkout -v boneMaster`

4. Confirm you are on BoneMaster branch

`git branch`

5. Make a pull to download our version of the code

`git pull boneMaster boneMaster`

6. After that you can do:

`Make -j 16`

16 is the number of course of your computer, so replace it by your correct core amount

`Make install -j 16`

And now you will have your build in the bin folder.

7. When you want to check if there is any update just make an update against our repo with this:

`git pull boneMaster boneMaster`

- NOTE TO LINUX USERS:

You will need OpenImage Denoiser library, to get it just go to the blender git repo (usually `blender-git/blender/`) and do `make deps`, everything should go smoothly and you should have OpenImage Denoise library

- NOTE TO WINDOWS USERS

You will need OpenImage Denoiser library, but make deps don't work as smoothly on windows as on Linux, so better if you just download the OpenImage Denoiser library zip that is there in the releases folder on our github