# Linux Command Line Practice: OverTheWire Bandit Levels 0–4

**Project Category:** Cybersecurity / Linux
**Difficulty:** Beginner
**Tools & Technologies:** Linux, SSH, Windows PowerShell, OverTheWire Bandit
**Project Status:** Completed (levels 0–4)

## 1. Project Overview
I used OverTheWire Bandit, a free training game, to connect to a remote Linux server and find the password for each next level. It shows basic command line navigation and file investigation.

## 2. Problem Statement
Many servers are managed through a command line. Security work requires finding and reading files there, including ones that are hidden or oddly named.

## 3. Project Objectives
- Connect to a remote server using SSH
- List and read files in Linux
- Handle unusual and hidden file names
- Identify file types

## 4. Tools and Technologies Used
| Tool | Purpose |
|---|---|
| Windows PowerShell | Running SSH from my laptop |
| SSH | Connecting to the Bandit server |
| `ls`, `ls -a` | Listing files, including hidden ones |
| `cat` | Reading files |
| `file` | Checking file types |

## 5. Technical Implementation
### Phase 1: Planning and Preparation
I opened PowerShell and connected on port 2220:
`ssh bandit0@bandit.labs.overthewire.org -p 2220`

### Phase 2: Implementation
- Level 0: read a file with `cat readme`
- Level 1: read a file named `-` with `cat ./-`
- Level 2: read a file name containing spaces by using quotes
- Level 3: found a hidden file with `ls -a`
- Level 4: used `file inhere/*` to find the only plain ASCII text file

### Phase 3: Testing and Analysis
Each level was confirmed by using the password I found to log in to the next one.

## 6. Challenges and Problem-Solving
- I typed several commands on one line, which caused errors. I learned to run one at a time.
- My password was rejected, so I reconnected and pasted it again.
- I ran a Linux file path in PowerShell on my own laptop. I learned to check the prompt to see which computer I am on.
- I misspelled a folder name (`inherer`), read the error and corrected it.

## 7. Results and Findings
I completed levels 0–4 and obtained access details for level 5. Passwords are left out on purpose.

## 8. Security Considerations
- Hiding a file does not protect it: `ls -a` reveals it.
- Passwords stored in readable files are a risk. Real systems should restrict access and use a secrets manager.
- Passwords should never be published in notes or screenshots.

## 9. What I Learned
**New concepts:** SSH, hidden files, file types.
**Skills practised:** reading error messages and troubleshooting.

## 10. Limitations and Future Improvements
This was a guided, beginner exercise. Next I will try level 5 and study permissions and processes.

## 11. Conclusion
This project shows that I can connect to a Linux server, investigate files and work through errors.

## 12. Project Resources
- Reference: https://overthewire.org/wargames/bandit/

**Disclaimer:** Completed on OverTheWire's training server, which is provided for this purpose.
