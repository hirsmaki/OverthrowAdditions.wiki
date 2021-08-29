This tutorial encompasses creation of mission editor testing environment, which helps to make development and testing process less tedious by allowing you to recompile all scripts while the game is running.

1. Extract the overthrow_main.pbo file with pbo tool of your choice.
2. Copy any mission folder from the extracted folder to your arma 3 mission folder: Example: overthrow_main\campaign\missions\OverthrowMpTanoa.Tanoa
3. Move cfgFunctions.hpp file and functions folder to the mission folder in documents.
4. Open config.cpp in overthrow_main and cut line: #include "CfgFunctions.hpp"
5. Paste the same line to top of your description.ext file in documents mission folder.
6. Open cfgFunctions.hpp with a text editor and remove every \overthrow_main\ or replace them with empty. 
So for example: file=\overthrow_main\functions\cleanup
changes to
file=functions\cleanup

Enable mission running in single player by editing or removing the line 65 in <documents mission folder>\functions\player\fn_initPlayerLocal.sqf

repack the overthrow_main folder to a pbo file