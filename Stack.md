# My Stack

## Frontend

### Bun/Node.JS/Deno

#### Depricated
- I chose [bun](https://bun.sh) as my runtime because it's fast and has some compatibility with NodeJS.  I was sold when I heard it had better speed and built-in testing similar to Jest.  Sadly, Vite which I am use to, doesn't support Bun, so there are Node.JS remnants.

Deno is the chosen runtime, but I opted to continue using Bun's testing suite.  At some point I'll migrate to Jest.

The package manager is PNPM but I'm pretty sure that doesn't matter all that much since it runs on top of Node. 

### Svelte + Astro

Astro has the ability to combine so many things into one stack, and it had almost everything I wanted: Svelte, Tailwind, and Deno.  I also loved the fact that it had markdown support.

As a side note, Astro utilizes Vite.

I've been reading quite a bit about Svelte being very developer friendly and being liked by many who have used it.  It's also pretty fast, which is always a plus.

As time had gone by, I learned it was much simpler to use than Vue in a couple of areas, which was initially a hurdle for me because I would over think my components.

### Tailwind

After some thinking, I realized I could get what Chakra UI provided from Tailwind, so I ended up dropping Chakra UI for Tailwind.  It took a day to migrate to Tailwind, which I think is reasonable.

## Backend

### Go

I chose Go for 2 reasons: fast and simple.  I've written many apps and projects in Go, some less successful than others.

### Air

I'm using [air](https://github.com/cosmtrek/air) to get live reload.  It's simple enough; just install and run.

### Gorilla

I wanted to use websockets to secure a connection for admin login.  I remember one of my previous peers using this for one of our projects.  There were a few articles I read while learning about it claiming it was my fastest option for Go.

### GORM

GORM is a must in my book when it comes to databases and Go.  I can't imagine a simpler way for accessing my database and at the same time manipulating it.

### MariaDB

I've used MariaDB for years now, and haven't really felt a need to change that.  It follows an industry standard for SQL and is less restricting than Oracle's MySQL.