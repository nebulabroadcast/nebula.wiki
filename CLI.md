# Command line utilities

Command line utilities are deployed using Makefile in Nebula root directory.

## nxa

Command line asset browser

## nxs 

Service control. Calling `nxs` without additional parameters shows a list of installed services. Additionally, you can call the command with following syntax `nxs action id_service`

Possible values for `action` parameter are:

 - `start` - start the service specified
 - `stop` - stop the service specified
 - `kill` - kill the given service 
 - `auto` - enable service autostart
 - `noauto` - disable service autostart

## nxadduser

Creates a new user. This command takes no additional parameter.

## nxpasswd

Sets a password for an existing user. This command takes no additional parameter.

## nxl 

Starts a real-time log viewer

## nxt

Executes specified `tool plugin`. nxt command also handles needed environment variables, so it is possible to use it from Cron.