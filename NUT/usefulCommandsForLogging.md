# _ping_ logs

```bash
ping -i 2 -O 192.168.100.2 | \
while IFS= read -r line; do \
echo "$(date '+%Y-%m-%d %H:%M:%S') $line"; \
done | \
tee -a pingPavia_every2sec.log
```
**Note:** `-O` reports also non-responding ping attempts ("no answer").

# _ups status_ logs

```bash
while true; do \
echo "$(date '+%Y-%m-%d %H:%M:%S') $(upsc riellosentineldual@localhost ups.status 2>/dev/null)"; \
sleep 5; \
done | \
tee -a ups_status.log
```

**Note:** `2>/dev/null` redirects standard error to null so that the warning _Init SSL without certificate database_ is neither printed nor logged.