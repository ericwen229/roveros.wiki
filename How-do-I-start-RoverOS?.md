One possible approach (there may be others):
1. Build the project into a `.jar`
2. Prepare a `.properties` file with all required properties
2. Start the server with `java -jar roveros.jar application.properties`

Notice that RoverOS doesn't implement the actual navigation functionalities. It simply sends ROS messages to the ROS modules that actually implement them. Make sure the other ROS modules are started before RoverOS is started.