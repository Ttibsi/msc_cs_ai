1.
The stored program is code that is written directly to EPROM that is read as part of startup. The data is read by the CPU, usually via the system bus from another chip on a motherboard. Within the Von Neumann archtecture, the processor, main memory, and IO device usually share a bus that allows for data transfer between different locations. A benefit here is that there is no travel restriction between what data can be read. 
However, this data flow can be restricted by the amount of bandwidth on the system bus, which is called the Von Neumann bottleneck. Data flow restrictions can slow down operations and restrict user input times, which would impact any real-time input required. In modern systems, this is overcome by adding additional buses between different parts of the system to allow for more direct data flow without the restrictions of the system bus. These other buses can often have higher data flow rates as they're closer together in some cases.
The traditional Von Neumann architecture is suboptimal for a real-time system due to this data flow restriction. Specific input/output components, such as sensors or email alerts via a network, have to be accurate to ensure the device's readings aren't off - for example, in the recent case of a chlorine level detector in a swimming pool. Often, a VN machine caches values to memory within the processor to speed up performance when values are required often. However, in this case, if a sensor reads a value, which is stored to main memory, and the processor only reads the cached version, any processing or alerting performed will be incorrect, to possibly dangerous results.
This could be mitigated by instead designing your device around the Harvard architecture. Separating data and information flows into separate tracks allows for faster data processing as the sensor values can reach the CPU faster, and reducing the number of cache spaces in that specific processor - often antithetical to the approach a general purpose processor would be used. While this may make specific processors more expensive to manufacture, and the boards requiring more copper for more bus tracks will also affect the price, in the modern world, these components are so cheap that a slightly higher price won't have a major impact

2.

0x00000000 - 0x00007FFF (ROM)

0x00008000 - 0x0000BFFF (RAM)

0x0000C000 - 0x0000FFFF (Flash)

0x00010000 - 0x00012000 (IO)

0x00012000 - 0x00020000 (Unused)

Total used capacity: 72Kb (73128b)

Unused capacity: 56Kb (57344b)

IO devices require a 4-byte alignment as a standard size of data to write. The system can't know what IO devices are going to be connected during boot, or further on during the lifetime of the device, as the standard USB protocol uses plug-and-play to add and remove devices at any time. Because of this, during boot, the system allocates 32 bytes for each device to be connected. One downside of this is that there does often end up being wasted space in memory, but this is a tradeoff that is worth having for the user's peripherals to just work.

Embedded systems however only have very little memory, often all soldered to the board. The peripherals to be used are often known and restricted, and instead of using USB, sometimes get connected via a Serial port, all of which makes allocating memory at startup easier to calculate. System memory is often mapped directly to the size of these known components. This allows for faster access and decoding at the trade off of future expansion, which may just require a memory redesign

3.

4.
a. rotational latency = 60 sec / 5400RPM = 110ms = 110ms per revolution
b. 200 sectors = 110ms, 1 sector = 55us average transfer time
c. speed in seconds = 5400 / 60 = 90 revs per seconds
data per second = 512bytes * 90 = 46080bytes = 45MB/s = 42.9 MiB/s
d. There are a number of factors involved with disk performance, such as searching time, where the playhead in the hard drive has to move round and find the starting point of the data it wants to transfer. Data fragmentation can also add some extra timing offsets as the playhead searches for the next sector to transfer. 

5.
a. 80 * (16ms + 4ms) = 1600ms. Useful time = 80%
b. CPU share = 0.5% (1sec / 20ms), repeat interval = 1580ms = 1.5s
c. (40 * 20ms) + (40 * 4ms) = 960ms, CPU share = 0.4%, CPU utilisation = 50%
d. Yielding and switching still has an overhead of switch time, and the smaller useful CPU time given to a task, the more overhead switch time will take. However, yielding is the most common approach to implement multple tasks/threads executing "at once"
