# Getting started

**Installation guide**

- **Getting started**
- [Installing the game client](Installing_the_game_client "Installing the game client")
- [Building under Windows](Building_under_Windows "Building under Windows")
- [Building under Linux](Building_under_Linux "Building under Linux")
- [Extracting client data](Extracting_client_data "Extracting client data")
- [Loading the HellGroundDB database](Loading_the_HellGroundDB_database "Loading the HellGroundDB database")
- [Basic configuration of core and realm](Basic_configuration_of_core_and_realm "Basic configuration of core and realm")
- [Starting your new server](Starting_your_new_server "Starting your new server")
- [Creating the administrator account](Creating_the_administrator_account "Creating the administrator account")
- [Adding a player account](Adding_a_player_account "Adding a player account")
- [Network configuration](Network_configuration "Network configuration")

**HellGroundCore** is one of the Wow server emulation platforms. The goal of the project is to create an accurate emulation of the Wow gaming experience of TBC patch.

## <span id="Components"> Components </span>

Emulation project consists of two basic elements:

[*HellGroundCore*](https://bitbucket.org/_hellground/hellground-core/src/default/)  
Core software, which consists of **hellground-core** (game server engine application) and **hellground-realm** (authentication application).

[*HellGroundDB*](https://bitbucket.org/_hellground/hellground-database/src/default/)  
Game database, which contains the content needed to run the emulation.

## <span id="Requirements"> Requirements </span>

In order to successfully build and run the emulation, you will need to ensure that you have the following:

1.  Wow client with TBC expansion — patched to version 2.4.3.
    - Please note that the emulation may be played without the expansion, as the system architect you will need it in order to obtain all of the necessary server files.
2.  Machine capable of compiling and running server applications.
    - Minimal practical specs for testing the software would be 1.3+ GHz processor, 1 GB RAM, and 20 GB free disk space. The game client required to obtain server files will take just slightly more than 8 GB of disk space. Server files, including the database, will take approximately 3 GB of disk space. You should plan additional space for backups, build files, etc.
    - In order to host the game for more than one or two players, this should be at least a 2.2+ GHz processor, 2 GB RAM, and 20 GB free disk space.
    - Your hosting capacity increases with higher speed, or multiple processors, and additional RAM.
3.  Operating system software with an appropriate compiler. *Detailed information will be provided later in the guide.*
    - For building on Microsoft Windows, you should have at least Windows XP SP2 and the Visual Studio 2010 SP1 compiler and a complete build toolchain.
    - For building on Linux, you should have a distribution with a current 2.6 kernel, and a complete toolchain with a gcc/g++ 4.6+.
4.  MySQL database installation. This can be on a different machine or the same machine as the server.
    - It is recommended that you build on the same machine when starting out to get acquainted with the basics.
5.  A reasonable internet connection for obtaining the software and allowing game clients to connect from outside your network.
6.  HellGroundCore is not a repack. In order to use the software, you will need to have or develop the necessary skills to compile the software and load the database on your own.

## <span id="Next_step"> Next step </span>

You should feel comfortable that you have sufficient hardware and the willingness to build the system before you begin. The process may be difficult for you at times if you are just starting out working with the tools. The end result, however, is a system that runs very well, and the satisfaction of knowing that you did it yourself.
