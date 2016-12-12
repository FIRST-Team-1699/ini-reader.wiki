# `ConfigFile`, Philosophy, and a Short Introduction

## Philosophy and an Introduction

It all started a long time ago, pre-2011-ish, when our team used LabVIEW to code our robots. We had a mentor that was well versed in LabVIEW, and all was well. But, LabVIEW had a problem, if you wanted to change a value, then recompile code, it took a couple minutes (just to compile the code!). So, the programming team wrote up some code that read values from a configuration file, so now, the they could just edit the configuration file, reboot the robot, and the values were loaded and ready to go. 

*Fast-forward to 2016*

We moved to Java, mostly because the aforementioned mentor had moved, and was no longer with our team. We were left with a senior who barely knew LabVIEW, but knew Java and Python relatively well ([@thatging3rkid](https://github.com/thatging3rkid)), and a freshman that knew Java ([@squirlemaster42](https://github.com/squirlemaster42)), and a couple bins of electronics. After learning WPILib for Java, we set off programming the robot. But, we did not have a program to save data onto the RIO. Hence, the ini-reader for Java was born. But, after it's usage in two districts and the NE District Championship, it seemed kinda useless. Java compiles in 20 seconds, so you could just change a value, recompile, and everything was good. So, I ([@thatging3rkid](https://github.com/thatging3rkid)), set out to make the ini-reader great again!

## `ConfigFile`

The `ConfigFile` is the centerpiece of the new ini-reader. It essentially is a big List of `ConfigSection` objects, which in turn contain `ConfigLine` objects. In older code, usually there were multiple configuration files stored on the RIO at any point (I think we had 8 or 9 at the Hartford District), and multiple `iniReader` objects (one for each file). Now (in convention), only one `ConfigFile` object with one configuration file is used on the RIO at any point in time. 

To create a `ConfigFile`, you can do:


`ConfigFile c1 = new ConfigFile(); // looks for a file at /home/lvuser/1699-config.ini`

`ConfigFile c2 = new ConfigFile("/home/javauser/1799-config.ini"); // looks for a file at /home/lvuser/1799-config.ini`

`ConfigFile c3 = new ConfigFile(new File("C:\\1699-config.ini")); // looks for a file at C:\1699-config.ini`


# `ConfigSection` and `ConfigLine`

