# Day 4: Text processing for logs

## Commands learned
- grep: prints lines matching a pattern (-c counts, -v inverts, -i ignores case)
- cut: keeps chosen fields from each line
- sort and uniq -c: groups and counts repeated lines
- awk: works on fields, such as $1 for the first word and $NF for the last
- sed: finds and replaces text, or prints matching lines with -n and p

## What I found in the sample log
- Most failed logins came from: (IP and count)
- Usernames tried: (list)

## Techniques
- Chaining commands with pipes (|)
- Counting with sort | uniq -c | sort -rn
