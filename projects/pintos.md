[← All projects](https://github.com/anishrw/anishrw#project-directory)

# Pintos operating system · CS 439

My teammate and I extended the Pintos teaching kernel across four assignments.

## Threads

We worked on priority scheduling and timed sleep. A thread waiting for a timer should stop competing for the CPU and return to the ready queue when its wake time arrives.

## User programs

We implemented process startup, argument passing and system calls. We traced how a parent waits for a child and collects its exit status.

## Virtual memory

We connected page faults to a supplemental page table, physical frames and swap. Our clock-based eviction logic had to skip frames that the kernel was still using.

## File systems

We worked on directory traversal and inode indexing. We used direct, indirect and doubly indirect blocks so files could grow beyond the space addressed directly by an inode.

Class restrictions require me to keep the source code private. If you’d like to see a project, contact me at [anish.nishr@gmail.com](mailto:anish.nishr@gmail.com) or [linkedin.com/in/anishroy123](https://www.linkedin.com/in/anishroy123/) for a walkthrough of what I can share.
