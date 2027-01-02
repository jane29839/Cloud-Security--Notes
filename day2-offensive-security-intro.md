# TryHackMe – Linux Fundamentals

**Project Category:** Linux / Operating Systems / Cybersecurity Fundamentals

**Difficulty:** Beginner

**Tools & Technologies:** Linux terminal, TryHackMe, Linux command-line utilities

**Project Status:** Completed

## 1. Project Overview

This project involved completing a Linux Fundamentals laboratory on TryHackMe to develop practical experience using the Linux command line.

The exercise introduced essential terminal commands used to navigate directories, inspect files and search for information. I practised using commands such as `ls`, `cd`, `cat` and `grep` to interact with the Linux file system without relying on a graphical user interface.

The purpose was to develop foundational Linux skills that are useful in system administration, networking and cybersecurity.

## 2. Problem Statement

Linux is widely used in computing environments, including servers, cloud infrastructure and cybersecurity operations.

Understanding how to interact with Linux through the command line is important because many technical tasks involve navigating file systems, accessing information and investigating system activity.

This project addressed the need to develop basic command-line knowledge and become comfortable working in a text-based computing environment.

## 3. Project Objectives

The main objectives were:

- Understand how to navigate the Linux file system.
- Learn basic Linux terminal commands.
- Access and read the contents of text files.
- Search for specific information within files and log data.
- Understand common terminal error messages.
- Develop basic troubleshooting and problem-solving skills.

## 4. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| TryHackMe | Provided the guided Linux learning environment. |
| Linux terminal | Used to enter commands and interact with the file system. |
| `ls` | Listed files and directories. |
| `cd` | Changed the current working directory. |
| `cat` | Displayed the contents of text files. |
| `grep` | Searched files for specific text or patterns. |

These commands were selected as they provide a foundation for interacting with Linux systems and handling files through the terminal.

## 5. Technical Implementation

**Phase 1: Planning and Preparation**

I accessed the Linux Fundamentals laboratory on TryHackMe and reviewed the instructions. I then used the provided learning environment to practise entering commands into the Linux terminal.

**Phase 2: Implementation**

I practised several basic Linux commands:

1. **Directory navigation using `ls`:** I used this command to list the contents of directories and identify available files and folders.

2. **Changing directories using `cd`:** I used this command to move between folders. This helped me understand how to navigate the Linux file system.

3. **Reading files using `cat`:** I used this command to display the contents of a text file, including `passwords.txt`.

4. **Searching files using `grep`:** I used this command to search through a larger log file called `access.log` and locate specific information.

During the exercise, I successfully located the text `THM{ACCESS}` within the log file.

**Phase 3: Testing and Analysis**

I tested the commands by entering them into the terminal and observing their output.

I also encountered errors when commands contained incorrect spelling, spacing or filenames.

For example:
- `cdfolder1` instead of `cd folder1`.
- `password.txt` instead of `passwords.txt`.

These mistakes helped me understand how Linux interprets commands and why accuracy is important.

## 6. Challenges and Problem-Solving

One challenge I encountered was receiving errors when entering commands into the terminal.

Some of the errors included:

- `command not found`
- `No such file or directory`

Initially, these messages made it difficult to understand why certain commands were not working.

I learned to investigate the errors by checking command spelling, spacing and filenames. I also used `ls` to inspect the contents of directories and verify the exact names of files before attempting to access them again.

This taught me the importance of reading error messages carefully rather than repeatedly guessing commands.

## 7. Results and Findings

I successfully completed the Linux Fundamentals laboratory and gained practical experience using basic command-line utilities.

The main results included:

- Successfully listing files and directories using `ls`.
- Navigating between folders using `cd`.
- Displaying file contents using `cat`.
- Searching through `access.log` using `grep`.
- Locating the text `THM{ACCESS}`.
- Identifying and correcting command-line errors.

The exercise demonstrated how Linux commands can make navigating and searching through files more efficient.

## 8. Security Considerations

Linux is commonly used in servers and cloud environments, making command-line knowledge important for cybersecurity.

Some relevant security considerations include:

- Protecting sensitive files from unauthorised access.
- Applying appropriate file and directory permissions.
- Monitoring system and application log files.
- Investigating unusual activity recorded in logs.
- Avoiding unnecessary exposure of sensitive information.

The use of `grep` to search log files also introduced me to a basic technique that can support security monitoring and investigation.

## 9. What I Learned

This laboratory helped me understand how to interact with a Linux operating system using commands instead of relying entirely on a graphical interface.

**New concepts learned:**
- Linux directory structures.
- Command-line navigation.
- Reading text files through the terminal.
- Searching log files.
- Understanding Linux command syntax.

**Skills strengthened:**
- Using terminal commands.
- Identifying and correcting errors.
- Reading command output.
- Troubleshooting technical problems.
- Working with files and directories.

**Something that surprised me:**

I was surprised by how strict and precise the Linux terminal is. Even a missing space, incorrect spelling or an extra letter in a filename can prevent a command from working. I also found it interesting that `grep` could quickly locate specific information within a large log file without requiring me to read through everything manually.

## 10. Limitations and Future Improvements

This project focused on introductory Linux commands and did not cover more advanced system administration or security operations.

If I continued developing this project, I would like to:

- Learn additional Linux commands.
- Study file permissions using `chmod` and `chown`.
- Learn how to manage users and groups.
- Understand Linux processes and services.
- Explore networking commands.
- Practise analysing system logs in more detail.
- Learn basic Bash scripting to automate repetitive tasks.

## 11. Conclusion

This project provided practical experience using the Linux command line and introduced me to essential commands for navigating directories, reading files and searching through information.

Although I initially encountered difficulties with command syntax and filenames, I learned how to interpret errors and correct mistakes.

These foundational skills are important for further studies in networking, system administration, cybersecurity and cloud security engineering.

## 12. Project Resources

**Platform:** TryHackMe

**Learning Room:** Linux Fundamentals

**Source Code:** Not applicable; no source code was developed.

**Documentation:** Personal notes and project report.

**Screenshots:** Terminal commands, command outputs and relevant laboratory screenshots, where available.

**References:** TryHackMe Linux Fundamentals learning materials and Linux command documentation.

**Disclaimer:** This exercise was completed in an authorised educational environment provided by TryHackMe.
