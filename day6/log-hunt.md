# Day 6: Log hunt

## Question
Was there a brute-force attempt, and did any attacker succeed?

## Method
- Commands used: grep, awk, sort, uniq, cut
- Log file: sample-auth.log (from day 4)

## Findings
- Total failed logins: 5
- Top source IP and count: 203.0.113.5 (3 failures)
- Usernames tried: root, admin, test
- Successful logins from a failing IP: no

## Verdict
Likely a brute-force attempt. Five failures from two IPs in about six minutes, targeting root, admin and a non-existent user. No successful login came from either failing IP, so there's no sign of compromise in this log.

## Recommended next steps
- Block 203.0.113.5 and 203.0.113.9 at the firewall
- Confirm root SSH login is disabled
- Verify the alice and bob logins with those users
- Keep watching for new failures from other addresses
