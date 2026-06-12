# Linux Kernel — Flow & Explanation

## 1. What is the Linux Kernel?

The **kernel is the heart (core) of the Linux system**. It is the layer that sits
**between your programs and the hardware**. Programs are not allowed to touch
hardware directly — they must ask the kernel to do it for them.

The kernel manages:

- **Process management** — running programs and scheduling the CPU
- **Memory management** — giving and freeing RAM
- **Device / driver management** — disk, keyboard, network card, etc.
- **Filesystem & networking** — reading/writing files, sending/receiving data

---

## 2. The Layers

```
+---------------------------------------------+
|   USER SPACE (programs you run)             |
|   shell (bash), ls, browser, vim ...        |
+---------------------------------------------+
                    |
                    |  system calls (syscalls)
                    v
+---------------------------------------------+
|   LINUX KERNEL                              |
|   process | memory | drivers | filesystem  |
+---------------------------------------------+
                    |
                    |  device drivers
                    v
+---------------------------------------------+
|   HARDWARE                                  |
|   CPU | RAM | Disk | Network Card (NIC)     |
+---------------------------------------------+
```

- **User space** = the programs you use (shell, `ls`, browser).
- **Kernel** = the manager that controls access to hardware.
- **Hardware** = the physical machine (CPU, RAM, disk, network).
- The bridge from a program to the kernel is called a **system call (syscall)**.

---

## 3. Example: what happens when you type `ls`

```
You type "ls" and press Enter
        |
        v
Shell (bash) reads the command
        |
        v
Shell asks the KERNEL to start the `ls` program
        |
        v
`ls` program asks the KERNEL (via a system call) to read the directory
        |
        v
KERNEL talks to the DISK / filesystem and gets the file list
        |
        v
KERNEL returns the list to `ls`
        |
        v
`ls` formats it and prints the file names on your screen
```

**Key point:** `ls` is a **separate program**, not part of the kernel. The shell
and `ls` live in user space; they *ask* the kernel to do the hardware work
through system calls.

---

## 4. The Big Idea to Remember

> Programs cannot touch hardware directly. Every time a program needs the disk,
> network, memory, or CPU, it goes **through the kernel** using a **system call**.

This happens **every time** a program needs hardware access — not just for `ls`,
but for browsers, editors, every program on the system.
