# My Stack

## Frontend

### Bun/Node.JS

I chose [bun](https://bun.sh) as my runtime because it's fast and has some compatibility with NodeJS.  I was sold when I heard it had better speed and built-in testing similar to Jest.  Sadly, Vite which I am use to, doesn't support Bun, so there are Node.JS remnants.

### Svelte

I've been reading quite a bit about Svelte being very developer friendly and being liked by many who have used it.  It's also pretty fast, which is always a plus.

As time had gone by, I learned it was much simpler to use than Vue in a couple of areas, which was initially a hurdle for me because I would over think my components.

### Vite

I'm honestly use to Vite and Sveltekit seemed to be based off Vite, so I didn't think too much about alternatives.

### Chakra UI Svelte

I'm not very good at designing a frontend, so I thought integrating a tool for designing a UI was better.  Unfortunately I need to modify [Chakra UI Svelte](https://github.com/elcharitas/chakra-ui-svelte) since it's somewhat not useable.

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