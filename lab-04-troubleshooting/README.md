# Lab 04 — Troubleshooting

**TechWorld with Nana DevOps Bootcamp — Module 7**

Deliberately breaking things and debugging them using Docker's debug commands.

---

## The debug sequence (use this every time)

```powershell
# Step 1: is it running? stopped? never started? what exit code?
docker ps -a

# Step 2: what did it print? (fixes 80% of issues)
docker logs <name>

# Step 3: get inside and look around
docker exec -it <name> /bin/sh
  env          # check env vars are what you expect
  ls /app      # check files are where the Dockerfile put them
  exit

# Step 4: inspect configuration
docker inspect <name> --format '{{.Config.Cmd}}'
docker inspect <name> --format '{{.NetworkSettings.Ports}}'
```

---

## Exit code cheat sheet

| Code | Means | First thing to check |
|---|---|---|
| 0 | Clean exit | Intentional stop |
| 1 | General error | Read logs |
| 127 | Command not found | Wrong path or missing dependency |
| 137 | Killed by OS (OOM) | Add `-m 512m` memory limit |
| 143 | Graceful SIGTERM | Normal `docker stop` |

---

## Errors I reproduced and fixed

### Port conflict — address already in use

```powershell
# Reproduce: try to start a second container on the same host port
docker run -d -p 80:80 --name webserver1 nginx:alpine
docker run -d -p 80:80 --name webserver2 nginx:alpine
# Error: driver failed... port is already allocated
```

**Why:** Only one process can occupy a host port at a time. Both containers 
want port 80 on your laptop — that's a conflict.

**Fix:** Use a different host port for the second container:
```powershell
docker rm webserver2
docker run -d -p 8080:80 --name webserver2 nginx:alpine
# Both now reachable: localhost (webserver1) and localhost:8080 (webserver2)
```

---

### Broken Dockerfile — wrong image tag

```powershell
# Reproduce
docker build -t my-broken-app:1.0 .
# ERROR: failed to resolve source metadata for node:WRONG-TAG: not found
```

Docker points at the exact line with `>>>`. Fix was a one-liner:
```powershell
(Get-Content Dockerfile) -replace 'node:WRONG-TAG','node:20-alpine' | Set-Content Dockerfile
docker build -t my-app:1.0 .
```

---

### Missing dot on docker build

```powershell
docker build -t my-app:1.0    # ERROR: requires exactly 1 argument
docker build -t my-app:1.0 .  # correct — dot = current directory as build context
```

The dot tells Docker where to find the Dockerfile and any files to COPY.
Without it, Docker has no path to work with.

---

### PowerShell quoting breaking docker --format

```powershell
# WRONG — double quotes: PowerShell expands {{ }} before Docker sees it
docker ps -a --format table "{{.Names}}\t{{.Status}}"
# Error: "docker ps" accepts no arguments

# WRONG — 'table' as separate argument
docker ps -a --format table '{{.Names}}\t{{.Status}}'
# Error: "docker ps" accepts no arguments

# CORRECT — 'table' inside the single-quoted string
docker ps -a --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
```

Rule: in PowerShell use single quotes around anything containing `{{ }}` 
meant for another program. Double quotes trigger PowerShell's own variable 
expansion first.

---

### Compose auth failure — storedKey mismatch

Documented in detail in lab-03. Short version: fixing a wrong password in 
docker-compose.yaml is not enough if a volume already exists with the old 
credentials baked in. Must run `docker-compose down -v` to wipe the volume 
and force MongoDB to reinitialise with the new credentials.

---

### Accidentally running docker commands from inside a container

```
/data # docker exec -it pg15 psql -U postgres
/bin/sh: docker: not found
```

Docker doesn't exist inside containers — it's a host machine tool. 
Must `exit` the container shell first, then run Docker commands from PowerShell.

---

## Common error messages quick reference

| Error | Means |
|---|---|
| address already in use | Port conflict — change host port |
| ECONNREFUSED 127.0.0.1 | App using localhost instead of service name |
| Authentication failed / result: 18 | Wrong credentials in -e flag |
| manifest unknown / not found | Image tag doesn't exist on Docker Hub |
| pull access denied | Image name wrong or --name flag missing |
| exec format error | Wrong CPU architecture — add --platform linux/amd64 |
| Cannot find module | WORKDIR and COPY paths don't match in Dockerfile |
