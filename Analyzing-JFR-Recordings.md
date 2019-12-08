Java FlightRecorder produces very detailed logs. The files it outputs are not human readable and require an external program to understand what is going on. Java Mission Control is the most common way to view these files, although it is not the only one.

## Using Java Mission Control

Java Mission Control comes with the Oracle JDK. To use it, assuming you have the Oracle JDK installed and in your path, simply run the command `jmc -open terasology.jfr`. Java Mission Control displays a *lot* of information about the recording, so understanding how exactly to read through all of it is very important. This wiki page only goes over the basics of Java Mission Control, but they should be enough for basic performance profiling.

### Hot Methods

"Hot methods" are methods that spend a lot of time executing. This is determined by their "sample count". To arrive at this number, FlightRecorder frequently samples which method is currently executing at the time, then adds up how many times each method is sampled in total. Because of this, the sample count measures not only how much time a method takes to execute, but also how often it is called, or, in other words, the *total* time a method spends executing throughout the whole program.

To view hot methods in Mission Control, go to the `Code` section on the left sidebar, then select the `Hot Methods` tab on the bottom navigation bar. This shows a list of every method sampled in order of most to least sampled, with their sample counts, percentage of total samples, and bars representing their percentages. Clicking on the triangle next to each method will expand it, going one layer back in the stack trace and showing how often it was called by each other method. These methods can be expanded as well, going all the way through the stack trace. This tells you not only which methods are being called a lot, but *where* those calls are coming from.

[[images/jmc_methods.png]]

While hot methods aren't necessarily the ones which are ruining performance, they are the ones executing the most, so performance improvements there will help far more than improvements elsewhere. Although looking through the hot methods can help pinpoint specific performance issues, the main use of hot methods is to figure out, in general, how the program can be made more efficient, not how efficient it is at the moment.

### General Performance Information

Hot methods are good for finding where changes need to be made, but it is also important to be able to determine for sure whether any changes actually have an impact or not. To do this, Mission Control allows you to view information about memory and CPU usage from throughout the runtime of the program.

The `General` tab of the left sidebar gives lots of broad information about CPU and memory usage. The `Overview` tab of `General` shows information about both CPU and heap (memory) usage over time, found in their respective tabs within the `Overview` screen. This information can be used to determine how changes in code affect the game's performance. One important note is that the heap usage naturally shows a sawtooth-like pattern due to Java's garbage collection; so sudden drops in heap usage generally mean that there was a garbage collection, not that the game suddenly improved its performance. Both CPU and heap usage are also timestamped with the system clock's time at which they were recorded, so keeping track of what time you perform certain actions within the game can help to explain what causes spikes in the graph. To get a closer look at the graph, you can highlight to zoom in, or click and drag the ends of the bar at the top to change the zoom and area you are viewing.

[[images/jmc_cpu.png]]
[[images/jmc_heap.png]]

## Flame Graphs

Java Mission Control is a very good profiling tool, but in some cases, it has a lot more features than you really need. If you only need to check out hot methods, a flame graph can be a good visual representation. Flame graphs show the method sampling information in an interactive graphical format.

[[images/terasology.jfr.svg]]

This flame graph was created from a Terasology flight recording. To enable interactive features, open the image in a new tab.

The bottom of the graph represents the base of the stack trace, essentially the place from which all other methods are called. From there method calls are displayed directly above the method which called them. The color of each block is irrelevant; they are colored randomly so that they are easier to tell apart. Their width represents their relative sample count, similar to Mission Control. Importantly, since flame graphs use a bottom-up approach instead of a top-down one like Mission Control, the sample count illustrated represents not the total number of times each method was sampled, but the total number of times a sample included a call from each method. So whereas in Mission Control the main method would barely be visible since its primary purpose is to call other methods, hence it spends very little time executing on its own, a flame graph shows the main method as a very large block since even if it's not *directly* executing, the methods that are executing trace back to it. Clicking on a block zooms into only that stack trace for closer examination. Ctrl+F can also be used to highlight blocks containing specific names. A full description of flame graphs is available [here](https://queue.acm.org/detail.cfm?id=2927301).

To create a flame graph, use [this](https://github.com/lhotari/jfr-report-tool) utility. In order for it to work, you must be using bash. On Windows, it is recommended that you use Git Bash. Clone the repository and `cd` into it. If necessary, mark the file `jfr-report-tool` as executable. Then, run it with the absolute path of the `terasology.jfr` file created by Java FlightRecorder, and it will create a `terasology.jfr.svg` file in the same directory. This file can be easily viewed in a web browser.