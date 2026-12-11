# 02 - "Cape Town": Borked Nginx

- Scenario: https://sadservers.com/scenario/cape-town
- Level / Type: Medium / Fix

## Problem

`curl -I 127.0.0.1:80` returns `Connection refused`. Fix: `curl -Is 127.0.0.1:80|head -1` returns `HTTP/1.1 200 OK`.

## Investigation

Service first. `ExecStartPre` is a pre-start command systemd runs first, here the `nginx -t` config test:

```bash
sudo systemctl status nginx --no-pager -l
```

```text
Active: failed (Result: exit-code)
ExecStartPre=/usr/sbin/nginx -t (code=exited, status=1/FAILURE)
nginx: [emerg] unexpected ";" in /etc/nginx/sites-enabled/default:1
```

Nothing listened yet. Line 1 of the site file:

```bash
sudo cat -n /etc/nginx/sites-enabled/default | head -n 80
```

```text
     1  ;
    22  server {
    23          listen 80 default_server;
```

One stray semicolon, rest normal. `sites-enabled` files are symlinks (shortcuts to `sites-available`), so resolve the link before editing:

```bash
sudo sed -i '1d' "$(readlink -f /etc/nginx/sites-enabled/default)"
sudo nginx -t
```

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

Restart and test. Config is fixed, serving is not:

```bash
sudo systemctl restart nginx
curl -Is 127.0.0.1:80 | head -n 1
```

```text
HTTP/1.1 500 Internal Server Error
```

The error log has the reason. EMFILE means out of file descriptors, the handles a process holds for files and sockets:

```bash
sudo tail -n 30 /var/log/nginx/error.log
```

```text
socketpair() failed while spawning "worker process" (24: Too many open files)
open() "/var/www/html/index.nginx-debian.html" failed (24: Too many open files)
```

The cap is in the unit. `LimitNOFILE` limits descriptors per service:

```bash
systemctl cat nginx
```

```text
ExecStartPre=/usr/sbin/nginx -t
...
LimitNOFILE=10
```

Raise it and restart:

```bash
sudo sed -i 's/^LimitNOFILE=.*/LimitNOFILE=4096/' /etc/systemd/system/nginx.service
sudo systemctl restart nginx
```

```text
Warning: The unit file ... changed on disk. Run 'systemctl daemon-reload' to reload units.
```

Systemd caches units in memory, so reload it from disk first (`daemon-reload`), then restart:

```bash
sudo systemctl daemon-reload
sudo systemctl restart nginx
curl -Is 127.0.0.1:80 | head -n 1
```

```text
HTTP/1.1 200 OK
```

## Fix

```bash
sudo sed -i '1d' "$(readlink -f /etc/nginx/sites-enabled/default)"
sudo sed -i 's/^LimitNOFILE=.*/LimitNOFILE=4096/' /etc/systemd/system/nginx.service
sudo systemctl daemon-reload
sudo systemctl restart nginx
```

## Why it works

The stray `;` broke the pre-start config test, so nginx never listened. `LimitNOFILE=10` then broke it at runtime with EMFILE errors. Remove the semicolon, raise the limit, reload the unit.

## Verify

```bash
curl -Is 127.0.0.1:80 | head -n 1
```

```text
HTTP/1.1 200 OK
```

## Lesson

Status named the config failure, the log named the runtime one. After editing a unit file on disk, run `daemon-reload` before restart.
