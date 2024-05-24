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

---

## Building Project Notes on Windows

### Install Visual Studio Community 2019 and select the following options:
* Visual C++ 2019   00435-60000-00000-AA858
* ASP.NET and Web Tools 2019   16.11.115.10959
* C# Tools   3.11.0-4.22108.8+d9bef045c4362fbcab27ef35daec4e95c8ff47e1
* IntelliCode Extension   1.0
* Microsoft JVM Debugger   1.0
* Microsoft MI-Based Debugger   1.0
* Microsoft Visual C++ Wizards   1.0
* Microsoft Visual Studio VC Package   1.0
* NuGet Package Manager   5.11.4
* ProjectServicesPackage Extension   1.0
* Visual Basic Tools   3.11.0-4.22108.8+d9bef045c4362fbcab27ef35daec4e95c8ff47e1
* Visual Studio Code Debug Adapter Host Package   1.0
* Visual Studio Tools for CMake   1.0

### Install Python 3.11.2 (64-bit) and select the following options:

[https://www.python.org/downloads/](https://www.python.org/downloads/)

* Documentation
* Pip
* Python test suite

Under Advanced Option:
* Select all check boxes

### Using pip install the following packages:
* altgraph 0.17.3
* certifi 2023.7.22
* charset-normalizer 3.3.0
* idna 3.4
* pefile 2023.2.7
* pip 23.0.1
* pyinstaller 5.8.0
* pyinstaller-hooks-contrib 2023.0
* PyQt5 5.15.9
* PyQt5-Qt5 5.15.2
* PyQt5-sip 12.11.1
* pywin32 305
* pywin32-ctypes  0.2.0
* requests  2.31.0
* setuptools  65.5.0
* urllib3  2.0.7

### Download the Qt Installer and select the following options during the install:

[https://www.qt.io/download](https://www.qt.io/download)

* Qt Design Studio 4.3.2
* Qt 5.15.2
    * MSVC 2019 64-bit

* Developer and Designer Tools
    * Qt Creator 12.0.1
    * Qt Creator 12.0.1 CDB Debugger Support
    * Debugging Tools for Windows
    * CMake 3.27.7
    * Ninja 1.10.2

### Bulding Hunspell libraries
Download and extract Hunspell.  Using Visual Studio 2019 open and build the Visual Studio project.  Hunspell was one of the key reasons to install a use Visual Studio 2019 instead of a newer version.  This may be something changed if Hunspell binaries were available to link with the final build.

[https://hunspell.github.io/](https://hunspell.github.io/)

### Access the SQLite database
It is recommended you install SQLiteStudio to edit and troubleshoot items in the database.

[https://sqlitestudio.pl/](https://sqlitestudio.pl/)

### Building the installer
To make the installer install the Nullsoft Installer.

[https://hmne.sourceforge.net/](https://hmne.sourceforge.net/)

### Configuring the build environment
The solution should be built using Qt Creator. After opening the Qt project file ProjectNotes.pro, you will need to configure the build environment.

Project Notes looks in the plugins folder for custom Python plugins. Any files in this will be automatically loaded at start time. Create a build step to copy these files at build time. Note: You will need to create additional build steps for any custom plugins.

#### Build Step 1 Values
* Command: xcopy
* Arguments:  /I /Y /F /E "%{sourceDir}/plugins" "%{buildDir}/%{ActiveProject:BuildConfig:Type}/plugins"
* Working directory: %{buildDir}

Project Notes uses Hunspell dictionary files. Create a build step to copy the dictionary files and dictionary configuration to the build folder.

#### Build Step 2 Values
* Command: xcopy
* Arguments:  /I /Y /F /E "%{sourceDir}/dictionary" "%{buildDir}/%{ActiveProject:BuildConfig:Type}/dictionary"
* Working directory: %{buildDir}\%{ActiveProject:BuildConfig:Type}

#### Build Step 3 Values
* Command: xcopy
* Arguments:  /F /Y "%{sourceDir}/help/build/qthelp/Project Notes.qhc*" "%{buildDir}/%{ActiveProject:BuildConfig:Type}/docs/Project Notes.qhc*"
* Working directory: %{buildDir}\%{ActiveProject:BuildConfig:Type}

#### Build Step 4 Values
* Command: xcopy
* Arguments:  /F /Y "%{sourceDir}/help/build/qthelp/Project Notes.qch*" "%{buildDir}/%{ActiveProject:BuildConfig:Type}/docs/Project Notes.qch*"
* Working directory: %{buildDir}\%{ActiveProject:BuildConfig:Type}

### Edit the project file
Edit the Qt project file to find your include and library paths.  See the example config below:
```ini
win32: {
    CONFIG(debug,debug|release): {
        #debug
        DEFINES +=   WIN32 \
                    _WINDOWS \
                    _USRDLL \
                    HUNSPELL_STATIC \
                    _CRT_SECURE_NO_WARNINGS

       INCLUDEPATH += "C:/Users/My Folder/Documents/hunspell/src"
       INCLUDEPATH +="C:/Program Files/Python311/include"
       LIBS += "C:\Users\My Folder\Documents\hunspell\msvc\x64\Debug/libhunspell.lib"
       LIBS += "C:/Program Files/Python311/libs/python311.lib"
    }

    CONFIG(release,debug|release): {
        #release
        DEFINES +=   WIN32 \
                   _WINDOWS \
                   _USRDLL \
                   HUNSPELL_STATIC \
                   _CRT_SECURE_NO_WARNINGS

        INCLUDEPATH += "C:/Users/My Folder/Documents/hunspell/src"
        INCLUDEPATH +="C:/Program Files/Python311/include"
        LIBS += "C:\Users\My Folder\Documents\hunspell\msvc\x64\Release/libhunspell.lib"
        LIBS += "C:/Program Files/Python311/libs/python311.lib"
    }
}
```


