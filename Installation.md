### [](#Linux) Linux

Unpack the archives to an arbitrary location in the file system and set `JAVA_HOME` / `PATH` environment variables accordingly.
Alternatively, you can use our `.deb` packages if you're on Debian or Ubuntu:

```
sudo bash
wget -q -O - https://dist.sapmachine.io/debian/sapmachine.key | apt-key add -
echo "deb http://dist.sapmachine.io/debian/amd64/ ./" >> /etc/apt/sources.list
apt-get update
apt-get install sapmachine-11-jre
```

#### Installation with SDKMAN!

[SDKMAN!](https://sdkman.io/) now supports SapMachine. Because of the current length limit in the SDKMAN! version string, SapMachine has to be abbreviated as `sapmchn`. Installing with SDKMAN! is as simple as:

```
sdk install java 11.03.sapmchn
```

### [](#Brew) MacOS Homebrew
For MacOS the most convenient way to install SapMachine is [Homebrew] (https://brew.sh/). You can run `brew cask install sapmachine-jdk` which will install the latest released SapMachine into `/Library/Java/JavaVirtualMachines`. We are currently working on creating a custom tap to facilitate the installation of other SapMachine versions.

### [](#MacOS) MacOS Custom
Download and unpack the SapMachine archive (double click in finder) to an arbitrary location in the file system. You may want to move the resulting directory to `/Library/Java/JavaVirtualMachines` (admin privileges required). If you do so, `/usr/libexec/java_home -V` will show SapMachine. Moreover, if SapMachine is the most recent JDK, the `java` command in the shell will use it. You can try this with `java -version`.

If you prefer not to have SapMachine integrated in MacOS' Java Framework, you can set `JAVA_HOME` / `PATH` environment variables accordingly and run it from an arbitrary location in the file system.

### [](#Windows) Windows
You can either download the Windows Installer (MSI) or the zip archive. If you go for the zip archive, simply unpack and set `JAVA_HOME` / `PATH` environment variables accordingly.
