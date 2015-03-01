# Installation instructions

## Linux

More to come

## Windows

1. First off, we need to grab a local copy of this repository by cloning it. This is done via the program [Git](http://en.wikipedia.org/wiki/Git_(software)), a revision control system, from which GitHub gets its name. If this is your first time using Git, you might want to try out [GitHub for Windows](https://windows.github.com/). Once that is installed, all you need to do is to click the "Clone in Desktop" button on the right hand side to clone it.

2. Now, you will also need to install [Node.js](http://nodejs.org/), which is the runtime that our programs will be using.

3. Time to reboot. To get the rest of the instructions to work, we need our [PATH variable](http://en.wikipedia.org/wiki/PATH_(variable)) set correctly. The easiest way to do this is to just restart the computer.

4. Now, open up the GitHub application and navigate to your newly cloned repository. Right click it and choose "Open in Git Shell".

  The window that just appeared is what's called a [*shell*](http://en.wikipedia.org/wiki/Shell_(computing)). From here, we can give commands to the operating system.

5. We will now use the shell to run a few commands. We do this by writing them in the shell and then hitting the enter key. The first one is to install some dependencies that we will need.

  ```bat
  npm install -g coffee-script bower gulp
  ```

6. Next up we need to initialize the submodules of this repository.

  ```bat
  git submodule update --init
  ```

7. And lastly, we need to install the individual dependencies of each of the submodules.

  ```bat
  git submodule foreach 'npm install && bower install'
  ```

8. Done! You should now be all set to start the tutorial.

## OSX

More to come