# Extracting client data

## Contents

- [Client data](#Client_data)
- [Terminology](#Terminology)
- [Preparation](#Preparation)
- [Maps](#Maps)
- [VMaps](#VMaps)
- [Moving files](#Moving_files)

**Installation guide**

- [Getting started](Getting_started "Getting started")
- [Installing the game client](Installing_the_game_client "Installing the game client")
- [Building under Windows](Building_under_Windows "Building under Windows")
- [Building under Linux](Building_under_Linux "Building under Linux")
- **Extracting client data**
- [Loading the HellGroundDB database](Loading_the_HellGroundDB_database "Loading the HellGroundDB database")
- [Basic configuration of core and realm](Basic_configuration_of_core_and_realm "Basic configuration of core and realm")
- [Starting your new server](Starting_your_new_server "Starting your new server")
- [Creating the administrator account](Creating_the_administrator_account "Creating the administrator account")
- [Adding a player account](Adding_a_player_account "Adding a player account")
- [Network configuration](Network_configuration "Network configuration")

## <span id="Client_data"> Client data </span>

In order to run the HellGroundCore server, certain data is required from the WoW client. Source data is contained within the MPQ archives that you can see in your client folder. The server will only need parts of what the client contains, so we will need to use special programs, called **extractors** to create files for the server to use.

The extractors are created as a part of the server build process, either by checking the **TOOLS** option in the *Windows Cmake GUI*, or by including **-DTOOLS=1** on the configure line of the Linux build. When you build your core, the extractors will be created to run on the operating system that you use to build. If you build on Windows, you will create Windows tools, if you build on Linux, you will create Linux tools. This is important because you will need to run the extractors from a WoW client directory.

You can also download map tools from <https://drive.google.com/file/d/0B-6VzJLdbyPdYzhsai01S3hMVjg/edit?usp=sharing> but we highly recommend building them on your own, because these are not kept up to date with the main repository.

## <span id="Terminology"> Terminology </span>

DBC  
DBC (DataBaseClient) files are client-side databases containing world data about items, NPCs, environment etc. DBC files are **required** for the server to run.

<!-- -->

Maps  
Map files are used by the server to interpret the in-game terrain, such as the difference between land and water, etc. Map files are **required** for the server to run.

<!-- -->

VMaps  
VMaps (Visual Maps) make it possible to calculate Line-Of-Sight (LOS) relationships. There are special configuration options needed in *hellgroundcore.conf* for VMaps to be activated. VMap files are **not required** for the server to run, but will greatly enhance playability in many ways such as preventing most NPCs from attacking through walls etc.

## <span id="Preparation"> Preparation </span>

Copy **map_extractor.exe**, **vmap_extractor.exe** and **vmap_assembler.exe** (**map_extractor**, **vmap_extractor** and **vmap_assembler** on Linux respectively) to the root folder where your WoW client is installed. If you have built on Linux and you do not have a WoW client on the same machine, you will need to copy the client to your Linux machine (or to an external disk that can be mounted on your Linux machine). Linux-built extractors will not run on Windows.

## <span id="Maps"> Maps </span>

1.  Run the **map_extractor** program. You can run this on Windows by either opening cmd.exe and changing to your WoW client directory, then executing it, or by double-clicking it. It is advised that you open cmd.exe and run that way, since you will not have the option of double-clicking for all of the extractor programs and the opportunity to see possible extraction errors.
    - If the program fails to run, read the error message carefully. The most common error is that you do not have the program in the right directory. It should be in the same place as wow.exe.
2.  The program will create two directories: **dbc** and **maps**. These will both be required for the HellGroundCore server to run.

## <span id="VMaps"> VMaps </span>

1.  Run the **vmap_extractor** program just as you did the map_extractor.

2.  The program will create a directory called **Buildings**, which is needed for the next step.

3.  Create a directory called **vmaps**.

4.  Run the following (NOTE: You will not be able to do this by double-clicking. The command-line arguments are required. You **must** run this from command line):

        vmap_assembler Buildings vmaps

5.  The program will create your vmaps in the **vmaps** directory.

## <span id="Moving_files"> Moving files </span>

1.  Copy the **dbc**, **maps** and **vmaps** directories to your server. The **Buildings** directory is not needed after the vmaps have been created. You can delete it, if you choose to.
2.  Edit your hellgroundcore.conf file. Look for the **DataDir** line.
3.  Set the **DataDir** to the directory that contains the **dbc**, **maps** and **vmaps** directories. Examples:
    - Windows: DataDir = "C:\HellGroundCore\Data"
    - Linux: DataDir = "/opt/hellgroundcore/data"
