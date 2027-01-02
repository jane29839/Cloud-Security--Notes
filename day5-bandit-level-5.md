Linux File Search: OverTheWire Bandit Level 5

Project Category: Cybersecurity / Linux
Difficulty: Beginner
Tools & Technologies: Linux, SSH, Windows PowerShell
Project Status: Completed

1. Project Overview

I located one file among many folders using its properties.

2. Problem Statement

Opening files one by one is slow. Security work often means searching large systems quickly.

3. Project Objectives
Search inside a folder tree
Filter by type, size and permissions
Read the matching file
4. Tools and Technologies Used
Tool	Purpose
PowerShell	Running SSH from my laptop
SSH	Connecting to the Bandit server
find	Locating the file
cat	Reading the file
5. Technical Implementation
Phase 1: Planning and Preparation

I connected with ssh bandit5@bandit.labs.overthewire.org -p 2220 and used the level's clues to build a search. I had guidance from an AI assistant.

Phase 2: Implementation
find inhere -type f -size 1033c ! -executable
cat inhere/maybehere07/.file2

-type f means files, -size 1033c means 1033 bytes and ! -executable excludes programs.

Phase 3: Testing and Analysis

The search returned one file, and its contents let me log in to level 6.

6. Challenges and Problem-Solving

I mistyped the folder name twice. I compared it with the find output and corrected it. I also tried the new password on level 5, then used it on level 6.

7. Results and Findings

I found the target, a hidden file, and completed the level.

8. Security Considerations

Hiding a file does not protect it. Passwords should not sit in readable files.

9. What I Learned

New concepts: searching with find.
Skills strengthened: using SSH and reading command output.

10. Limitations and Future Improvements

This was a guided training exercise. Next I want to practise building searches on my own.

11. Conclusion

This shows I can search a Linux system using file properties and fix my own typing errors.

12. Project Resources
Reference: https://overthewire.org/wargames/bandit/

Disclaimer: Done on OverTheWire's training server. Passwords are deliberately left out.
