# Lab 02 — Writing a Dockerfile

**TechWorld with Nana DevOps Bootcamp — Module 7**

---

## What's in this folder

- `Dockerfile` — intentionally broken first, then fixed
- `package.json` — minimal file needed so npm doesn't crash during build

---

## What I practised

### Creating files in PowerShell

Learned that the here-string syntax `@'...'@` is fragile in terminals. 
The closing `'@` must be at the very start of a line with nothing before it.
For multi-line files, using `Add-Content` line by line is safer in the terminal,
or just use `notepad` or `code` for anything bigger.

```powershell
mkdir C:\docker-lab
cd C:\docker-lab
'{}' | Out-File package.json -Encoding utf8

# Build the broken version
docker build -t my-broken-app:1.0 .
```

---

### Building a broken Dockerfile and reading the error

The Dockerfile had `FROM node:WRONG-TAG` on line 1. Build output:

```
[internal] load build definition from Dockerfile
ERROR [internal] load metadata for docker.io/library/node:WRONG-TAG
Dockerfile:1
>>> FROM node:WRONG-TAG       <- Docker points at the exact failing line
failed to resolve source metadata: not found
```

Key learning: Docker points at the exact line that caused the failure with `>>>`. 
The error "not found" means that tag doesn't exist on Docker Hub. Always check 
hub.docker.com for valid tags before writing a FROM line.

---

### Fixing it with a one-liner in PowerShell

Instead of rewriting the whole file:

```powershell
(Get-Content Dockerfile) -replace 'node:WRONG-TAG', 'node:20-alpine' | Set-Content Dockerfile
cat Dockerfile  # verify the change
docker build -t my-app:1.0 .
```

`Get-Content` reads the file, `-replace` swaps the text, `Set-Content` writes it back.

---

### Understanding each Dockerfile instruction

```dockerfile
FROM node:20-alpine
# Always first. Picks the base image. alpine = minimal, ~40MB vs ~300MB full node image.
# Always pin to a specific version — never use node:latest in real work.

WORKDIR /app
# Sets the working directory for all subsequent commands.
# Creates the folder if it doesn't exist.
# CMD will look for files relative to this path.

COPY . .
# First dot = source (your build context, i.e. the folder you ran docker build from)
# Second dot = destination (the WORKDIR, which is /app)
# Files land in /app — the same place CMD will look.

RUN npm install
# Runs during BUILD time, not at container start.
# Creates node_modules inside the image.
# Layer caching: if package.json hasn't changed, Docker skips this on rebuild.

CMD ["node", "server.js"]
# Runs at container START time, not build time.
# Looks for server.js relative to WORKDIR (/app/server.js).
# Only one CMD per Dockerfile — last one wins.
```

---

## Common mistakes with Dockerfiles

**WORKDIR and COPY destination mismatch**

```dockerfile
WORKDIR /app
COPY . /home/app    # files land in /home/app
CMD ["node", "server.js"]  # looks in /app — finds nothing — crash
```

Fix: use `COPY . .` so destination matches WORKDIR.

**Wrong filename in CMD**

```dockerfile
CMD ["node", "app.js"]  # but file is actually server.js — exit code 1
```

**Layer cache tip**: put frequently changing instructions last.
`COPY package.json` then `RUN npm install` then `COPY . .` means npm only 
reruns when package.json changes, not on every code change.

---

## Build command

```powershell
# The dot at the end is required — it tells Docker where to find the Dockerfile
docker build -t my-app:1.0 .

# Forget the dot = "requires exactly 1 argument" error
```
