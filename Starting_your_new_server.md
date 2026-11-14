# Starting your new server

## Contents

- [Windows](#Windows)
- [Linux](#Linux)
- [Common pitfalls](#Common_pitfalls)
- [Next step](#Next_step)

**Installation guide**

- [Getting started](Getting_started "Getting started")
- [Installing the game client](Installing_the_game_client "Installing the game client")
- [Building under Windows](Building_under_Windows "Building under Windows")
- [Building under Linux](Building_under_Linux "Building under Linux")
- [Extracting client data](Extracting_client_data "Extracting client data")
- [Loading the HellGroundDB database](Loading_the_HellGroundDB_database "Loading the HellGroundDB database")
- [Basic configuration of core and realm](Basic_configuration_of_core_and_realm "Basic configuration of core and realm")
- **Starting your new server**
- [Creating the administrator account](Creating_the_administrator_account "Creating the administrator account")
- [Adding a player account](Adding_a_player_account "Adding a player account")
- [Network configuration](Network_configuration "Network configuration")

Starting your new server is really quite simple, regardless of your Operating System platform.

## <span id="Windows"> Windows </span>

- Open your server directory in Windows Explorer.
- Double-click the *hellground-realm* program. This will start the authentication server. You should see **Added realm "YourRealmName"** in the console output.
- Double-click the hellground-core program. This will start the world server. You will see a lot of output in this console as the core loads the various required data. The server is ready to use when you see **WORLD: World initialized** in the console output.

## <span id="Linux"> Linux </span>

- Open a terminal session, and *su -* to your hellground user (ex: **su - hellground**).
- Change to the *bin* directory (**cd bin**), and run the authentication server with **./hellground-realm**. You should see **Added realm "YourRealmName"** in the console output.
- Open a second terminal session, and *su -* to your hellground user (ex: **su - hellground**).
- Change to the *bin* directory (**cd bin**), and run the world server with **./hellground-core**. The server is ready to use when you see **WORLD: World initialized** in the console output.

## <span id="Common_pitfalls"> Common pitfalls </span>

There are a few common problems that come up frequently when you are starting out. Most of these are easily corrected.

- If you are running Windows, and either of the programs flashes a console for a second then goes away, open cmd.exe, cd to your server directory, and run the program from the command line. This behavior means that you have errors, but you will not be able to see them if you start using a double-click.
- If either program fails to find the configuration file, make sure that you have named the files *hellgroundrealm.conf* and *hellgroundcore.conf*. Usually, this error happens because someone has chosen to edit the example hellground\*.conf.dist files, and hasn't renamed them properly.
- If your hellground-realm program fails to start, check your database settings in the hellgroundrealm.conf file. They are probably incorrect.
- If your hellground-realm program does not show a **Realm added** message, you have forgotten to add an entry to the realmlist table, or your entry is incorrect. Add or correct the entry.
- If your hellground-core program stops with a complaint about DBC files or maps, you have misconfigured your DataDir or have not properly extracted the client data. Check the DataDir in hellgroundcore.conf, if it is correct, repeat the extraction process using the tools created by the compile. You can not use DBC files from another emulator, or a different client version.
- If your hellground-core program stops because it cannot connect to a database, check the database config lines in hellgroundcore.conf, and complete them properly.
- If either program fails because it cannot attach to a port, you probably have another copy running already.
- If your hellground-core program stops with an error regarding vmaps, then you may not have created them properly, or may have misconfigured the location of the data files. If your DataDir is correct, then you should extract and assemble the vmaps again. You cannot use vmaps that have been built for another emulator, or a different client version.

## <span id="Next_step"> Next step </span>

If there are no errors, you are ready to create an administrator account.
