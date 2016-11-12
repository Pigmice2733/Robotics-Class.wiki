Putting a camera on the robot can help the drivers to see, especially when trying to shoot a ball into a goal from across the field. The HD-3000 camera is an easy camera first recommends. While it cannot be used for vision tracking, it does provide clear, real time footage and is very easy to set up. 

1. Plug the camera into the USB port on the robotRIO.
2. Turn on the robot and connect to it.
3. Search http://172.22.11.2 in the browser and check the name of the camera. It should be in the form of camX where X is a positive integer.
4. Add this code to the Robot class: 

     CameraServer server;
5. Add this code to the init() method in the Robot class: 

     server = CameraServer.getInstance();
     server.setQuality(50);
     server.startAutomaticCapture("camX");
6. Deploy the new code to the robot.
7. While driving the robot, select the "camera HW" option from the FRC smart dashboard.
![How to select the camera in FRC Dashboard](http://i.imgur.com/WCnqwZL.png)