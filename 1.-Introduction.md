# `ConfigFile`, Philosophy, and a Short Introduction

## Philosophy and an Introduction

It all started a long time ago, pre-2011-ish, when our team used LabVIEW to code our robots. We had a mentor that was well versed in LabVIEW, and all was well. But, LabVIEW had a problem, if you wanted to change a value, then recompile code, it took a couple minutes (just to compile the code!). So, the programming team wrote up some code that read values from a configuration file, so that they could just edit the configuration file, reboot the robot, and the values were loaded and ready to go. 

*Fast-forward to 2016*

We moved to Java, mostly because the aforementioned mentor had moved, and was no longer with our team. We were left with a senior who barely knew LabVIEW, but knew Java and Python relatively well ([@thatging3rkid](https://github.com/thatging3rkid)), and a freshman that knew Java ([@squirlemaster42](https://github.com/squirlemaster42)), and a couple bins of electronics. After learning WPILib for Java, we set off programming the robot. But, we did not have a program to save data onto the RIO. Hence, the ini-reader for Java was born. But, after it's usage in two districts and the NE District Championship, it seemed kinda useless. Java compiles in 20 seconds, so you could just change a value, recompile, and everything was good. So, I ([@thatging3rkid](https://github.com/thatging3rkid)), set out to make the ini-reader great again!

## `ConfigFile`

The `ConfigFile` is the centerpiece of the new ini-reader. It essentially is a big List of `ConfigSection` objects, which in turn contain `ConfigLine` objects. In older code, usually there were multiple configuration files stored on the RIO at any point (I think we had 8 or 9 at the Hartford District), and multiple `iniReader` objects (one for each file). Now (in convention), only one `ConfigFile` object with one configuration file is used on the RIO at any point in time. 

To create a `ConfigFile`, you can do:

```java
// looks for a file at /home/lvuser/1699-config.ini
ConfigFile c1 = new ConfigFile();

// looks for a file at /home/lvuser/1799-config.ini
ConfigFile c2 = new ConfigFile("/home/javauser/1799-config.ini"); 

// looks for a file at C:\1699-config.ini
ConfigFile c3 = new ConfigFile(new File("C:\\1699-config.ini")); 
```

This creates three `ConfigFile` objects and reads in the contents of those files. As you can see, you can provide a `File`, which is recommended, because a you can make sure the file exists before reading it, a `String` (the `String` constructor just makes a `File` at the specified location), or nothing, which is not recommended, but it's there. Also, because `File` objects are used, you can use it on any system that has Java support (Windows, Linux, or the Linux-RTOS used on the RIO). 

Here is a code snippet for the recommended constructor:

```java
File f = new File("/home/lvuser/robot-config.ini"); // make a File object
if (!f.isFile()) { // Check if the File is actually a file
    System.err.println("Specified file is not a file: " + f.getAbsolutePath());
    f.getParentFile().mkdirs(); // Make any parent directories
    f.createNewFile(); // Make a new empty file at the specified location
ConfigFile cf = new ConfigFile(f);    
```

By making sure that the file exists, and making it if it does not, then the code won't crash. **If you give the `ConfigFile` a `File` or `String` path that does not exists, then your code may crash.** 

# `ConfigSection` and `ConfigLine`

Side note: this version of ini-reader sticks to the "definition" for ini files. The syntax can be found [here](https://en.wikipedia.org/wiki/INI_file).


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
...
```

Now, `global` contains the values of: value1, SPEED, power, and autonomous, while `intake` contains the values of: pid_p, pid_i, pid_d, motors, and v8_motors. We can also use:

```java
...
int i = 0;
List<ConfigSection> acs = new ArrayList<>();
ConfigSection t = null;
while ((t = cf.getSection(i) != null) {
    acs.add(t);
}
...
```

This is a little different from the previous section, it gives us a `List<ConfigSection>` rather than the individual `ConfigSection` objects. If you are just trying to read random configuration values, I suggest that you use the individual objects approach, but if you are trying to do some of the advanced things that the ini-reader can do, then maybe getting a `List<ConfigSection>` works better. But, more advanced things will be brought up in later tutorials.

In order to access the values stored in the `ConfigSection`, we have tons of options. 

### Raw value access

If we want to read value1 from the `ConfigSection` with raw value access, then we would use:

```java
...
int value1 = global.getLine("value1").getRawValue();
...
```

The problem with this is that this is an unsafe cast. Let's say that `value1` was changed to a `String` in the ini file, and the code isn't updated. You will then be trying to assign a `String` to an `int`, which Java will then raise an exception and stop the code. Because of this **raw value access should never be used**, and if it is, then it should be surrounded in a try/catch to catch any exceptions.

### Safer value access 

If we want to read value1 from the `ConfigSection` safely, then we would use:

```java
...
int value1 = global.getLineValue("value1", Integer.class);
...
```

This does a safe cast. In order to do that, it fetches the value by using the `.getLine(name)` method and checks the class of the of the value of the `ConfigLine` that holds that value, and the class parameter. If they do not match, then `null` is returned, so you might want to check for it later on. 

### Safest value access 


If we want to read value1 from the `ConfigSection` safely, then we would use:

```java
...
int value1;
ConfigLine line;
line = global.getLine("value1");
if (line.getClass().equals(Integer.class)) {
    value1 = line.getRawValue();
else {
    System.err.println("Error converting value1");
    value1 = 0;
}
...
```

This is a longer process, but it could be made into a function (hint hint). This is the safest method of casting, it will not return `null` if the types do not match. 

## `ConfigLine`

The `ConfigLine` stores an object's value and name when it is read into memory from the file. It uses generics, like the `List` interface does, you have to declare a type when you construct it, like `List<Integer>`. If you want to know more about the `ConfigLine`, then read it's [Javadoc](https://first-team-1699.github.io/docs/ini-reader/ConfigLine.html).