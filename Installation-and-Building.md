# Installation

## Frontend

All you really need to do is install the bun and Node.JS runtime.

- [bun](https://bun.sh)
- [Node.JS](https://nodejs.org/en/)
- [Deno](https://deno.land/)

Package managers use pretty much the same commands for installing and running.  So after installing these tools and copying the repo, just install and follow the instructions from these links:
- [Astro](https://docs.astro.build/en/getting-started/)
- [Astro + Deno](https://docs.astro.build/en/guides/integrations-guide/deno/)

### TLDR

#### Dev

`npm install` -> `npm run dev` or `npm run build` or `npm run check`

#### Deploy

`deno run --allow-net --allow-read --allow-env ./dist/server/entry.mjs`

## Backend

I'd suggest installing [MariaDB](https://mariadb.org) for the database, but honestly any MySQL variant should work.

[Go](https://go.dev) is a must and I'll list the required dependencies as well.

- [GORM](https://github.com/go-gorm/gorm)
- [Gorilla](github.com/gorilla/websocket)
- [Gin](github.com/gin-gonic/gin)
- [CORS](github.com/gin-contrib/cors)
- [UUID](github.com/google/uuid)
- [Dotenv](github.com/joho/godotenv)

There's also [air](https://github.com/cosmtrek/air) to startup the live reloading.

## Docker

I always encourage the use of containerizing projects and it definitely simplifies anyone trying to duplicate or modify my work.