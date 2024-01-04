## Building Project Notes for Ubuntu 23.10

### Install the basic development tools

```bash
sudo apt install build-essential
```

### Install Hunspell development libraries

```bash
sudo apt-get update
sudo apt-get install libhunspell-dev
```

### Install Qt based development tools

```bash
sudo apt-get install qtbase5-dev
sudo apt-get install libqt5webkit5-dev
sudo apt-get install qtcreator
sudo apt-get install qt5-make
sudo apt-get install qttools5-dev
sudo apt-get install python3-dev
```
### Configure the build environment

The solution should be built using Qt Creator.  After opening the Qt project file ProjectNotes.pro, you will need to configure the build environment.

Project Notes looks in the plugins folder for custom Python plugins.  Any files in this will be automatically loaded at start time.  Create a build step to copy these files at build time.   Note: You will need to create additional build steps for any custom plugins.

#### Build Step 1 Values
- **Command:** mkdir
- **Arguments:** -p %{buildDir}/plugins
- **Working directory:** %{buildDir}

#### Build Step 2 Values
- **Command:** cp
- **Arguments:** --R %{sourceDir}/plugins %{buildDir}/
- **Working directory:** %{buildDir}

Project Notes uses Hunspell dictionary files.  Create a build step to copy the dictionary files and dictionary configuration to the build folder.

#### Build Step 3 Values
- **Command:** cp
- **Arguments:** -R %{sourceDir}/dictionary %{buildDir}/
- **Working directory:** -R %{sourceDir}/dictionary %{buildDir}/


