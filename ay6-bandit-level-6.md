Linux File Search: OverTheWire Bandit Level 6

Project Category: Cybersecurity / Linux
Difficulty: Beginner
Tools & Technologies: Linux, SSH, Windows PowerShell
Project Status: In Progress

1. Project Overview

I searched the whole server for a file using its owner, group and size.

2. Problem Statement

File ownership controls who can access data, so security teams need to search by it.

3. Project Objectives
Search the whole server
Filter by user, group and size
Hide error messages
4. Tools and Technologies Used
Tool	Purpose
PowerShell	Running SSH from my laptop
SSH	Connecting to the Bandit server
find	Locating the file
cat	Reading the file
5. Technical Implementation
Phase 1: Planning and Preparation

I connected with ssh bandit6@bandit.labs.overthewire.org -p 2220 and used the level's clues to build a search. I had guidance from an AI assistant.

Phase 2: Implementation
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
cat /var/lib/dpkg/info/bandit7.password

/ searches everywhere, -user and -group check ownership and 2>/dev/null hides errors.

Phase 3: Testing and Analysis

The search returned a single path, which matched the clues.

6. Challenges and Problem-Solving

The command was long, so I checked each part against the level's clues.

7. Results and Findings

I located the file at /var/lib/dpkg/info/bandit7.password.

8. Security Considerations

A password file in an unusual folder can still be found. Access should be tightly limited and secrets stored properly.

9. What I Learned

New concepts: file ownership, groups and redirecting errors.
Skills strengthened: using SSH and reading command output.

10. Limitations and Future Improvements

This was a guided training exercise. Next I want to study Linux permissions.

11. Conclusion

This shows I can run a server-wide search and narrow it to one result.

12. Project Resources
Reference: https://overthewire.org/wargames/bandit/

Disclaimer: Done on OverTheWire's training server. Passwords are deliberately left out.
