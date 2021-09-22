_**9/22/2021 Week 3 Tech-Journal **_
***
**Memory Management**
<br>
Memory is increasing rapidly, and for good reason, because programs and program sizes are growing just as fast. Memory management modules are responsible for keeping track of free vs allocated memory. Partitioning your memory is when you divide it for multiple tasks. There is fixed and variable partitions, Fixed partitions is when memory is split into multiple sections. Variable partitions allows changes to the partition sizes. Virtual memory is something to be avoided, it is used when the amount of memory required is over the amount of memory available. Virtual memory uses outside devices like the hard drive to get some slower and temporary memory. In paging, the physical memory is divided into pages. When a program is executed its pages are loaded into system memory. Memory management does Relocation, protection, sharing, continuous organization and non-continuous organization. 
<br>
<br>
**Process Management**
<br>
Processes are different programs that are in execution. Any process is a unit of work in a system, and there are many that are concurrent at the same time. Operating systems are used to keep track of all of the existing processes at once. Processes need certain resources in a system, CPU time, memory, files, I/O devices, all of these are used accomplish its tasks. There are 3 main processing states, Executing, where processes are running and has control of the CPU, Waiting, where the CPU is currently busy and the process can still run. There is Blocked, where the process is waiting for I/O. Suspended is where the os has not yet placed the process on the ready line. And finally Ready, where the process is in memory. Threads are independent scheduled parts of a single program. Tasks are multithreaded if it is composed of several sub-processes. All computer resources are scheduled before use, this is central to any operating system. Scheduling is used to increase throughput, throughput is an amount of work accomplished in a given time frame. There are a couple choices for scheduling, with different goals in mind, Maximize throughput, where you get as much work done as possible. Be predictable, Minimize overhead (don't waste resources), Balance resource use, Balance response and utilization, avoiding indefinite postponing, enforce the system priorates, give preference to processes holding key resources, and finally Degrade gracefully under heavy loads, basically meaning dont collapse under pressure, just get your job done. 
<br>
<br>
**IN PROCESS** 


***
--- David Morgan---