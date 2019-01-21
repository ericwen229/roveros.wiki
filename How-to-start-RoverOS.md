One possible approach (there may be others):
1. Build the project into a `.jar`
2. Prepare a `.properties` file with all required properties
2. Start the server with `java -jar roveros.jar application.properties`

Notice that RoverOS doesn't implement the actual navigation functionalities. It simply sends ROS messages to the ROS modules that actually implement them. Make sure the other ROS modules are started before RoverOS is started.

For now the RoverOS starts two servers at two different ports. The video server constantly broadcasts base64 encoded jpeg images to clients (as a plain string). The navigation server accepts requests to do pose estimation and navigation. The format of the requests are:

```
{"type":"pose_estimate", "x":0.5, "y":0.5, "angle":0.5}
{"type":"navigation_goal", "x":0.5, "y":0.5, "angle":0.5}
```

Field `x`, `y` and `angle` are floating point numbers between 0.0 and 1.0. Field `x` and `y` specify a position relative to the bottom left corner of the map. The bottom left corner has coordinate x=0 and y=0, and the top right corner has coordinate x=1 and y=1. Field `angle` specifies the orientation of the pose. Rotating for 360 degrees starting from the right direction, `angle` goes from 0.0 to 1.0.