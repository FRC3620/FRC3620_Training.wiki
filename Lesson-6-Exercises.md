# Lesson 6 Exercises

## https://programmingdesignsystems.com/color/color-models-and-color-spaces/index.html

Look at the sections on RGB and HSV, play with them for a couple of minutes.

## Merge the "origin/Lesson6" branch into your branch (see slide deck).

You should now have a VisionSubsystem class.

## Fix RobotContainer to make a VisionSubsystem.

Declare a member variable of type "VisionSubsystem" named "visionSubsystem".
```
  public static VisionSubsystem visionSubsystem;
```

Inside the makeSubsystems() method, initialize the visionSubsystem variable.
```
    visionSubsystem = new VisionSubsystem();
```

## Create a command to watch for a block.

Make a copy of your RunPropellorCommand.java file, name it WatchBlockCommand.java.

Go into your WatchBlockCommand.java, change the class declaration to have the name WatchBlockCommand. Fix all the red snakes.

Change the execute() method:
```
  public void execute() {
    Contour contour = RobotContainer.visionSubsystem.getBiggest();
    if (contour.area > 0) {
      if (contour.getX() > 160) {
        RobotContainer.propellorSubsystem.spinPropellor(0.2);
      } else {
        RobotContainer.propellorSubsystem.spinPropellor(-0.2);
      }
    } else {
      RobotContainer.propellorSubsystem.spinPropellor(0);
    }
  }
```

Change the isFinished() method:
```
  public boolean isFinished() {
    return false;
  }
```

## Make your new command show up on the Dashboard.

Add to the setupSmartDashboardCommands() method in RobotContainer.java:
```
    SmartDashboard.putData(new WatchBlockCommand(0));
```

## Try it.

Run your program, wave pieces in front of the camera. Look into the network tables under GRIP to see if the data changes.