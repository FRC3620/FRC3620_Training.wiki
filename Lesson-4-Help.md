<!---
render this to pdf with
pandoc -V papersize:letter -V geometry:margin=.5in --output Lesson-4-Help.pdf Lesson-4-Help.md
-->

# Lesson 4 Help

## Add a timer to the RunPropellorCommand.

### Modify RunPropellorCommand.java.

Declare a member variable:
```
  Timer timer;
```

Assign the member variable inside the existing constructor:
```
  public RunPropellorCommand(double power) {
    savedPower = power;

    timer = new Timer();

    // Use addRequirements() here to declare subsystem dependencies.
    addRequirements(RobotContainer.propellorSubsystem);
  }
``` 

Add code to the initialize() method to reset and start the timer.
```
  public void initialize() {
    timer.reset();
    timer.start();
  }
```

Add code to the execute() method to change the power.
```
  public void execute() {
    double power = savedPower;
    if (timer.hasElapsed(2.0)) { // check for 2s
      power = savedPower / 3; // one third power
    } else if (timer.hasElapsed(1.0)) { // check for 1s
      power = savedPower / 2; // half power
    } else {
      power = savedPower; // full power
    }
    RobotContainer.propellorSubsystem.spinPropellor(power);
  }
```

Add code to the end() method to stop the timer.
```
  public void end(boolean interrupted) {
    timer.stop();
    RobotContainer.propellorSubsystem.spinPropellor(0);
  }
```

Add code to the isFinished() method to indicate when we are done.
```
  public boolean isFinished() {
    return timer.hasElapsed(5.0);
  }
```

### Try it.

## Run multiple RunPropellorCommands back to back.

### Create a SequentialCommandGroup named ForwardAndBackCommand.

### Flesh out ForwardAndBackCommand.java.

Add an addCommands call to the constructor:
```
  public ForwardAndBackCommand() {
    // Add your commands in the addCommands() call, e.g.
    // addCommands(new FooCommand(), new BarCommand());
    addCommands(new RunPropellorCommand(0.5), new RunPropellorCommand(-0.5));
  }
```

### Add the command to the dashboard.

Add code to the setupSmartDashboardCommands() method of RobotContainer.
```
  private void setupSmartDashboardCommands() {
    SmartDashboard.putData(new RunPropellorCommand(0.4));
    SmartDashboard.putData(new ForwardAndBackCommand());
  }
```

### Try it.

## Using the joystick to control the propellor.

### Add this method to RobotContainer.

```
  public static double readSpinJoystick() {
    return driverJoystick.getRawAxis(0);
  }
```

### Create a Command named RunPropellorFromJoystickCommand.

### Flesh out RunPropellorFromJoystickCommand.java.,

Add the subsystem requirement to the constructor.
```
  public RunPropellorFromJoystickCommand() {
    // Use addRequirements() here to declare subsystem dependencies.
    addRequirements(RobotContainer.propellorSubsystem);
  }
```

Flesh out the execute() method.
```
    double power = RobotContainer.readSpinJoystick();
    RobotContainer.propellorSubsystem.spinPropellor(power);
```

Flesh out the end() method.
```
  public void end(boolean interrupted) {
    RobotContainer.propellorSubsystem.spinPropellor(0);
  }
```

### Add the command to the Dashboard.

Add code to the setupSmartDashboardCommands() method of RobotContainer.
```
  private void setupSmartDashboardCommands() {
    SmartDashboard.putData(new RunPropellorCommand(0.4));
    SmartDashboard.putData(new ForwardAndBackCommand());
    SmartDashboard.putData(new RunPropellorFromJoystickCommand());
  }
```

### Try it.


