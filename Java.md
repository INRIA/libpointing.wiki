### Setup

In order to use Java bindings, one needs to include libpointing.jar into the project and indicate the native `libpointing`-library. For Mac and Linux libpointing.jar is installed into `/usr/local/lib`.

#### Eclipse example for Mac OS X

1. Please install libpointing
2. Open Eclipse and create a new Java project

<br>
<img src="http://libpointing.org/img/java-new-project.png" alt="New Java project" width="50%">
<br>
3. Click next, choose *Libraries*-tab and click *Add external JARs*
<br>
<img src="http://libpointing.org/img/java-external.png" alt="Add external JARs" width="50%">
<br>
4. Select libpointing.jar and click Finish
5. Goto Run->Run Configurations, select *Arguments*-tab and write `-Djava.library.path=/path/to/native/pointing/library/` into VM arguments.
<img src="http://libpointing.org/img/java-arguments.png" alt="VM arguments" width="50%">
<br>
6. Enjoy

### Syntax

To create objects with URIs, constructors are used. Example:

```java
PointingDevice input = new PointingDevice("any:?debugLevel=1");
DisplayDevice output = new DisplayDevice("any:");
TransferFunction func = new TransferFunction("system:", input, output);
```

In order to obtain raw HID data from a `PointingDevice` inherit from `PointingDeviceListener`, implement callback method and then add an object of this listener to `PointingDevice`.

Please find some examples [here](Examples).
