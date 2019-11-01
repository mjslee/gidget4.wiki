# Fundamental Skills
A fundamental understanding of the following technologies are required:
- sh / bash / zsh ([`source`](https://bash.cyberciti.biz/guide/Source_command)
  should be understood)
- [git](https://git-scm.com/)
- [docker-compose](https://docs.docker.com/compose/)
- [NuxtJS](https://nuxtjs.org/)
- [VueJS](https://vuejs.org/)
- [Laravel](https://laravel.com/)

A side note: `@` (as in `@/backend`) refers to the project's root directory,
therefore, it will not work in a shell environment.

# Development Tools
Your workspace is arguably the most important thing you'll need to set up.
Without your workspace, there is no productivity. Please note that all
recommendations below are only recommendations, if you have a workflow that you
are comfortable with, do it your way.

#### Operating Systems
Starting off with [Operating
Systems](https://en.wikipedia.org/wiki/Operating_system)...

1. It is highly recommended to develop on a [Linux-based
   distribution](https://itsfoss.com/best-linux-beginners/) such as
   [Ubuntu](https://ubuntu.com/).
2. macOS comes in as a close second.
3. Anything purely Windows is guaranteed to be a headache, so if it's a must,
   use [Windows Subsystem for
   Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10) with
   [Ubuntu](https://www.microsoft.com/en-us/p/ubuntu-1804-lts/9n9tngvndl3q)
   running on it. Although slower, running Ubuntu inside of a [virtual
   machine](https://www.virtualbox.org) is also an option.


#### Browsers
For development, it's recommended to use a Chromium-based browser such as
[Chromium](https://www.chromium.org) or [Brave](https://brave.com). Whilst not
recommended, [Google Chrome](https://www.google.com/chrome) is also a choice if
you aren't too privacy-minded.

[Firefox](https://www.mozilla.org/en-US/firefox/) is also a good choice as its
devtools are the most complete and polished, however, it performs visually
worse in-game (stuttering, etc.) and always will, due to no fault of ours.

The Vue.js devtools extension [for
Chromium](https://chrome.google.com/webstore/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd)
or [for
Firefox](https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/) is
also extremely helpful.

Testing in all major brower engines is required before commiting any frontend
update to the `master` or `dev` branch.


#### Editors
Your (code) editor is your most important tool. Pick one and learn it well.
Learn its keybindings for a massive speed boost.

Here are some commonly used editors, in order of recommendation:
1. [Visual Studio Code](https://code.visualstudio.com) (open-source with large
   community support and [support for
   WSL](https://code.visualstudio.com/docs/remote/wsl))
2. [Sublime Text 3](https://www.sublimetext.com) (very fast but closed-source)
3. [Atom](https://atom.io) (slow, open-source)
4. [Webstorm / PHPStorm](https://www.jetbrains.com/webstorm) (slow,
   closed-source, complicates things)


# Frontend Development

Gidget's frontend is a single-page application (SPA) utilizing the
[Vue](https://vuejs.org/) JavaScript framework.

Gidget uses [Nuxt.js](https://nuxtjs.org/) on top of Vue for its modular
structure.

The Gidget Game logic is considered to be a part of the frontend.

## System Setup
Have your system up-to-date.
```sh
# Ubuntu (+ WSL)
sudo apt update && sudo apt upgrade
```

Install [git](https://git-scm.com), [node.js](https://nodejs.org), and
[npm](https://npmjs.com) using a package manager.
```sh
# Ubuntu (+ WSL)
sudo apt install -y git nodejs npm

# macOS
brew install git node
```


## Project Setup
1. Clone the Gidget repository.
```sh
git clone git@github.com:mjslee/gidget4.git
cd gidget4/
```

2. Checkout a working branch. (Ask if you don't know which one)
```sh
git checkout game
# game as an example
```

3. Change the directory to the `frontend` directory.
```sh
cd frontend/
```

4. Install node dependencies.
```sh
npm install
```

5. Run development server.
```sh
npm run dev
```

6. Open the link provided by the previous command.


## Tests
Tests are handled using [Jest](https://jestjs.io/).
```sh
npm run test
```


# Backend Development
The [docker](https://docs.docker.com/) engine and
[docker-compose](https://docs.docker.com/compose/) must be present on your
system.

## Scripts
Many convenience scripts exist in the `@/scripts` directory.

The `@/scripts` directory can be added to the path either manually or by running
 in the project's root directory.
This will allow the ability to run any script from any location provided that
it's done within the same shell session.

Here's an example:
```bash
# Source the activate script to add `@/scripts` to `$PATH`.
source activate

# Now we have the ability to run any script from any directory.
cd ./backend
artisan serve
```

In the above example, notice how we aren't required to call `../scripts/artisan`
when we are inside of the `@/backend` directory

## Database
Gidget 4 uses [Postgres](https://postgresql.org/) for it's database.

Getting a database container up and running is as easy as running:
```bash
docker-compose up db
```

We will need to run migrations to create the database tables.

## PHP
For dynamic content retrieval and data collection, Gidget 4's backend uses
[PHP](https://php.net) with the [Laravel](https://laravel.com/) framework.

Start the PHP container:
```bash
docker-compose up php
```

### Scripts
Inside of the `@/scripts` directory, there is a convenient script named
`./artisan` that will launch the `artisan` command inside of the PHP container.
```bash
# After running `source activate`
# Start the PHP development server at http://0.0.0.0:8000
artisan serve --host=0.0.0.0

# OR: without `source activate`:
cd scripts/
./artisan serve --host=0.0.0.0
```

### Setup
Before starting the PHP container, a bit of setup needs to be done first.

First, we need to create the environment file: `.env`
```bash
# While inside the project's root directory
cd ./backend

# Duplicate _env to .env
cp _env .env

# Edit .env to your specifications
vi .env
```

Second, an app key needs to be generated.
```
artisan key:generate
```

### Quickstart
```bash
# Add ./scripts to $PATH
source activate

# Set up backend development environment
# This script only needs to be ran once
backend_dev_setup

# Start db and php containers
docker-compose up db php
```
