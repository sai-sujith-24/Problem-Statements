# Concurrent Environmental Monitoring

## Problem statement

Simulate concurrent environmental monitoring using independent Java threads.

## Functionality

- Generate simulated temperature, humidity and air-quality readings at 1, 2 and 3 second intervals respectively.
- Generate 10 readings per thread during normal execution and classify readings using program-defined thresholds.
- Display alerts and combine thread statistics after all threads finish.

## Java concepts

Multithreading, Thread.sleep(), Thread.join(), interruption handling and Random.

## How to run

From this directory, using JDK 8 or later:

```bash
javac EnvironmentalMonitoringSystemV2.java
java EnvironmentalMonitoringSystemV2
```

## Source file

[EnvironmentalMonitoringSystemV2.java](EnvironmentalMonitoringSystemV2.java)
