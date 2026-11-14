# Creating the administrator account

## Contents

- [Creating an account](#Creating_an_account)
- [Setting expansion](#Setting_expansion)
- [Gaining privileges](#Gaining_privileges)
- [Next step](#Next_step)

**Installation guide**

- [Getting started](Getting_started "Getting started")
- [Installing the game client](Installing_the_game_client "Installing the game client")
- [Building under Windows](Building_under_Windows "Building under Windows")
- [Building under Linux](Building_under_Linux "Building under Linux")
- [Extracting client data](Extracting_client_data "Extracting client data")
- [Loading the HellGroundDB database](Loading_the_HellGroundDB_database "Loading the HellGroundDB database")
- [Basic configuration of core and realm](Basic_configuration_of_core_and_realm "Basic configuration of core and realm")
- [Starting your new server](Starting_your_new_server "Starting your new server")
- **Creating the administrator account**
- [Adding a player account](Adding_a_player_account "Adding a player account")
- [Network configuration](Network_configuration "Network configuration")

You will need an Administrator account to begin managing your new server. We'll start in the *hellground-core* console.

## <span id="Creating_an_account"> Creating an account </span>

This account will have the highest GameMaster level (or gmlevel) on the server. The account username and password can be whatever you choose. Since this account will have a very high privilege level, it is especially important to choose a good password.

The command to add an account is **.account create *USERNAME* *PASSWORD***. So, if we wanted our administrator username to be bobdobbs, and our password to be subgenius1234, we would issue the command **.account create bobdobbs subgenius1234**.

## <span id="Setting_expansion"> Setting expansion </span>

We want to make sure our administrator has access to the TBC content in the game so we need to add the expansion rights. The command to do this is **.account set addon *USERNAME* 1**. We can also use this command for any players that we want to grant access to the expansion areas of the game. For our example, the command is **.account set addon bobdobbs 1**.

## <span id="Gaining_privileges"> Gaining privileges </span>

Finally, we want to give our administrator the highest privilege level, which is defined in the code as permission 8192 (actually there is a level 8838608, but it is meant to be used only in the server console). We set the gmlevel for the administrator with the command **.account set permissions *USERNAME* 8193**. In our example, this would be **.account set permissions bobdobbs 8193**. (8193 = PERM_ADM_HEAD \| PERM_PLAYER, we need this extra 1 to have also all player's privileges eg. loging onto server)

## <span id="Next_step"> Next step </span>

Congratulations, you now have an Administrator account. At this point you can start a game client, log in, roll a character, and have a look around! When you are finished, come back and continue the guide.
