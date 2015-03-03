# Installation instructions

## Linux

More to come

## Windows

1. First off, we need to grab a local copy of this repository by cloning it. This is done via the program [Git](http://en.wikipedia.org/wiki/Git_(software)), a revision control system, from which GitHub gets its name. If this is your first time using Git, you might want to try out [GitHub for Windows](https://windows.github.com/). Once that is installed, all you need to do is to click the "Clone in Desktop" button on the main repository page to clone it. Or you can just click [here](github-windows://openRepo/https://github.com/FredrikAppelros/coffee-adventure).

2. Now, you will also need to install [Node.js](http://nodejs.org/), which is the runtime that our programs will be using.

3. Time to reboot. To get the rest of the instructions to work, we need our [PATH variable](http://en.wikipedia.org/wiki/PATH_(variable)) set correctly. The easiest way to do this is to just restart the computer.

4. Now, open up the start menu and type "PowerShell". Right click "Windows PowerShell" and select "Run as administrator".

  The window that just appeared is what's called a [*shell*](http://en.wikipedia.org/wiki/Shell_(computing)). From here, we can give commands to the operating system.

  The first command we will run is to allow local scripts to run.

  ```posh
  Set-ExecutionPolicy RemoteSigned -Scope CurrentUser -Confirm
  ```

5. Next up, we need to configure the shell itself. Let's find out if we already have a profile.

  ```posh
  Test-Path $profile
  ```

  If the shell returned `True` then you can skip to step 7, otherwise continue with step 6.

6. Since we did not have a profile; we need to create one.

  ```posh
  New-Item -Path $profile -ItemType file -Force
  ```

7. Now, open the profile file. 

  ```posh
  notepad $profile
  ```

8. Copy the following lines and paste them at the end of the file, save it and close the window.

  ```posh
  . (Resolve-Path "$env:LOCALAPPDATA\GitHub\shell.ps1")
  . $env:github_posh_git\profile.example.ps1
  ```

9. Now, we need to close down our PowerShell window and open it as administrator once more. The shell itself should now be set up!

10. The first thing we need to do is to navigate to our newly cloned repository.

  ```bat
  Set-Location -Path <path-to-repository>
  ```

  The path to the repository is probably something like this: `C:\Users\MyName\Documents\GitHub\coffee-adventure`

11. Now, we need to install some dependencies that we're going to need.

  ```bat
  npm install -g coffee-script bower gulp
  ```

12. Next up we need to initialize the submodules of this repository.

  ```bat
  git submodule update --init
  ```

13. And lastly, we need to install the individual dependencies of each of the submodules.

  ```bat
  git submodule foreach 'npm install && bower install'
  ```

14. Done! You should now be all set to start the tutorial.

## OSX

More to come