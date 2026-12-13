# Lab 09 - Your Service in a Container
Reg# 23-NTU-CS-FL-1158

Team repository: https://github.com/GhulamMohyuddin28/27-FY-230

Note: The team Dockerfile and .dockerignore were already merged into main before I started, through Khizar's PR #30. Esha's PR #31 added her own report. I did not copy anything without testing. I built the images myself, ran every command on my own laptop, measured the sizes, and pushed my own image to my own ghcr.io account. My branch containerise-1158 had no Dockerfile changes, so my pull request adds my own Lab 09 report.

Docker note: my Docker version does not accept container names with one letter. The manual uses a and b, so I used copy-a and copy-b.

I did not use the fallback/ folder. I used my own Lab 08 service from main.

---

## 1. Evidence

### 1.1 Both image sizes
```
IMAGE               DISK USAGE   CONTENT SIZE
devops-site:first   1.67GB       419MB
devops-site:1.2.0   253MB        64.9MB
```
The final image is about 6.6 times smaller than the first one. The first image was built from node:24. I kept that Dockerfile outside the repository, in /tmp, so it was never committed. The repository history also has the commit "First Dockerfile" (da9fa17).

### 1.2 First image runs with -e, and the logs (Task 3.1 and 3.2)
```
docker run -d --name site -p 8080:3000 -e APP_ENV=docker devops-site:first
curl -s localhost:8080/health
{"status":"ok","version":"1.2.0","env":"docker"}

curl -s localhost:8080/nope.html
not found
docker logs site
{"time":"2026-12-13T08:01:44.120Z","msg":"listening","port":3000,"env":"docker","startup_ms":85}
{"time":"2026-12-13T08:01:50.166Z","method":"GET","path":"/health","status":200,"ms":18}
{"time":"2026-12-13T08:02:02.092Z","method":"GET","path":"/nope.html","status":404,"ms":5}
```
-e sets an environment variable, so the same image runs with another config (factor III). I never told Docker where my logs are. Docker collected them because the service writes to standard output (factor XI).

### 1.3 Clean stop, exit code 0 (Task 3.3)
```
docker stop site
site
docker inspect -f '{{.State.ExitCode}}' site
0
docker logs site | tail -2
{"time":"2026-12-13T07:59:34.947Z","msg":"shutting down","signal":"SIGTERM"}
{"time":"2026-12-13T07:59:34.947Z","msg":"stopped"}
```
docker stop sends SIGTERM. My handler from Lab 08 stopped the service at once, with exit code 0 (factor IX).

### 1.4 Two containers, one container port (Task 3.4)
```
curl -s localhost:8081/health
{"status":"ok","version":"1.2.0","env":"copy-a"}
curl -s localhost:8082/health
{"status":"ok","version":"1.2.0","env":"copy-b"}
docker ps
NAMES    PORTS
copy-b   0.0.0.0:8082->3000/tcp
copy-a   0.0.0.0:8081->3000/tcp
```
Both containers listen on port 3000 inside. They do not clash, because each container has its own network. Only the host ports (8081 and 8082) must be different.

### 1.5 Fail fast, exit code 1 (Task 3.5)
```
docker run --name bad -e PORT=eighty devops-site:first
PORT must be a whole number from 0 to 65535, got "eighty"
docker inspect -f '{{.State.ExitCode}}' bad
1
```
The bad value stopped the container at start-up, and the error is visible.

### 1.6 Final Dockerfile
```
# Dockerfile — Lab 09 model answer: small, cache-friendly, non-root.
FROM node:24-alpine
WORKDIR /app

# Dependencies first: this layer is rebuilt only when the lock file changes.
COPY package.json package-lock.json ./
RUN npm ci --omit=dev

# Then the code, and build the pages inside the image.
COPY tools ./tools
COPY src ./src
RUN mkdir out && for f in src/*.md; do \
    node tools/build.js "$f" "out/$(basename "$f" .md).html"; \
  done

ENV PORT=3000
EXPOSE 3000
USER node
CMD ["node", "tools/server.js"]
```

### 1.7 Final .dockerignore
```
node_modules
out
coverage
*.tgz
.git
.github
```

### 1.8 docker history devops-site:1.2.0
```
IMAGE          CREATED          CREATED BY                                      SIZE
325bf66c2677   39 seconds ago   CMD ["node" "tools/server.js"]                  0B
<missing>      39 seconds ago   USER node                                       0B
<missing>      39 seconds ago   EXPOSE [3000/tcp]                               0B
<missing>      39 seconds ago   ENV PORT=3000                                   0B
<missing>      39 seconds ago   RUN /bin/sh -c mkdir out && for f in src/*.m…   24.6kB
<missing>      40 seconds ago   COPY src ./src # buildkit                       24.6kB
<missing>      40 seconds ago   COPY tools ./tools # buildkit                   32.8kB
<missing>      40 seconds ago   RUN /bin/sh -c npm ci --omit=dev # buildkit     6.87MB
<missing>      41 seconds ago   COPY package.json package-lock.json ./ # bui…   53.2kB
<missing>      41 seconds ago   WORKDIR /app                                    8.19kB
<missing>      3 days ago       CMD ["node"]                                    0B
<missing>      3 days ago       ENTRYPOINT ["docker-entrypoint.sh"]             0B
<missing>      3 days ago       COPY docker-entrypoint.sh /usr/local/bin/ # …   20.5kB
<missing>      3 days ago       RUN /bin/sh -c apk add --no-cache --virtual …   5.48MB
<missing>      3 days ago       ENV YARN_VERSION=1.22.22                        0B
<missing>      3 days ago       RUN /bin/sh -c addgroup -g 1000 node     && …   167MB
<missing>      3 days ago       ENV NODE_VERSION=24.24.0                        0B
<missing>      9 days ago       CMD ["/bin/sh"]                                 0B
<missing>      9 days ago       ADD alpine-minirootfs-3.25.0-x86_64.tar.gz /…   9.12MB
```
For comparison, the first image had big layers from the full Debian base (620MB, 218MB and 194MB), the npm ci layer of 28.6MB (with ESLint) and a COPY . . layer of 815kB.

### 1.9 Rebuild after a Markdown edit: npm ci is CACHED
I changed one word in src/notes.md and ran docker build again:
```
 => [1/7] FROM docker.io/library/node:24-alpine@sha256:0b0195...                   0.0s
 => CACHED [2/7] WORKDIR /app                                                      0.0s
 => CACHED [3/7] COPY package.json package-lock.json ./                            0.0s
 => CACHED [4/7] RUN npm ci --omit=dev                                             0.0s
 => CACHED [5/7] COPY tools ./tools                                                0.0s
 => [6/7] COPY src ./src                                                           0.0s
 => [7/7] RUN mkdir out && for f in src/*.md; do ... done                          0.8s
```
The whole rebuild took 1.8 seconds. I undid the edit with git restore, and git status was clean. If COPY src came before npm ci, every Markdown edit would run the install again. That costs seconds on this small project, and much more on a big one.

### 1.10 Not root (Task 4.4)
```
docker run -d --name site -p 8080:3000 devops-site:1.2.0
curl -s localhost:8080/health
{"status":"ok","version":"1.2.0","env":"development"}
docker exec site whoami
node
```

### 1.11 Image on ghcr.io, pulled by digest
```
Image address: ghcr.io/ghulammohyuddin28/devops-site:1.2.0
1.2.0: digest: sha256:5858d52a79a998755852b40d594a48df9775c8bc98fddcc00bce848979d2d12b

docker rmi ghcr.io/ghulammohyuddin28/devops-site:1.2.0 devops-site:1.2.0
docker pull ghcr.io/ghulammohyuddin28/devops-site@sha256:5858d52a79a998755852b40d594a48df9775c8bc98fddcc00bce848979d2d12b
Status: Downloaded newer image for ghcr.io/ghulammohyuddin28/devops-site@sha256:5858d52a...
docker run --rm -d --name site -p 8080:3000 ghcr.io/ghulammohyuddin28/devops-site@sha256:5858d52a...
curl -s localhost:8080/health
{"status":"ok","version":"1.2.0","env":"development"}
```
The package is private, as the manual says. I used a token with only write:packages. I typed it only at the Password prompt. It is not in any file, commit or screenshot, and I deleted it on GitHub after the push.

### 1.12 Pull request
My pull request: https://github.com/GhulamMohyuddin28/27-FY-230/pull/32
It adds my Lab 09 report. The Dockerfile and .dockerignore were merged earlier through Khizar's PR #30 (https://github.com/GhulamMohyuddin28/27-FY-230/pull/30), and I built, tested and measured them myself.

---

## 2. Short answers

**Name the four problems with the first Dockerfile, and the line that fixes each.**
1. Big base image. node:24 is the full Debian image with tools the service never uses. Fix: `FROM node:24-alpine`.
2. Copying everything. `COPY . .` copies node_modules, .git, out/ and more. Fix: the .dockerignore file, and `COPY tools ./tools` and `COPY src ./src`.
3. Wrong layer order. The code was copied before npm ci, so any change ran the install again. Fix: `COPY package.json package-lock.json ./` and then `RUN npm ci --omit=dev`, before the code.
4. Dev tools and root. npm ci installed ESLint, and the app ran as root. Fix: `--omit=dev` and `USER node`.

**Why does COPY package.json package-lock.json ./ come before COPY tools?**
Docker reuses a layer until something above it changes. The npm ci layer depends only on package.json and the lock file. When the package files come first, editing code or Markdown does not change them. So npm ci stays CACHED, and only the later steps run again. My rebuild showed this.

**Your service runs on Alpine. Under what circumstance would that be the wrong choice?**
Alpine uses a different C library (musl). My service is plain JavaScript, so this does not matter. It would be the wrong choice if a dependency has native code, or a download made only for Debian (glibc). Then the install can fail or behave differently. In that case a Debian-based slim image is safer.

**docker stop returned in well under 10 seconds with exit code 0. What made that happen, and what would happen without it?**
The SIGTERM handler from Lab 08 made it happen. It stops taking new requests, writes "shutting down" and "stopped", and exits with code 0. Without it, Docker would wait 10 seconds and then send SIGKILL. The exit code would be 137, and the requests in progress would be cut off.

**Why pull by digest rather than by tag for a deployment?**
A tag like 1.2.0 is only a name. Someone can move it to another image tomorrow. A digest is the fingerprint of one exact image. So a deployment that names the digest always runs the image I tested today.

**Did I use the fallback/ folder?**
No. I used my own Lab 08 service from main.
