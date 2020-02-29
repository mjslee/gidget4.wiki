# Fundamental Skills
A fundamental understanding of the following technologies are required:
- sh / bash / zsh
- [git](https://git-scm.com/)
- [docker-compose](https://docs.docker.com/compose/)
- [NuxtJS](https://nuxtjs.org/)
- [VueJS](https://vuejs.org/)
- [Laravel](https://laravel.com/)

# Development Tools
Your workspace is the most important thing you'll need to set up.  Without your
workspace, there is no productivity. Please note that all recommendations below
are only recommendations, if you have a workflow that you are comfortable with,
do it your way.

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
[Chromium](https://www.chromium.org) or [Brave](https://brave.com).  [Google
Chrome](https://www.google.com/chrome) is also a choice if you aren't too
privacy-minded.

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


# Development Setup

## TL;DR

```sh
# prepare environment
git clone git@github.com:mjslee/gidget4.git
cd gidget4/

# (optional) checkout a working branch
git checkout dev

# setup frontend and backend
./scripts/setup_frontend_dev
./scripts/setup_backend_dev

# run frontend and backend
./scripts/run_frontend_dev
./scripts/run_backend_dev
```

## Prepare Environment

**1.** Clone the [gidget4 repository](#).
```sh
git clone git@github.com:mjslee/gidget4.git
```

**2.** Change directory to the recently cloned repository.
```sh
cd gidget4/
```

**3.** Checkout a working branch.
```sh
git checkout dev
```

## Frontend Development

Gidget's frontend is a single-page application (SPA) utilizing the
[Vue](https://vuejs.org/) JavaScript framework.

Gidget uses [Nuxt.js](https://nuxtjs.org/) on top of Vue for its modular
structure.

Gidget does **not** utilize server-side rendering.

The Gidget Game logic is considered to be a part of the frontend.

#### System Setup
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


#### Project Setup
**1.** Clone the Gidget repository.
```sh
git clone git@github.com:mjslee/gidget4.git
cd gidget4/
```

**2.** Checkout a working branch. (Ask if you don't know which one)
```sh
git checkout dev
```

**3.** Set up frontend development environment.
```sh
./scripts/setup_frontend_dev
```

**4.** Run the development server.
```sh
./scripts/run_frontend_dev
```

5. Open the link provided by the previous command.


#### Frontend Tests
Tests are handled using [Jest](https://jestjs.io/).
```sh
npm run test
```


# Backend Development
The [docker](https://docs.docker.com/) engine and
[docker-compose](https://docs.docker.com/compose/) must be present on your
system.


### Setup

```bash
# Set up backend development environment
# This script only needs to be ran once, it may take a while
./scripts/setup_dev_backend

# Start db and php containers
./scripts/run_dev_backend
```

### Common Issues

Below are issues that may be ran into. Not all solutions will work. Please [open
an issue](https://github.com/mjslee/gidget4/issues) should you run into an
error that prevents you from continuing.

#### "Laradock ... is not a submodule"
```
ERROR: Laradock directory exists but is not a submodule.
```

##### Possible Solution
```
rmdir ./laradock
```
