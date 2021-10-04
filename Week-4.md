_**9/29/2021 Week 4 Tech-Journal **_
***
**Storage Methods**
<br>
The simplest policy of file systems is Contiguous Allocation, this is where a files max size is determined when it is made. Linked list allocation has MS-DOS as its most popular example. The difference is each file block on disk is associated with a pointer to the next block. This has a few advantages, Files can become much larger being the biggest, but random access is bad and missing pointers can lead to loss of the remaining file. Segmented based allocation uses tables to allocate multiple regions of blocks, this gives the advantage of reducing disk seek time, with the downside of becoming fragmentated. 
<br>
<br>
**Secondary Storage**
<br>
The main purpose of a computer is to execute programs, Discs provide the bulk of secondary storages Platters on the discs have tracks, they are divided into sectors. Disk drives need to have a fast access time and disk bandwidth. When managing disc space, generally larger blocks result in more fragmentation but smaller results in more disc work. Disk managers must keep track of this free space list. Disk managers must keep track of free space lists, 1 indicates occupied, 0 indicates free. Disc scheduling is used to keep track of all of the needed I/O requests, There are multiple ways to deal with that, First come first serve, shortest seek time first, circular scan, and circular look.
<br>
<br>
**Textbook Chapter 7**
<br>
**Storage Devices Overview**
<br>
Storage devices are designed to store data, People who travel frequently use cloud based storage devices. 
<br>
**Hard Drive Overview**
<br>
Hard drives are popular ways of storing data, Mostly connected via sata, the textbook says firewire and esata too, but uh, no. They are usually mounted inside of computers, but they can also be used externally with an enclosure, or sata to usb adapter. Inside of hard drives are platters 


***
--- David Morgan---