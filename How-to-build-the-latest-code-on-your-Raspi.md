First things first: Download the code. For example, you can clone the repository somewhere in your raspi. During this example I will assume you cloned it under ~/domocracy in your home folder like this:

`git clone http://github.com/joscormir/domocracy.git ~/domocracy`

Raspberry Pi's code is just a part of the whole repository, so we need to navigate to the appropiate directory. Assuming you are at the root of the repo (e.g. ~/domocracy)

`cd ./dev/hub/Raspi/dmcServer`

Now you are inside the right directory, but before you can build the code you must be sure your GCC version is at least 4.8 in order to support C++11 language features. You can do that following [this article](https://somewideopenspace.wordpress.com/2014/02/28/gcc-4-8-on-raspberry-pi-wheezy/). Once you are ready, build with a simple

`make`
