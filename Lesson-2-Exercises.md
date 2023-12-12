You need to add these lines in the declarations for class Robot. Put them below the declarations for dateAtInitialization (line 32 or so).

```
  DoubleEntry aEntry, bEntry, xEntry;
```

At the end of method robotInit() add this lines:

```
    aEntry = NetworkTableInstance.getDefault().getDoubleTopic("/SmartDashboard/a").getEntry(0.0);
    bEntry = NetworkTableInstance.getDefault().getDoubleTopic("/SmartDashboard/b").getEntry(0.0);
    xEntry = NetworkTableInstance.getDefault().getDoubleTopic("/SmartDashboard/x").getEntry(0.0);
    aEntry.set(0.0);
    bEntry.set(0.0);
```

At the end of method robotPeriodic(), add these lines:

```
    double a = aEntry.get();
    double b = bEntry.get();
    double x = a / b;
    xEntry.set(x);
```

You'll need to fix up some imports.