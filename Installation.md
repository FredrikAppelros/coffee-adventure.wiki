# Installation instructions

## Linux

The following instructions assumes that you are running Ubuntu 14.04. Some of the commands will need superuser privileges; this can be given by prefixing the command with `sudo`.

1. First off, we need access to a [*shell*](http://en.wikipedia.org/wiki/Shell_(computing)), in order to give commands to the operating system. We can start a terminal by pressing <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>T</kbd>, which in turn will launch a shell for us.

2. Now, our goal is to grab a local copy of this repository. This is done via the application [Git](http://en.wikipedia.org/wiki/Git_(software)), a revision control system, from which GitHub gets its name. The first step is to install Git.

  ```bash
  apt-get install git
  ```

3. While we're at it, we will also need to install [Node.js](http://nodejs.org/), which is the runtime that our programs will be using. Download the latest version and then extract the `.tar.gz` file.

  ```bash
  tar xf <path-to-downloaded-file>
  ```

  In order to build the binaries, we need the `build-essential` package.

  ```bash
  apt-get install build-essential
  ```
  Once the extraction is complete, run the following commands.

  ```bash
  cd <node-directory>
  ./configure
  make
  make install
  ```

4. Now, we need to install some other dependencies that we're going to need.

  ```bash
  npm install -g coffee-script bower gulp
  ```

5. Now we're ready to clone the repository.

  ```bash
  cd ~
  git clone https://github.com/FredrikAppelros/coffee-adventure
  ```

6. Next up we need to initialize the submodules of the repository.

  ```bash
  cd coffee-adventure
  git submodule update --init
  ```

7. And lastly, we need to install the individual dependencies for each of the submodules.

  ```bash
  git submodule foreach 'npm install && bower install'
  ```

8. Done! You should now be all set to start the tutorial.

## Windows

The following instructions assumes that you are running Windows 8.

1. First off, we need to grab a local copy of this repository by cloning it. This is done via the program [Git](http://en.wikipedia.org/wiki/Git_(software)), a revision control system, from which GitHub gets its name. If this is your first time using Git, you might want to try out [GitHub for Windows](https://windows.github.com/). Once that is installed, all you need to do is to click the "Clone in Desktop" button on the main repository page to clone it. Or you can just click [here](github-windows://openRepo/https://github.com/FredrikAppelros/coffee-adventure).

2. Now, you will also need to install [Node.js](http://nodejs.org/), which is the runtime that our programs will be using.

3. Open up the start menu and type "PowerShell". Right click "Windows PowerShell" and select "Run as administrator".

  The window that just appeared is what's called a [*shell*](http://en.wikipedia.org/wiki/Shell_(computing)). From here, we can give commands to the operating system.

  The first command we will run is to allow local scripts to run.

  ```posh
  Set-ExecutionPolicy RemoteSigned -Scope CurrentUser -Confirm
  ```

4. Next up, we need to configure the shell itself. Let's find out if we already have a profile.

  ```posh
  Test-Path $profile
  ```

  If the shell returned `True` then you can skip to step 7, otherwise continue with step 6.

5. Since we did not have a profile; we need to create one.

  ```posh
  New-Item -Path $profile -ItemType file -Force
  ```

6. Now, open the profile file. 

  ```posh
  notepad $profile
  ```

7. Copy the following lines and paste them at the end of the file, save it and close the window.

  ```posh
  . (Resolve-Path "$env:LOCALAPPDATA\GitHub\shell.ps1")
  . $env:github_posh_git\profile.example.ps1
  ```

8. Time to reboot. To get the rest of the instructions to work, we need our [PATH variable](http://en.wikipedia.org/wiki/PATH_(variable)) set correctly. The easiest way to do this is to just restart the computer.

9. Open the PowerShell window as an administrator once again. Now we need to to navigate to our newly cloned repository.

  ```posh
  Set-Location -Path <path-to-repository>
  ```

  The path to the repository is probably something like this: `C:\Users\MyName\Documents\GitHub\coffee-adventure`

10. Then we have to install some dependencies that we're going to need.

  ```posh
  npm install -g coffee-script bower gulp
  ```

11. Next up we need to initialize the submodules of the repository.

  ```posh
  git submodule update --init
  ```

12. And lastly, we need to install the individual dependencies for each of the submodules.

  ```posh
  git submodule foreach 'npm install && bower install'
  ```

13. Done! You should now be all set to start the tutorial.

## OSX

More to come