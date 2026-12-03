
# Homework
>How does the system keep track of the connection between the string filename argv[i] passed to open(), and the resulting integer file descriptor fd?

索引节点 inode 和 文件描述符表的解析与原理；（文件是怎样被打开的）
思路 : system call ->  kernel data structure (File Table\File Descriptor Table) -> sys_open 解析过程
参考阅读：OSTEP - [文件系统](文件系统.md)

```

```


# Exercises
>Write a program that uses UNIX system calls to “ping-pong” a byte between two processes over a pair of pipes, one for each direction. Measure the program’s performance, in exchanges per second.

# Lab - Utilities

