Java FlightRecorder is a profiler made by Oracle. In order to use it, you must have the Oracle JDK 8 or 9 (higher versions don't work with the run configuration). Terasology includes both an IntelliJ IDEA run configuration and (once [this PR](https://github.com/MovingBlocks/Terasology/pull/3789) gets merged) a gradle task for using it. After running the game with the profiler, a `terasology.jfr` file will be created, which can then be used in another program to analyze performance.

## IntelliJ IDEA

In order to launch the profiler with IntelliJ, run the configuration titled `TerasologyPC (Java FlightRecorder)`. This will start the game with the profiler enabled.

## Gradle

If you are not using IntelliJ, then you can launch the profiler from the command line with gradle. To do this, use the `profile` task in place of the `game` task. For example, running `gradlew jar profile` will build all of the modules and run the game with the profiler enabled.

*NOTE: The gradle task has not been merged yet, so this will not work at the moment.*