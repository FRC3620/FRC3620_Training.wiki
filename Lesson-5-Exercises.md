# Lesson 5 Exercises

## Add some composite commands, all this goes into RobotContainer.java.

Inside the setupSmartDashboardCommands() method, put code to add commands to the dashboard:
```
    SmartDashboard.putData("Sequential", new SequentialCommandGroup(
        new WaitCommand(4.0),
        new WaitCommand(6.0),
        new WaitCommand(2.0)));
```

How long it will it take to run? Try it in the simulator.

Add this to the setupSmartDashboardCommands() method:
```
    SmartDashboard.putData("Sequential", new SequentialCommandGroup(
        new WaitCommand(4.0),
        new WaitCommand(6.0),
        new WaitCommand(2.0)));
    SmartDashboard.putData("Parallel", new ParallelCommandGroup(
        new WaitCommand(4.0),
        new WaitCommand(6.0),
        new WaitCommand(2.0)));
    SmartDashboard.putData("Race", new ParallelRaceGroup(
        new WaitCommand(4.0),
        new WaitCommand(6.0),
        new WaitCommand(2.0)));
    SmartDashboard.putData("Deadline", new ParallelDeadlineGroup(
        new WaitCommand(4.0),
        new WaitCommand(6.0),
        new WaitCommand(2.0)));
```

How long it will it take for each of these to run? Try it in the simulator.

## Let's do propellor stuff.

### Create a Command named RunPropellorForeverCommand.java.

### Fill out the RunPropellorForeverCommand (it will be very similar to your RunPropellorCommand, without the timer):

Add a member variable to RunPropellorForeverCommand:
```
  double savedPower;
```

Change the constructor for RunPropellorForeverCommand to accept a power, save it, and add the subsystem requirement.
```
  public RunPropellorForeverCommand(double power) {
    savedPower = power;
    addRequirements(RobotContainer.propellorSubsystem);
  }
```

Add a line in the existing execute() method for RunPropellorForeverCommand:
```
    RobotContainer.propellorSubsystem.spinPropellor(savedPower);
```

Add a line to the existing end() method to call the spinPropellor() method for zero power:
```
  public void end(boolean interrupted) {
    RobotContainer.propellorSubsystem.spinPropellor(0);
  }
```

Add a line to the setupSmartDashboardCommands() method in RobotContainer.
```
    SmartDashboard.putData(new RunPropellorForeverCommand(0.6));
```

How long does your new RunPropellorForeverCommand run?

### Let's play with composite command and the propellor

Add to the setupSmartDashboardCommands() method in RobotContainer.
```
    SmartDashboard.putData ("Prop-Parallel", new ParallelCommandGroup(
      new WaitCommand(4.0),
      new RunPropellorForeverCommand(0.5)
    ));
    SmartDashboard.putData("Prop-Race", new ParallelRaceGroup(
      new WaitCommand(4.0),
      new RunPropellorForeverCommand(0.5)
    ));
    SmartDashboard.putData("Prop-Deadline1", new ParallelDeadlineGroup(
      new WaitCommand(4.0),
      new RunPropellorForeverCommand(0.5)
    ));
    SmartDashboard.putData("Prop-Deadline2", new ParallelDeadlineGroup(
      new RunPropellorForeverCommand(0.5),
      new WaitCommand(4.0)
    ));
```

How long it will it take for each of these to run? Try it in the simulator.

### Another way

Add to the setupSmartDashboardCommands() method in RobotContainer.
```
    SmartDashboard.putData("Decorated", new WaitCommand(0.5).deadlineWith(new RunPropellorForeverCommand(3.0)));

```

How long it will it take for each of these to run? Try it in the simulator.