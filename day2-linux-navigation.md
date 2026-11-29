# Day 2: Linux navigation

## Commands learned
- pwd: shows the folder I'm currently in
- ls and ls -la: lists files, and -la also shows hidden files that start with a dot
- cd, cd .., cd ~: moves into a folder, up one folder, and back to home
- cat: prints the contents of a file to the screen
- mkdir: creates a new folder
- find: searches for files by type, size and permissions
- file: reports what kind of content a file holds

## Bandit progress
- Levels completed: 0 to 5
- Techniques learned:
  - Reading a file named "-" by using ./- instead of -
  - Opening a file with spaces in its name by putting quotes around it
  - Finding hidden files with ls -la
  - Using file ./* to find which file contains readable text
  - Searching nested folders with find or ls -R
  - Filtering with find by type (-type f), size (-size 1033c) and non-executable (! -executable)
