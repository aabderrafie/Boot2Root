# F12, UDP whisper channel

Flag: `FLAG{udp_1s_4_wh1sp3r}`

**Step 1.** List services:

```bash
systemctl list-units --type=service --all | grep hal9042
systemctl cat hal9042-whisper.service
```

**What we find.** A UDP listener on port 1337 run as `nobody`:

```
Environment=UDP_PORT=1337
Environment=MAGIC=KNOCK
EnvironmentFile=/etc/hal9042/whisper.env
ExecStart=/usr/bin/python3 /opt/hal9042/services/whisper.py
```

**Step 2.** The Python source is world readable, and the handshake logic
is right there:

```bash
cat /opt/hal9042/services/whisper.py
```

```python
MAGIC = os.environ.get("MAGIC", "KNOCK")
HOST  = socket.gethostname()
HANDSHAKE = f"{MAGIC} {HOST}"
...
if msg == HANDSHAKE:
    s.sendto((FLAG + "\n").encode(), addr)
else:
    s.sendto(HINT.encode(), addr)
```

Any wrong payload gets back the hint that spells the shape:

```bash
printf 'x' | nc -u -w1 127.0.0.1 1337
# expected handshake: KNOCK <hostname>
```

**Step 3.** Send the exact handshake. Hostname is `hal9042`:

```bash
printf 'KNOCK hal9042' | nc -u -w2 127.0.0.1 1337
# FLAG{udp_1s_4_wh1sp3r}
```
