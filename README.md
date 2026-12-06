# OnlyDive

A map of dive spots in Poland: lakes, quarries, reservoirs, rivers and the Baltic.
Click a place on the map and the form fills itself in (name, type, water, depth) from open data.

This repository only links the two projects together as git submodules:

| Folder | Project | Stack |
|---|---|---|
| [`frontend/`](https://github.com/OnlyDive/Angular-OnlyDive-Frontend) | web app | Angular 18, Leaflet + MapLibre |
| [`backend/`](https://github.com/OnlyDive/OnlyDive-backend-spring) | REST API | Spring Boot 3, Java 22, MySQL |

All the code, issues and pull requests live in the two projects above.

## Clone

```bash
git clone --recurse-submodules https://github.com/OnlyDive/onlydive.git
```

Already cloned without `--recurse-submodules`:

```bash
git submodule update --init
```

Pull the newest `master` of both projects:

```bash
git submodule update --remote
```

## Run locally

Backend (needs the MySQL container from `backend/docker-compose.yml`):

```bash
cd backend
docker compose up -d mysql
./mvnw spring-boot:run
```

Photos are saved in `backend/uploads` by default. To use Cloudflare R2 instead, copy
`backend/r2.properties.example` to `backend/r2.properties` and fill in the keys.

Frontend:

```bash
cd frontend
npm install
npx ng serve
```

The app is then at <http://localhost:4200>, the API at <http://localhost:8080/api/v1>.
