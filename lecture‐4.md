# Operating System Basics

## Lecture Topics Covered
1. What is an Operating System?
2. Key OS Functionalities
3. Common Operating Systems
4. Operating Systems and Security
5. Common Vulnerabilities and Exploits
6. Commands for System Administrators

---

## 1. What is an Operating System?

An **Operating System (OS)** manages hardware and acts as a bridge between applications and hardware.

### Kernel vs. User Space

| Kernel Mode | User Mode |
|---|---|
| Runs the kernel | Runs applications |
| Privileged mode | Restricted mode |
| Direct hardware access | Cannot directly access hardware |
| Can access all memory | Restricted memory access |

- **Kernel:** Core component of the OS.
- **User Space:** Where normal applications run.
- **System Call:** Allows an application to request services from the kernel.
- **API:** Provides a consistent interface for applications to use OS functionality.

### Resource Management

The OS manages limited resources shared by multiple programs.

- **Time Multiplexing:** Processes take turns using the CPU.
- **Space Multiplexing:** RAM and disk space are divided between processes.
- **Isolation:** Prevents one process from interfering with another.

---

## 2. Key OS Functionalities

### Process Management

- **Program:** Static instructions stored on disk.
- **Process:** A program currently executing in memory.
- **Context Switching:** The OS saves the current process state and loads another process.

**PCB (Process Control Block):** Stores information about a process, including its CPU register state.

Context switching creates the illusion of parallel execution on a single CPU core.

### Memory Management

- **Virtual Memory:** Each process gets its own virtual address space.
- **MMU (Memory Management Unit):** Translates virtual addresses into physical RAM addresses.
- **Memory Protection:** Prevents processes from accessing each other's memory or kernel memory.
- **Segmentation Fault:** Occurs when a process accesses an invalid or unmapped memory address.

### I/O and Interrupt Management

I/O operations are much slower than CPU operations, so the CPU should not waste time waiting.

1. Process requests I/O using a system call.
2. OS puts the process into a waiting state.
3. Hardware sends an interrupt when ready.
4. CPU executes the **ISR (Interrupt Service Routine)**.
5. OS moves the process back to the ready queue.

**Interrupt:** A signal from hardware that requires CPU attention.

### File Systems

The OS provides a logical way to access storage.

- Physical storage consists of blocks/sectors.
- The OS organizes them into files, directories and paths.
- Manages filenames, permissions and timestamps.
- **Journaling:** Helps maintain file-system consistency after crashes or power loss.

### CPU Protection Levels

| Ring | Mode | Permissions |
|---|---|---|
| Ring 0 | Kernel Mode | Full hardware and memory access |
| Ring 3 | User Mode | Restricted access |

**Trap:** If user-mode code attempts a privileged instruction, the CPU transfers control to the OS to handle the violation.

---

## 3. Common Operating Systems

### Unix / Linux

**Unix philosophy:** Everything is a file.

- Hardware, sockets and data can be accessed through file descriptors.
- Small tools can be combined using pipes.
- Linux is technically the kernel, created by Linus Torvalds in 1991.
- Linux is monolithic: drivers run in kernel space.
- **Linux Distribution:** Linux kernel + GNU tools + package manager + desktop environment.
- macOS uses Darwin (XNU, based on Mach and BSD).

### Windows vs. Unix

| Unix / Linux | Windows |
|---|---|
| Configuration commonly uses text files | Uses the Windows Registry |
| Resources accessed through file descriptors | Resources represented as objects |
| Uses file permissions and optional ACLs | Uses Access Control Lists (ACLs) |
| Tools like `grep` can search configuration files | Registry has its own query tools |

**Windows Handles:** References to system objects. Access checks happen when a handle is created, such as with `CreateFile` or `OpenProcess`.

---

## 4. Operating Systems and Security

### Trusted Computing Base (TCB)

The **TCB** consists of all hardware, firmware and software responsible for enforcing a system's security policy.

The OS acts as a gatekeeper between:

- **Subjects:** Users and processes.
- **Objects:** Files, hardware and other resources.

For protected operations, the OS checks:

1. **Authentication:** Who are you?
2. **Authorization:** Are you allowed to do this?

**Complete Mediation:** Every access must be checked, every time.

### Authentication

- **Identification:** Claiming an identity (username).
- **Verification:** Proving the identity (password, biometric or key).

**Password Hashing:**
- Passwords should never be stored in plaintext.
- The OS stores a cryptographic hash of the password.
- During login, the entered password is hashed and compared with the stored hash.

### Access Control

| Type | Meaning | Example |
|---|---|---|
| DAC (Discretionary Access Control) | File owner decides permissions | Linux `chmod` |
| MAC (Mandatory Access Control) | System policy decides permissions | SELinux |

- DAC allows owners to change permissions.
- MAC permissions cannot be overridden by ordinary users.
- Malware running as a user may be able to change files that user owns under DAC.

### Principle of Least Privilege

A process should only have the minimum permissions necessary to perform its job.

**Why?**
- Limits the damage if a process is compromised.
- Reduces the attacker's available permissions.
- Limits the blast radius of an attack.

### System Logs

Logs record events such as:
- Successful and failed logins.
- Use of `sudo`.
- System crashes.
- Service activity.

| OS | Log Location / Tool |
|---|---|
| Linux | `/var/log/` and systemd journal |
| macOS | Unified Log |
| Windows | Event Viewer (`.evtx` files) |


#### Useful Log Commands

Linux:
```bash
journalctl -u ssh --since "1 hour ago" -p err
journalctl -b       # Current boot
journalctl -b -1    # Previous boot
journalctl -k       # Kernel messages
journalctl -f       # Follow live