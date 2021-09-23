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
**Chapter 6 Textbook** 
<br>
<br>
**Memory Overview**
<br>
Computer systems need software to operate, There are 2 main types of memory, RAM or random access memory, and ROM read only memory. RAM is volatile, meaning it will lose its information when power is lost, and ROM is not, meaning it will keep its power between power. ROM is also unchangeable, RAM is. RAM is also divided into 2 categories, DRAM and SRAM, DRAM is less expensive but slower. The reason it is slower, is because the 1s and 0s in it need to be refreshed periodically, this is the only reason that it is slower. Typical examples of SRAM is cache, examples of DRAM are RAM sticks that you install in your motherboard slots. Information can either be found in the cache, RAM or storage devices, like HDD&SSD. 
<br>
**Memory Module Types & Memory Features**
<br>
Ram speed in a system is determined by the chipset, the chipset and motherboard are very specific in design to what they need. DDR, DDR2, DDR3, DDR4 (and soon to be) DDR5 are all different sizes so they are not mixed up, then notch is always slightly off between the versions so they don't slot into the wrong motherboard accidentally. Clock speeds and sizes are generally increased with each revision of DDR. Also since laptops are designed to be smaller, you can find smaller SODIMM modules to help with size constraints, SODIMM's cannot be used in the same slots as DIMMs and vice versa. Some specific memory modules can contain, Parity (a method for checking data accuracy) non-parity, ECC, or error correcting code modules check for errors in memory in real time. They are only really used in higher end systems like servers. Buffered memory (Has extra chips to delay all transfers 1 tick to ensure accuracy, serial presence detect (extra chips to determine speeds, information about the dimm, temperature etc), Single sided/Double sided memory (amount of "banks" of memory, dual voltage(can operate at lower voltages if the motherboard supports it), and XMP (an overclocking standard for memory to get it a decent chunk faster).
<br>
<br>
**Windows Disk Caching**
<br>
A swap file is a chunk of storage space that applications can use like RAM. Generally avoided if your system has a suitable amount of ram, but can be helpful none the less, you should put your swap file on the fastest drive available to your system. All memory space in a system is divided into 4kb blocks called pages. 32 bit systems are limited to 4gb of RAM, one way to get around this is to use PAE its only supported on some motherboards, but you can get upwards of 128gb of physical memory onboard. (or just upgrade to a 64 bit system, its about time anyway but whatever)
<br>
<br>
**Monitoring Memory Usage In Windows**
<br>
Im not going to write a whole lot here because I already use task managers performance tab a decent bit, but some of the descriptions are a little helpful still. Task manager shows Memory that is, In use, Available, committed(how much memory the OS decides it needs), cached(memory that includes data that needs to be written to disk before being available), Paged Pool(Memory set aside for operating system functions that can be written to the hard drive), non-paged pool(Memory set aside for operating system functions that can not be written to the hard drive), speed, slots used, Form factor(SODIMM or DIMM) and hardware reserved(memory reserved for drivers and other hardware that OS cannot touch) 
<br>
<br>
**Flash Memory**
<br>
Flash memory is typically found in portable storage options, like SD cards, Flash Drives, Micro SD, etc. It is non-volatile, and solid state. I'm not writing any more because the rest is common knowledge. 
<br>
<br>
**Guided Questions**
<br>
<br>
**Based on the number of applications you typically run and the amount of physical RAM on your system, do you think your personal computer should use a larger or smaller page file?**
<br>
<br>
I personally don't feel the need to change the page file, but I may reduce it at some point in the future, My system has 32gb of ram running at 3200 and I could go to 64gb in the future if I want. So I don't really feel the need to have an excessively large page file. I also don't use my computer for much else besides games, schoolwork and web browsing so 32 gb will be plenary fine unless my use cases change in the future. 
<br>
<br>
**Talk about your experience with using flash memory (for example, USB flash drives) in the past. Do you think making hard drives out of flash memory rather than spinning disks would be a good decision? (We'll be discussing drives like this in more detail in a couple of weeks!)**
<br>
<br>
I use flash memory a decent bit, I have a 128gb flash drive I have been using for a long time that has served me well moving things between my PC and my laptop, however I also know that there is no way that flash memory will replace spinning hard drives just yet, the only reason is that flash is slow, like really slow, much slower than (modern) hard drives, however, that being said, I do think that Hard drives are close to being completely replaced by SSD's in the near future in peoples Personal computers. They will definitely still have a place in server setups, but with SSD's getting larger and cheaper, its only a matter of time. I'm sure that flash will one day overtake spinning hard drives too, but not just yet. 
<br>

***
--- David Morgan---