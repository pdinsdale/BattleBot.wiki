# Initial Software Setup

There’s a lot of information here so I've split it up into a few parts:

> * [Git](#git)
>   * [Windows](#windows)
>   * [Linux](#linux)
>   * [Mac OS X](#mac-os-x)
> * [Node.js](#nodejs)
>   * [Windows/Mac OS X](#windowsmac-os-x)
>   * [Linux](#linux-1)
> * [Cloning the Bot](#cloning-the-bot)
> * [Dependencies](#dependencies)
>   * [Better-SQLite3](#better-sqlite3)
>     * [Windows](#windows-1)
>     * [Linux](#linux-2)
>     * [Mac OS X](#mac-os-x-1)
>   * [Everything Else](#everything-else)

Each section is integral, so make sure to read through everything!

## Git

I’m sure you’ve heard of **Git**. Hell, you’re currently on a repository site for Git repos, but you might not have Git installed.

> If you already have Git and the Git Bash shell, you can skip this section.

### Windows

Head to the [Git Downloads Page](https://git-scm.com/downloads) and choose the Windows download.

Run through the installer and you can pretty much keep all the defaults and bam, you should now have Git and the Git Bash shell installed.

### Linux

If you’re on Linux, you probably know how to use the command line so to install Git, simply run the following command, adjusting for your package manager of course:
```
$ sudo apt-get install git
```

### Mac OS X
Wow, what luck! Git comes pre-installed with most modern versions of Mac OS X! If you are unsure if Git is installed though, run the following command:
```
$ git --version
```

If you have Git, you can skip to the next step. If not, scroll back up to the Windows section of Git installation and follow those instructions for Mac OS X because lord knows I’m not retyping that and they’re pretty similar in terms of installation.


## Node.js

Node.js basically allows JavaScript code to be executed outside of a browser and is essential for any Discord bot using JS.

> **IMPORTANT**: Discord.js v12 requires at least Node.js v12!

### Windows/Mac OS X

First, head to the [Node.js Downloads Page](https://nodejs.org/en/download/) and download the LTS version (currently v12) for your operating system.

Run the installer and follow the on-screen prompts.

Once finished, open the **Command Prompt** (Windows) or **Terminal** (Mac OS X) and run the following command to confirm successful installation:
```
$ node -v
```

Congrats! You’ve successfully installed Node.js!

### Linux

Again, if you’re using Linux, it’s assumed you know the command line so we’ll just make this simple for you. To install Node.js and it’s package manager NPM, run the following command:
```
$ sudo apt install nodejs
```

Confirm your installation by running
```
$ node -v
```

Boom, done. Easy? Yeah, obviously, it’s Linux after all.

## Cloning the Bot

Alright, now you actually have to get the bot’s code. This is actually rather simple and the reason you needed to install Git so pay attention.

Open **Git Bash** (or just a normal terminal on **Linux**) and run the following command:
```
$ git clone https://github.com/Phoenix1128/Battlebot.git
```

This clones the entire repository and allows you to access and run the code locally.

And that’s literally it. You’ve successfully cloned the repository! Now though, you must install the dependencies required for it to actually run.

## Dependencies

Now's the time to install everything the bot needs to run. This includes the discord.js library, the databases used, and any other packages defined in the `package.json` file.

First, you must navigate to the bot's directory through the command line. On **Windows**, if you've followed this page exactly, the bot will be in your **Users\\(username)** folder. You can navigate to it using the following command, replace **(username)** with the name of your user folder:
```
cd C:\Users\(username)\Battlebot
```

You can, of course, move this to any location you wish. I'm sure you can figure out the location of the bot if you're on **Linux**.

When you've navigated to the bot's directory, there are a few things that you must do, depending on your operating system. One of our dependencies requires a specific prerequisite to be built on the actual device so depending on your OS, there are different steps to accomplishing this.

### Better-SQLite3

**Better-SQLite3** is used in the **Enmap** package to allow for database persistency.

> NOTE: better-sqlite3 has to be built on the device directly from source code so don’t freak out with everything happening in the terminal or if you think it gets stuck. It will take time. Patience is a virtue.

#### Windows

Windows is, of course, the operating system with the most steps attached so let's just get right down to it.

> The following steps will install Windows Build Tools which take up **3GB** of storage so be sure to plan accordingly!

You must open an **ADMINISTRATIVE** Powershell or Command Prompt and run the following command:
```
npm i -g --add-python-to-path --vs2015 --production windows-build-tools
```

> This might take some time so be ready to sit and wait as it downloads both Python and Windows Build Tools.

After the installation and build are complete, close the window and reopen a new Command Prompt or Powershell and navigate to your bot directory. Run the following command to install better-sqlite3:
```
npm install better-sqlite3
```

Congrats! You've just done literally the most difficult part of this installation! You can skip to the other dependencies now!

#### Linux

Like everything on Linux, the installation of better-sqlite3 is super simple. Just run the following command to install the essential build tools:
```
sudo apt-get install build-essential
```

And then run the next command in your bot's directory to install better-sqlite3:
```
npm install better-sqlite3
```

Congrats! You've just done literally the most difficult part of this installation (except it wasn't that hard because you know, it's Linux). You can skip to the other dependencies now!

#### Mac OS X

To install the tools needed on Mac OS X, you must install [XCode](https://developer.apple.com/xcode/download/).

Once installed, go to **Preferences** > **Downloads** > and install the **Command Line Tools**

And then just run the following command in your bot's directory:
```
npm install better-sqlite3
```

### Everything Else

Literally for everything else, just run the following command in your bot's directory:
```
npm install
```

This installs the rest of the packages defined in the `package.json` file.

And that's it! You're done with software setup!