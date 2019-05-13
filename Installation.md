### [](#Linux) Linux

* Download the archive and unpack it to an arbitrary location in the file system 
* Set environment variable `JAVA_HOME` to the root directory of the extracted archive (e.g. `/<...>/sapmachine-jdk-11.0.3`)
* Add `$JAVA_HOME/bin` to the environment variable `PATH` 

You might want to use our `.deb` packages if you're on Debian or Ubuntu:
```
sudo bash
wget -q -O - https://dist.sapmachine.io/debian/sapmachine.key | apt-key add -
echo "deb http://dist.sapmachine.io/debian/amd64/ ./" >> /etc/apt/sources.list
apt-get update
apt-get install sapmachine-11-jre
```

***

### [](#MacOS) MacOS

#### Homebrew

Using [Homebrew](https://brew.sh/) is the simplest way to install SapMachine.
HomeBrew is a package manager for Mac. You can use it to manage your SapMachine installations.

At first, if you have not already done it, install homebrew:  
`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

In case you did not just install it, you should update its contents:  
`brew update`

HomeBrew supports the installation of the latest released SapMachine by default:  
`brew cask install sapmachine-jdk`

However, you might want to install other versions, such as early access builds of releases/updates currently in development or older versions of a certain Java release, e.g. SapMachine 11 LTS. For this you can use this tap.

Tap it via:  
`brew tap sap/sapmachine`

Then you can install SAPMachines, picking `<version>` from the list below:  
`brew cask install <version>`

##### Available versions

| Version | JDK | JRE |
|--|--|--|
| SapMachine <MAJOR> Early Access | `sapmachine<MAJOR>-ea-jdk` | `sapmachine<MAJOR>-ea-jre` |
| SapMachine <MAJOR>  Released | `sapmachine<MAJOR>-jdk` | `sapmachine<MAJOR>-jre` |


Example:

```
brew cask install sapmachine11-jdk
brew cask install sapmachine13-ea-jdk
```

#### Direct download

Alternatively, you can download and unpack (double-click in finder) the SapMachine archive for MacOS to an arbitrary location in the file system. You may want to move the resulting directory to `/Library/Java/JavaVirtualMachines` (admin privileges required). If you do so, `/usr/libexec/java_home -V` will show SapMachine. Moreover, if SapMachine is the most recent JDK, the `java` command in the shell will use it. You can try this with `java -version`.

If you prefer not to have SapMachine integrated in MacOS' Java Framework, make sure to set `JAVA_HOME` to the root directory of the extracted archive (e.g. `/<...>/sapmachine-jdk-11.0.3`) and `PATH` (i.e. `$JAVA_HOME/bin`) environment variables.

***

### [](#Windows) Windows
Using the Windows Installer (download the MSI package) is the simplest way to install SapMachine on Windows.

Alternatively, you can:

* Download the zip archive and unpack it to an arbitrary location in the file system 
* Add the System variable `JAVA_HOME` and set it to the root directory of the extracted archive (e.g. `C:\<...>\sapmachine-jdk-11.0.3`) 
* Edit the System variable `PATH` and add `%JAVA_HOME%\bin` to the `PATH`variable separated from the previous path by a semicolon.

***

### Installation with SDKMAN!

[SDKMAN!](https://sdkman.io/) now supports SapMachine. Because of the current length limit in the SDKMAN! version string, SapMachine has to be abbreviated as `sapmchn`. Installing with SDKMAN! is as simple as:
```
sdk install java 11.03.sapmchn
```