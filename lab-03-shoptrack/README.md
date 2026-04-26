# Lab 03 — Docker Compose: ShopTrack Multi-Service Stack

**TechWorld with Nana DevOps Bootcamp — Module 7**

Two services: MongoDB (database) + Mongo Express (browser UI for the database).
The scenario: replace a painful 3-command manual setup with a single `docker-compose up -d`.

---

## Setup

Copy `.env.example` to `.env` and fill in your values:

```powershell
Copy-Item .env.example .env
code .env
```

Then start the stack:

```powershell
docker-compose up -d
```

Open `http://localhost:8081` — wait 10-15 seconds after startup for Mongo Express 
to initialise before hitting the browser.

---

## What's in this folder

- `docker-compose.yaml` — defines both services
- `.env.example` — template showing required variables (no real values)
- `.env` — your actual values (gitignored, never committed)

---

## What I learned

### Service names are hostnames

The most important concept in multi-container networking. When you write:

```yaml
services:
  mongodb:
```

The word `mongodb` becomes a DNS hostname that every other container in the 
same Compose file can use. Compose auto-creates a shared network and registers 
each service name on it.

This is why `ME_CONFIG_MONGODB_SERVER=mongodb` and NOT `localhost`.

`localhost` inside a container means "this container talking to itself" — 
MongoDB is in a separate container. You'd be calling yourself.

---

### Why the volume mount path is /data/db

The right side of a volume mount (`db-data:/data/db`) is NOT your choice. 
It's defined by the image author. MongoDB stores its data at `/data/db` by default.
Always check Docker Hub for the "Where to store data" section before writing this.

Common paths:
| Image | Path |
|---|---|
| mongo | /data/db |
| postgres | /var/lib/postgresql/data |
| mysql | /var/lib/mysql |
| redis | /data |

---

### Named volumes survive docker-compose down

```powershell
docker-compose down      # removes containers and network — volume stays
docker-compose down -v   # removes EVERYTHING including volume data
```

Practical proof from this lab: created a database in Mongo Express UI, 
ran `docker-compose down`, ran `docker-compose up -d` again, 
opened localhost:8081 — database was still there.

---

### restart: always solves the race condition

Mongo Express starts and immediately tries to connect to MongoDB. But MongoDB 
takes a few seconds to initialise. Without `restart: always`, mongo-express 
would crash and stay dead.

With `restart: always` Docker automatically restarts it until MongoDB is ready.
This is Compose's practical solution to the startup race condition.

---

## Errors I hit

### Authentication failed / storedKey mismatch (repeating forever)

After fixing a wrong password in the yaml, the error kept repeating.

**Why:** The volume from the first (broken) run had saved the wrong password 
hash into MongoDB's user table. Fixing the yaml doesn't change what's already 
stored in the database.

**Fix:**
```powershell
docker-compose down -v   # wipe the volume
docker-compose up -d     # MongoDB reinitialises with correct credentials
```

**Lesson:** Volumes remember everything. A credential change only takes effect 
on a fresh database.

### "mongo: Name does not resolve" appearing every startup

Looks alarming, is harmless. Mongo Express's startup script does a DNS ping 
for the hostname "mongo" but the service is named "mongodb". The ping always 
fails but the actual connection (which uses the correct service name) works fine.

Confirm success by looking for:
```
Successfully authenticated  user: admin  result: 0
Mongo Express server listening at http://0.0.0.0:8081
```

`result: 0` = success. `result: 18` = AuthenticationFailed.

### Browser shows "This page isn't working" immediately after up

Not an error — just opened the browser too fast. Mongo Express needs 10-15 
seconds to start its web server. Refresh and it works.

---

## Reading the MongoDB startup logs

On a fresh volume MongoDB runs a three-phase startup:

1. Starts in temporary mode (localhost only, no auth) → creates admin user → shuts down
2. Prints: `MongoDB init process complete; ready for start up`
3. Starts the real instance with `authorization: enabled` and `bindIp: *`

The user creation is visible in the logs:
```
createUser: admin ... roles: root
{ ok: 1 }                          <- user created successfully
```

---

## Useful commands

```powershell
docker-compose up -d         # start all services
docker-compose down          # stop (keeps volume)
docker-compose down -v       # stop + wipe volume
docker-compose logs -f       # stream all logs
docker-compose ps            # status of all services
docker volume ls             # confirm volume exists
docker volume inspect shoptrack_db-data  # find physical path on disk
```
