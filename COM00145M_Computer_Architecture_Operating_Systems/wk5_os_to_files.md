# Week 5 - From Operating System to Files

* Demonstrate an understanding of Operating systems models and hierarchies, types and standards in brief- Linux, Dos, OSX, graphical OS, and has awareness of specialised OS eg RTOS
* Show appreciation of how programs run, scheduling, and how their characteristics can be measured, and implications for resource utilisation, memory management, and the relevance of recent processor developments in supporting OS capabilities.

### Lesson 1 - Going Deeper
Static memory allocation - allocating memory as soon as the program is
started, and retaining that fixed amount of memory for as long as the
program is running.

Dynamic memory allocation - using a kernal function to request space on the
heap during program execution. In C, this is `malloc` family.

There's also the "standard" memory, that is allocated on the stack instead.

Any memory allocated has to be released back to the OS. This is called "freeing"
or "releasing" memory. memory doesn't have to be freed in the order it's
allocated, which can result in memory fragmentation where some memory has been
freed by the space next to it in RAM hasn't. This has a performance
implication.

Static linking - all libraries are compiled down into the executable
    - Larger executable size
    - repeated code on the system
    - Faster execution speed
Dynamic linking - libraries are loaded into memory as they're called.
    - Requires the user to install the libraries too
    - Initial memory footprint of the executable is smaller
    - Once a library is no longer needed, it can be unloaded

In theory, a process should not be able to access another process's
memory unless the OS explicitly states so. This is for security and
resilience.

Virtual memory
* Also called logical memory
* logical address space can be larger than the physical address space
* Most logical memory is stored on a longer-term storage medium such as an SSD
* This memory can be swapped onto physical memory when required
* The process of flipping between virtual and physical memory is called
"swapping" or "paging".
* Paging has performance penalties, as you have to take time to move the values
from virtual to physical memory and vice-versa.
* Thrashing - two processes fighting for limited physical memory and constantly
swapping. In this scenario, a lot of time is spent waiting for disk transfers
to catch up. The obvious solution is to "buy more ram lol"

IPC - Inter-Process Communication - two processes intentionally communicating
in a way that is controlled by the OS
Pipe - a one-way condiut for sending data, usually a kernal/OS controlled
function
    - Usually a buffer of a few thounsand bytes
    - FIFO object
    - Created at runtime by a process - they can only exist between threads/processes
        created by the root process
    - A named pipe has a fixed name and can be looked up by a process to see
        if it exists/has been created by another process.
        - This allows for pipes between processes that don't share a root

Message queues and producer-consumer models
- point-to-point - single producer, single consumer
- fan-out - single producer, multiple consumers (1-many)
- fan-in - multiple producers, single consumer (many-1)
- collective - multiple producers, multiple consumers

Message queue - a process that can post information to a queue to send to
multiple processes.
    - Any of multiple consumer processes can take the next message from the
    queue and process it.
    - the consumers can choose to put the message back in the process if needed
    - Message queues send structured data, whereas a pipe only sends a byte stream

Partitioning - creating regions on a drive that are managed separately
Fixed size partitioning - regions are created once with given sizes, these don't
    all have to be equally sized.

Page table - stores the frame location for each page of the process (in logical memory?)
    - This uses a hash table data structure.
Page Fault - when the memory is moved from RAM to a disc. This is NOT an actual fault.
Demand paging - each page of a process is brought into memory only when it's needed.

---
Physical memory - The actual volatile memory on a computer's circuits, usually called RAM.
(Random Access Memory). This is a restriction only in that it limits the number of processes
that can be active at any one time.

Virtual memory - this is using non-volatile memory, such as a hard drive, in place of RAM to
allow for more processes and data to be stored. Information is stored in virtual memory in
a process called swapping or paging.

Thrashing is the repeated swapping of memory from physical to virtual memory. Each process
swap involves searching and moving values around, and repeatedly doing this will slow down
each process and incur more swap time as disk access and reading is relatively slow.

### Lesson 2 - File Systems
In a file system, every file is a separate data entity.

Disks are broken into sectors of a set size. If a file is exactly that size, great
Otherwise, it's likely there will be empty space.

As files can go over multiple sectors, their parts have to be tracked using a
File Allocation Table.

File systems
* track identities of files on a disk
* knows which sectors relate to which file
* confirms to a standard to make disks available across systems
* achieves a degree of efficiency
* fault tolerance
* May provide security

Not every drive will have a boot sector, but the ones storing OS's will as
they need to be booted from. Other drives can just be used as secondary
storage drives

Spanned volumes - multiple drives combined into one volume/pool of memory
    - RAID utilises this


### Task 1 - File Systems Knowledge Check
* Disk 1 is split into two partitions of roughly 75%/25% split
* Volume C is pooled together across two drives
* Disk 4 has a boot partition of roughly 25%, meaning it's the only bootable
drive in the diagram

Three ways in which the ability to access and change a file can be controlled by an OS
* Moving a file's contents to different sectors during defragmentation
* Change permission on a file (read-only)
* Hide the file or parent directory
* Set the file to be owned by a specific group

Root directory - the top of a directory structure, usually represented by a tree,
with permissions applied to every subdirectory and file
Symbolic Link - a type of file in one directory path that links to a file or subdirectory
in another path on the filesystem

### Lesson 3 - File Formats and Storage Options
File compression - allows for a file to take up less space on the disk than
it will when it's loaded into RAM.

Huffman compression and LZSS compression.

file encryption - transform the data into another form using a mathematical
process. There are multiple algorithms.

File formats
* The file extension tells the program what type it is
* Files usually have a header containing essential information
    *ex: version of the file format

File size is not always the same as the amount of space taken up on a drive,
due to the usage of sectors. If a file doesn't fill a whole sector, the drive
space taken will also include any empty parts of a sector.

Compression ratio = old size / new size

Compression efficiency depends on:
    * Quality of the algorithm
    * The file type - some algorithms are better for specific data types

Run Length Encoding
* lossess data compression
* Converts a sequence of bytes into a count of bytes. Ex
```
a,a,a,a,a,b,b,b,c
```
will be encoded into
```
5,a,3,b,1,c
```
Because there are 5 `a` chars, 3 `b` chars and 1 `c` char.
* useful for encoding pixels on a screen
