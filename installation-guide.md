_This guide outlines installation of the software, and creation of the user accounts, needed to partake in the workshop. Feel free to skip parts of the installation if you already have some of the software installed._

### Install Git and Node.js

Download and Install:
* [Git](http://git-scm.com/downloads)
* [Node.js](http://www.nodejs.org)

### Create accounts on GitHub and Heroku

Create a user account on:
* [GitHub](https://github.com/join)
* [Heroku](https://heroku.com/)

### Install the Heroku Toolbelt and login to your Heroku account

Download and install the [Heroku Toolbelt](https://toolbelt.heroku.com/). Then open a command-line shell and use the heroku command to login to your account.

### Fork and clone the every-bit-matters repository:

[Fork](https://help.github.com/articles/fork-a-repo/#fork-an-example-repository) the [every-bit-matters](https://github.com/krsjan/every-bit-matters) repository. Then [clone](https://help.github.com/articles/cloning-a-repository/) your fork of the repository.

### A note about command-line shell for Windows users

This workshop is designed around using a command-line shell for running git, node and the heroku toolbelt. If you're new to the command-line, we recommend using [PowerShell](https://technet.microsoft.com/en-us/library/dn425048.aspx).

Command-line integration should come as default with node and the heroku toolbelt, but the folder containing `git.exe` has to be added to the PATH environment variable. Have a look at [this stackoverflow question](http://stackoverflow.com/questions/26620312/installing-git-in-path-with-github-client-for-windows) if you need a pointer to how this is done.

When you're done, open Powershell and run the commands:

```
> git
usage: git [--version] [--help] [-C <path>] [-c name=value]
           [--exec-path[=<path>]] [--html-path] [--man-path] [--info-path]
           [-p|--paginate|--no-pager] [--no-replace-objects] [--bare]
           [--git-dir=<path>] [--work-tree=<path>] [--namespace=<name>]
           <command> [<args>]

(rest of output is omitted)

> node --help
Usage: node [options] [ -e script | script.js ] [arguments] 
       node debug script.js [arguments] 

(rest of output is omitted)

> heroku
Usage: heroku COMMAND [--app APP] [command-specific-options]

(rest of output is omitted)
```
