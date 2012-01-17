# Preparing your system:
You're going to need a couple of tools: I'm going to presume that you have g++ & freinds installed already. Please install (with -dev or -devel packages):
* git
* jack
* sndfile
* gtkmm
* fluidsynth
* libconfig
* lilv
* lv2 core
* ladspa header
* suil

# Getting the source files:
Do this in a terminal, to create a folder, grab the source and checkout the master branch:
mkdir ~/luppp/
cd ~/luppp
git clone git://github.com/harryhaaren/Luppp.git
git checkout master

#  Compiling & dealing with errors:
In a terminal enter the following:
./waf configure
This will check if you system has all needed dependencies. If this fails, please check the issue tracker if this error has been encountered before: https://github.com/harryhaaren/Luppp/issues
If you have a new problem, please open a new issue. I'll be emailed, and get back to you ASAP.

Once your  ./waf configure  runs successfully we're ready to compile:
./waf
If there's errors along the way, please check the issues again. 

# Running Luppp
To run the program there's a handy little script, so in the main folder just
./run.sh
and the Luppp user interface should pop up. Your done building & installing for now, there's no "system-wide" install yet.