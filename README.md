# Boot2Root

Compromise of a purpose built vulnerable server (HAL9042) from an
unauthenticated network position all the way to a root shell. The subject
asks for two genuinely different web entry techniques that both lead to a
foothold, followed by a chain of privilege escalations to `uid=0`.

Target: nginx front end on port 5042, OpenSSH on port 6060, Flask backend
on loopback, one Ubuntu VM.

## Layout

```
writeup1/         First web entry technique and the attack chain to root
writeup2/         Second web entry technique, sharing the same chain
WALKTHROUGH.md    Per flag walkthrough for the ten mandatory flags
bonus/            Five independent findings, one file per flag
```

The two writeups describe the compromise from the attacker point of view:
recon, vulnerability, exploit, chain to root, prevention. The walkthrough
document is flag focused and shows the exact commands used to obtain each
mandatory flag starting from a `www-data` shell.

## Notes

No server binaries, no ISO or OVA files, and no brute force against live
services. Any file downloaded from the target during evaluation is kept
out of this repository. Offline cracking of captured material is used
only where the subject allows it.
