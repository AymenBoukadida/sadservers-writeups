# 01 - "Tokyo": can't serve web file

- Scenario: https://sadservers.com/scenario/tokyo
- Level / Type: Medium / Fix

## Problem

`curl 127.0.0.1:80` should return `hello sadserver` from `/var/www/html/index.html`. It returns nothing.

## Investigation

First check: is anything listening on port 80?

```bash
sudo ss -tlnp
```

```text
LISTEN 0 511 *:80 *:* users:(("apache2",pid=865,fd=4),("apache2",pid=864,fd=4),("apache2",pid=859,fd=4))
```

Apache listens on all interfaces. Next, does curl complete the TCP handshake? A timeout here means packets are dropped, unlike an instant refusal:

```bash
curl -v http://127.0.0.1:80
```

```text
*   Trying 127.0.0.1:80...
curl: (28) Failed to connect to 127.0.0.1 port 80 after 134031 ms: Connection timed out
```

Packets vanish before Apache. Check the firewall (`nftables` rules; INPUT also covers loopback traffic to local services):

```bash
sudo nft list ruleset
```

```text
chain INPUT {
        type filter hook input priority filter; policy accept;
        tcp dport 80 counter packets 11 bytes 660 drop
}
```

INPUT drops port 80, and the counter (11 packets) matches the curl tries. The same rule is in the ip6 table. Flush both chains and retest:

```bash
sudo nft flush chain ip filter INPUT
sudo nft flush chain ip6 filter INPUT
curl --max-time 5 -v http://127.0.0.1:80
```

```text
* Connected to 127.0.0.1 (127.0.0.1) port 80
< HTTP/1.1 403 Forbidden
```

Connected now, but Apache returns 403, a permission refusal. Every directory allows others to traverse (`x`), so check the file itself:

```bash
namei -l /var/www/html/index.html
```

```text
drwxr-xr-x root root html
-rw------- root root index.html
```

The file is mode `600`, owner read/write only. Apache workers run as `www-data`, so they cannot read it. Open it to `644` (others get read) and retest:

```bash
sudo chmod 644 /var/www/html/index.html
curl --max-time 5 http://127.0.0.1:80
```

```text
hello sadserver
```

## Fix

```bash
sudo nft flush chain ip filter INPUT
sudo nft flush chain ip6 filter INPUT
sudo chmod 644 /var/www/html/index.html
```

## Why it works

Two blockers were stacked. The nftables rule dropped port 80 packets, causing the timeout. The file mode `600` then caused 403 once packets got through. `644` lets the `www-data` worker read the page.

## Verify

```bash
curl --max-time 5 -v http://127.0.0.1:80
```

```text
* Connected to 127.0.0.1 (127.0.0.1) port 80
< HTTP/1.1 200 OK
< Content-Length: 15
hello sadserver
```

## Lesson

Check layers in order: listener, firewall, HTTP status, file permissions. Timeout, refused, and HTTP errors each name a different layer.
