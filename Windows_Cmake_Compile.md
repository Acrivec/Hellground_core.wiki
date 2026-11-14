# Windows Cmake Compile

## Contents

- [INTRODUCTION](#INTRODUCTION)
  - [Software Required](#Software_Required)
- [PULLING AND COMPILING THE SOURCE](#PULLING_AND_COMPILING_THE_SOURCE)
  - [Pulling the Source](#Pulling_the_Source)
  - [Configuring and Generating Visual C++ solutions with CMake](#Configuring_and_Generating_Visual_C.2B.2B_solutions_with_CMake)
  - [Compiling the Source](#Compiling_the_Source)
  - [Keeping the code up to date](#Keeping_the_code_up_to_date)

|     |
|-----|
|     |

## <span id="INTRODUCTION"> INTRODUCTION </span>

One of the great things about HellGroundCore has always been that you have many choices available to you when building a system. For most of us, the first choice has been which operating system to use for our system. It was, quite likely, an easy choice to make, since we all have our preferred system. The two most popular build platforms would seem to be Microsoft Windows and one of the many varieties of Linux in common use.

As a cross-platform system, it would seem that the OS choice for HellGroundCore would make very little difference, and usually it hasn't. The developers have been very careful to make sure that the code will build no matter which OS you have. There have, however, been occasions when one of the platforms would build, but another would not. This has always caused some frustration for both the devlopers, as well as those of us building the code on our own systems.

At the heart of the problem was one simple detail; the Windows build and the Unix/Linux builds did not use the same method for keeping track of the components of the code during the build process. As a means to avoid this frustration, a great deal of work has gone into creating a build method using cmake, which can be managed in such a way that all of the platforms use the same process to create the software.

This guide is meant to introduce you to the proper steps in building HellGroundCore on your Windows system using cmake.

If you have been building cores for awhile, this is a new process for you. Don't be intimidated by the number of steps. After a couple of builds, you will probably never need to refer to this document again.

**Important***: As the HellGroundCore project is highly active, portions of the guide may be outdated. In case something fails, please check the [forum](http://forum.hellground.net/), which will usually have an answer to your questions.*

### <span id="Software_Required"> Software Required </span>

- TortoiseHG \[[Download](http://tortoisehg.bitbucket.org/)\]

<!-- -->

- Visual C++ 2008 Express \[[Free Download](http://www.microsoft.com/downloads/details.aspx?familyid=F3FBB04E-92C2-4701-B4BA-92E26E408569&displaylang=en#filelist)\] (Download and run vcsetup.exe) **or** Visual C++ 2010 Express \[[Free Download](http://www.microsoft.com/express/Downloads/#2010-Visual-CPP)\].  
  **Beware**, Express editions do not support 64-bit compilation by default and making them do so is arduous at best.

<!-- -->

- MySQL server \[[Community Edition Download](http://dev.mysql.com/downloads/mysql/)\] (We recommend to use the most recent 5.1.x version. If you choose to use another version, do NOT download the Essentials package. You will not be able to compile the core using that package. Download the 32bit version if you have a 32bit compiler and the 64bit version if you have a 64bit compiler.)

<!-- -->

- .NET Framework 3.5 \[[Download](http://www.microsoft.com/downloads/details.aspx?FamilyId=333325FD-AE52-4E35-B531-508D977D32A6&displaylang=en)\] (this should already have been installed with your Windows updates)

<!-- -->

- SQLYog \[[Community Edition Download](http://www.webyog.com/en/downloads.php)\] or MySQL [GUI Tools](http://dev.mysql.com/downloads/gui-tools/5.0.html)

<!-- -->

- CMake 2.8.2 for Windows \[[Download](http://www.cmake.org/cmake/resources/software.html)\]

<!-- -->

- OpenSSL 1.0.0a for Windows \[[Download-32bit](http://www.slproweb.com/download/Win32OpenSSL-1_0_0a.exe)\] \[[Download-64bit](http://www.slproweb.com/download/Win64OpenSSL-1_0_0a.exe)\]  
  (Download the 32bit version if you have a 32bit compiler and the 64bit bit version if you have a 64bit compiler - Do NOT use the light version.)

If you use different PCs for compile/run HellGroundCore, install one of the following packages on your Server-PC to avoid missing dependencies (depending on your Visual Studio Version and your Server-PC Operating System)

- Microsoft Visual C++ 2008 Redistributable Package SP1 \[[x86](http://www.microsoft.com/downloads/details.aspx?familyid=A5C84275-3B97-4AB7-A40D-3802B2AF5FC2&displaylang=en)\] / \[[x64](http://www.microsoft.com/downloads/details.aspx?familyid=BA9257CA-337F-4B40-8C14-157CFDFFEE4E&displaylang=en)\]

<!-- -->

- Microsoft Visual C++ 2010 Redistributable Package \[[x86](http://www.microsoft.com/downloads/details.aspx?familyid=A7B7A05E-6DE6-4D3A-A423-37BF0912DB84&displaylang=en)\] / \[[x64](http://www.microsoft.com/downloads/details.aspx?familyid=BD512D9E-43C8-4655-81BF-9350143D5867&displaylang=en)\] / \[[ia64](http://www.microsoft.com/downloads/details.aspx?displaylang=en&FamilyID=1a2df53a-d8f4-4bfe-be35-152c5d3d0f82)\]

  
Again:  
*- For OpenSSL, do **NOT** use the light version.  
- For MySQL, do **NOT** use the "essential"-version.*

## <span id="PULLING_AND_COMPILING_THE_SOURCE"> PULLING AND COMPILING THE SOURCE </span>

Before you start this phase you should have installed TortoiseHG, Visual Studio, MySQL, and OpenSSL.

### <span id="Pulling_the_Source"> Pulling the Source </span>

Create a directory in which Core files will be pulled (for example: **C:\HellGroundCore**).

Right-click on the directory and click on 'TortoiseHG' -\> 'Clone a Repository'.

Fill in the data as follows:

    Source Path: https://hellgroundcore.googlecode.com/hg/
    Destination Path: C:\HellGroundCore

Click on 'clone'. Wait a few minutes (or less) and all the files will be pulled in the directory **C:\HellGroundCore**.  

### <span id="Configuring_and_Generating_Visual_C.2B.2B_solutions_with_CMake"> Configuring and Generating Visual C++ solutions with CMake </span>

In order to avoid possible issues, you cannot build the core in the directory where you have stored the source code. It must be built in a separate directory. In our case, we've placed it in C:\Build (your location could be somewhere else, if you choose for it to be).

Since you have downloaded the required software above, you should have the MySQL / OpenSSL headers and related files already in place and ready to go. If you haven't installed the required software, STOP and do that now.  

REMEMBER:

*- For OpenSSL, do **NOT** use the light version  
- For MySQL, do **NOT** use the "essential"-version.*

***As quoted on the MySQL page :***

***The Windows "msi-essential-\*" installers do not include: Instance Manager tool, Documentation,* Development headers *etc.***

*If you have installed the MySQL-Essentials of non-5.1 version then you WILL need to uninstall it and then install the FULL MySQL package.  
If you use MySQL server 5.1, you can rely on MySQL files supplied with Trinity Core and even the Essentials package will do.*  

*Similar considerations pertain to OpenSSL vs. OpenSSL Light, but so far HellGroundCore doesn't provide any OpenSSL files and you really need to AVOID the Light version in any case.*  

Open the CMake GUI - The window will look similar to this:

[![CMake-Gui](images/CMake1.png)](images/CMake1.png "CMake-Gui")

  
The two top text areas are used to tell CMake where look for the source tree, and where to put the build files.

Now set the source to where you have checked out the HellGroundCore sourcecode (in this case C:/HellGroundCore), and then set the Build directory to where you have created your dedicated folder (in this case C:/Build) using the Browse buttons as in the screenshots.

  
[![Setting the Build Directory](images/CMake3.png)](images/CMake3.png "Setting the Build Directory")  
  

  

When you have set the source and build directories, you can click Configure.  
CMake is capable of creating VS6, VS7 + VS7.NET, VS8, VS9 and VS10 solutions and project files.

**Note! CMake is NOT a cross-architecture compiler; it merely generates the build files required for the compiler you choose.**  
**Choose the option for the compiler that you are actually running. STOP and check which one, if you are not sure.**

[![Choose your Compiler](images/CMake5.png)](images/CMake5.png "Choose your Compiler")

  
Then click Finish.

[![Continue with your Compiler Choice](images/CMake6.png)](images/CMake6.png "Continue with your Compiler Choice")

  
After you click Finish, cmake will process the source code and analyze the CMakeLists.txt for the various source components.  
When it has finished, you will see a list of options which need to be confirmed (the red parts).

[![Confirm Build Options](images/CMake7.png)](images/CMake7.png "Confirm Build Options")

  
Go through them and check/uncheck those you want enabled/disabled (you can hover the options to see what they are used for).

**IMPORTANT ADDENDUM:** There is a new option for creating the dbc/map/vmap utilities, **TOOLS**. This option is off by default. If you need to extract maps, you should make sure to check the **TOOLS** option.

If you have installed MySQL version other than 5.1, be sure to UNCHECK the WITH_MYSQL_SOURCES option. This tells CMake to look for include files and libraries in your MySQL installation instead of using the MySQL source files provided with HellGroundCore (which are 5.1.50). Remember, unchecking WITH_MYSQL_SOURCES requires that you have full MySQL package (not Essentials) and that your selected compiler is for the same architecture (32bit/64bit) as your MySQL. If you have 5.1.x, you need not worry - just leave WITH_MYSQL_SOURCES checked.

The text area at the bottom on the cmkae GUI will display important notifications of what the program found while configuring your build.  
If there are any errors in the list, check your system to find the proper way to handle them.  

Here are the default options:

[![HellGroundCore Defaults](images/CMake9.png)](images/CMake9.png "HellGroundCore Defaults")  

  
Once you have made all of your choices, click Configure again to confirm them.

If CMake finds errors in your configuration, it will return to the confirmation list, with the options displayed in red. Review the notification area, and make whatever changes are called for. If CMake finds no issues, the option area will be white, and you are ready to continue.

Click on **Generate**, and CMake will create the solutionfiles/projectfiles/makefiles it requires to build for your specific compiler.

[![Ready to Compile!](images/CMake10.png)](images/CMake10.png "Ready to Compile!")  

  
When CMake is finished, you will see a messages that says "Generating done". At this point, you are ready to start your compiler and build the core.

Open your build folder, then open the solution file and proceed to the next step - Compiling the Source.

### <span id="Compiling_the_Source"> Compiling the Source </span>

Go on the top menu 'Build' and click on Configuration Manager. Make sure you set the build to 'release Win32' or 'release x64' depending on the Operating System HellGroundCore will be running on and what you have set during CMake configuration.  

Warning:  Visual C++ 2008 Express edition does not support the 64 bit platform.  You will need to install the full Visual Studio, as well as additional components to enable 64 bit support.  Refer to Microsoft's website and documentation for more details.  
Now go back to the 'Build' menu and click on 'Clean Solution'. Unless you are just testing a compilation, it is always best to clean your build before compiling your new HellGroundCore revision. Compilation length differs from machine to machine, you should expect it to take 15-30 minutes.

You will find the following message once the compilation has finished successfully:

    ========== Build: 14 completed, 0 failed, 0 up-to-date, 1 skipped ==========

You will find the freshly compiled binaries in the **C:\build\\** folder, in this example, as specified during the CMake configuration process.

You will need the following files in order for the core to function properly:

    ACE.dll
    libeay32.dll
    libmySQL.dll
    ssleay32.dll
    hellgroundcore.conf.dist
    hellground-core.exe
    hellgroundrealm.conf.dist
    hellground-realm.exe

Some files might not be there (i.e. libeay32.dll, libmySQL.dll, ssleay32.dll) and so you might have to copy them over from the original installation/bin directories (OpenSSL/MySQL).

Delete any other file which is not in the above list, you will not need them.

### <span id="Keeping_the_code_up_to_date"> Keeping the code up to date </span>

HellGroundCore Developers are always at work fixing and adding new features to the core. You can always check them [here](http://bitbucket.org/hellground/hellgroundcore/changesets) or by using the ToroiseHG View Changelog option.

Simply right-click on your **C:\HellGroundCore** folder and click on 'TortoiseHG' -\> 'Synchronize'. Click on the button 'pull' at top of the window and it will start pulling the new/updated files. Once it is finished click on 'Update to Branch Tip' at the bottom of the window and you are done! Now you can repeat the compiling procedure above.

It is always best to remove the binaries from the **C:\Build\bin** folder every time you compile a new revision (and remember to clean your build).

  

- Troubleshooting
