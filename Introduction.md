# `ConfigFile`, Philosophy, and a Short Introduction

## Philosophy and an Introduction

It all started a long time ago, pre-2011-ish, when our team used LabVIEW to code our robots. We had a mentor that was well versed in LabVIEW, and all was well. But, LabVIEW had a problem, if you wanted to change a value, then recompile code, it took a couple minutes (just to compile the code!). So, the programming team wrote up some code that read values from a configuration file, so now, the they could just edit the configuration file, reboot the robot, and the values were loaded and ready to go. 

*Fast-forward to 2016*

We moved to Java, mostly because the aforementioned mentor had moved, and was no longer with our team. We were left with a senior who barely knew LabVIEW, but knew Java and Python relatively well ([@thatging3rkid](https://github.com/thatging3rkid)), and a freshman that knew Java ([@squirlemaster42](https://github.com/squirlemaster42)), and a couple bins of electronics. After learning WPILib for Java, we set off programming the robot. But, we did not have a program to save data onto the RIO. Hence, the ini-reader for Java was born. But, after it's usage in two districts and the NE District Championship, it seemed kinda useless. Java compiles in 20 seconds, so you could just change a value, recompile, and everything was good. So, I ([@thatging3rkid](https://github.com/thatging3rkid)), set out to make the ini-reader great again!

## `ConfigFile`

The `ConfigFile` is the centerpiece of the new ini-reader. It essentially is a big List of `ConfigSection` objects, which in turn contain `ConfigLine` objects. In older code, usually there were multiple configuration files stored on the RIO at any point (I think we had 8 or 9 at the Hartford District), and multiple `iniReader` objects (one for each file). Now (in convention), only one `ConfigFile` object with one configuration file is used on the RIO at any point in time. 

To create a `ConfigFile`, you can do:

```java
ConfigFile c1 = new ConfigFile(); // looks for a file at /home/lvuser/1699-config.ini

ConfigFile c2 = new ConfigFile("/home/javauser/1799-config.ini"); // looks for a file at /home/lvuser/1799-config.ini

ConfigFile c3 = new ConfigFile(new File("C:\\1699-config.ini")); // looks for a file at C:\1699-config.ini
```

This creates three `ConfigFile` objects and reads in the contents of those files. As you can see, you can provide a `File`, which is recommended, because a you can make sure the file exists before reading it, a `String` (the `String` constructor just makes a `File` at the specified location), or nothing, which is not recommended, but it's there. Also, because `File` objects are used, you can use it on any system that has Java support (Windows, Linux, or the Linux-RTOS used on the RIO). 

Here is a code snippet for the recommended constructor:

```java
File f = new File("/home/lvuser/robot-config.ini"); // make a File object
if (!f.isFile()) { // Check if the File is actually a file
    System.err.println("Specified file is not a file: " + f.getAbsolutePath()); // Print error message
    f.getParentFile().mkdirs(); // Make any parent directories
    f.createNewFile(); // Make a new empty file at the specified location
ConfigFile cf = new ConfigFile(f);    
```

By making sure that the file exists, and making it if it does not, then the code won't crash. **If you give the `ConfigFile` a `File` or `String` path that does not exists, then your code may crash** 

# `ConfigSection` and `ConfigLine`

Now that you have created a `ConfigFile` object, you can start reading values. For this section, we'll use this .ini file:

```ini
# find all the Top Gear references!
value1 = 1
SPEED = .92743
power = true
autonomous = {forward, 2, stop, 0, turn, 45, shoot, 1, stop, 0}

[intake]
pid_p = .1
pid_i = .02
pid_d = 0
motors = 4
v8_motors = false
```

First, we need to get at the two `ConfigSection` objects that contain the values. To do this, we have two options (assuming that we used the code above to initialize a `ConfigFile`):

```java
...
ConfigSection global = cf.getSection("global");
ConfigSection intake = cf.getSection("intake");
```