<!---
render this to pdf with
pandoc -V papersize:letter -V geometry:margin=.5in --output Lesson-3-Help.pdf Lesson-3-Help.md
-->

# Lesson 3 Help

## Create PropellorSubsystem.java.

## Create RunPropellorCommand.java.

## Modify RobotContainer.java

Declare a member variable:
```
  // subsystems here
  public static PropellorSubsystem propellorSubsystem;
```

Add a line to the existing makeSubsystems() method:
```
    propellorSubsystem = new PropellorSubsystem();
```

Add a line to the existing setupSmartDashboardCommands() method:
```
  SmartDashboard.putData(new RunPropellorCommand());
```

## Modify PropellorSubsystem.java.

Declare a member variable:
```
  Spark propellorMotor;
```

Assign the member variable inside the existing constructor:
```
  /** Creates a new PropellorSubsystem. */
  public PropellorSubsystem() {
    propellorMotor = new Spark(1);
  }
``` 

Create a spinPropellor method:
```
  public void spinPropellor(double power) {
    propellorMotor.set(power);
    SmartDashboard.putNumber("propellor.power", power);
  }
```

## Fill out the RunPropellorCommand class:

Add a line to the existing constructor to add the PropellorSubsystem as a requirement:
```
  public RunPropellorCommand() {
    // Use addRequirements() here to declare subsystem dependencies.
    addRequirements(RobotContainer.propellorSubsystem);
  }
```

Add a line to the existing execute() method to call the spinPropellor() method for half power:
```
  public void execute() {
    RobotContainer.propellorSubsystem.spinPropellor(0.5);
  }
```

Add a line to the existing end() method to call the spinPropellor() method for zero power:
```
  public void end(boolean interrupted) {
    RobotContainer.propellorSubsystem.spinPropellor(0);
  }
```
<div style="page-break-after: always"></div> \newpage

## A Better RunPropellorCommand

Add a member variable to RunPropellorCommand:
```
  double savedPower;
```

Change the constructor for RunPropellorCommand:
```
  public RunPropellorCommand(double power) {
```

Add a line to the constructor for RunPropellorCommand:
```
    savedPower = power;
```

Change the line in the execute() method for RunPropellorCommand:
```
    RobotContainer.propellorSubsystem.spinPropellor(savedPower);
```

Change the setupSmartDashboardCommands() method in RobotContainer.
```
    SmartDashboard.putData(new RunPropellorCommand(0.4));
```

## Joysticks

Add this code to the configureButtonBindings() method in RobotContainer.
```
    Trigger button1 = new JoystickButton(driverJoystick, 1);
    button1.whileTrue(new RunPropellorCommand(-0.2));
```