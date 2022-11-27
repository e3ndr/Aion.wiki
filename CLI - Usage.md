# Installing a package

`aion install PACKAGE[:VERSION]`

**Example:** Install Java (Eclipse's OpenJDK distribution), specifying version 11.

`aion install java-temurin-jre:11`

**Example:** Do a dry run (don't install, just get size, dependency, and conflict information).

`aion install java-temurin-jre:11 --dry`

# Listing all installed packages and their commands

`aion list`

```
java-temurin-jdk: 11      java, javac
java-temurin-jre: 11, 17  java
jeofetch:         1       jeofetch
```

# Listing all commands added to your PATH by Aion

`aion path list`

```
java-temurin-jdk:11 javac
java-temurin-jre:17 java
jeofetch:1          jeofetch
```

# Updating which program controls a command

`aion path update PACKAGE[:VERSION] ...COMMANDS`

**Example:** Updating the "javac" command to JDK 17.

`aion path update java-temurin-jdk:17 javac`

Now, when you run `javac -version` you'll get "javac 17".

# Running a command with a specific path environment

`aion run [-p=PACKAGE[:VERSION]]... COMMAND`

_**Note:** Aion can automatically install the requested package with the `--auto-install` flag._

_**Note:** The command will be executed using the system's console, `CMD` on Windows and `/bin/sh` on Unix. The existing path will still be in place._

**Example:** Run a command with Python 3 and FFMpeg on the path, installing if necessary.

`aion run --auto-install -p ffmpeg -- ffmpeg -hide_banner`

```
Python 3.10.8
Hyper fast Audio and Video encoder
usage: ffmpeg [options] [[infile options] -i infile]... {[outfile options] outfile}...

Use -h to get full help or, even better, run 'man ffmpeg'
```

# Listing installed sourcelists.

`aion sources`

```
https://...               Aion Default Sources
file:///example Example Sources
```

# Adding a new sourcelist.

`aion sources add URL`

# Removing a sourcelist.

`aion sources remove URL`

# Refresh the sourcelist package cache.

`aion sources refresh`

_**Note:** This automatically done for you everytime you add or remove a sourcelist._
