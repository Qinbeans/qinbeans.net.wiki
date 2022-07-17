# Installation

## Frontend

All you really need to do is install the bun runtime, but NodeJS also works, albeit I can't guarantee any useful help on my end if you choose NodeJS.

[bun](https://bun.sh)

After installing bun, just run ```bun install``` then ```bun run dev```.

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