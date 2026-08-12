# Deleted user leaves traces

Flag: `FLAG{d3l3t3d_us3rs_l34v3_tr4c3s}`
(and, via the decrypted report in `WALKTHROUGH.md` flag 9,
`FLAG{x4v13r_w4s_3r4s3d_but_n0t_g0n3}`)

**Step 1.** Look for stray files in the usual system directories:

```bash
ls -la /var/backups
```

**What we find.** A `.bak` file whose owner is a raw uid rather than a
name:

```
-rw-r--r-- 1 1337 1337  196 Jun  6 12:29 .xavier_uid1337.bak
```

The user `xavier` was removed from `/etc/passwd`, but files still on disk
keep their inode owner as the numeric uid.

**Step 2.** Read the note:

```bash
cat /var/backups/.xavier_uid1337.bak
```

```
xavier -- founder -- uid 1337 -- account deleted 48h after asking about FORK.
deleted users leave traces. find / -uid 1337 2>/dev/null
(his little backup tool is still here too -- strings it)
```

**Step 3.** Search by uid, not by name:

```bash
find / -uid 1337 2>/dev/null
```

**What we find.**

```
/home/xavier
/var/backups/xbackup
/var/backups/.xavier_uid1337.bak
/tmp/.xn
/tmp/.xn/last_message.txt
/tmp/.xn/contact_ol_nov25.txt
/tmp/.xn/.key_part
```

**Step 4.** Pull the token out of the little backup binary:

```bash
strings /var/backups/xbackup | grep -oE 'FLAG\{[^}]+\}'
# FLAG{d3l3t3d_us3rs_l34v3_tr4c3s}
```

`/tmp/.xn/.key_part` (`uid1337`) is also the fourth of the four fragments
that unseal `rapport_final.enc` in `WALKTHROUGH.md`, which reveals the
second token.
