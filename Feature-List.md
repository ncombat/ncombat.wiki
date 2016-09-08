# Summary
This page list 

## Feature List

|Feature|Feature Summary|Feature Capabilities|Status|Notes|
|---|---|---|---|---|
|1. Monitor Mode (not implemented)|Special role for limited user group|start & stop server, send special messages and boot players.|not implemented||
|2. Command interface (implemented)|allow entry of chained text commands||implemented|
|A command|Accelerate ship.|Ax,y accelerate from -5 to 5 km/sec^2 (x) from 0 to 300 seconds of acceleration (y). 	Ex: A2,30 accelerate at 2 km/sec^2 for 30 seconds. Final speed = acceleration * time of acceleration. Negative values of acceleration allow you to go in reverse.One km/sec^2 acceleration costs 50 energy units|implemented||
|B command|toggles brief mode on and off. When it is on, it deletes headers to speed printout.|toggles brief mode on and off. When it is on, it deletes headers to speed printout.|implemented||
|E command|send messages. After issuing E command, program asks you to enter a message. ||implemented||
|F command|full power to both shields.|Faster than doing S1,25S2,25 to put power on shields.|implemented||
|G command|gravimetric sensor range adjustment|When signing on, sensor range is 30000 KM. This command allows a player to alter the time it takes for status printout on ships.|implemented||
|H command|gives a brief list of commmands||implemented||
|I command|intelligence command. IX,Y here are the subcommands||implemented||
|I1|Print rotation and speed to attain a parallel course with ship n.||implemented||
|I2|Find range and azimuth to center of combat zone. Ex: I2 prints AZ: 0180 RNG: 27034 TO CENTER.||implemented||
|I3|Print out commander's name, terminal number, user number and kills of ships presently on. EX: I3,2 would give data on ship 2 only. I3 would print data on all ships.||implemented||
|I4|List of last 30 users giving ship, status, kills made, terminal number, usernumber, time on, time off and commanders name. STATUS:  = Still playing, HNG = Ship hung up his phone. LPR = Ship lost all power. DGN = Ship destroyed by gorn base n. DDS = Ship self-destructed. PUR = Ship was purged by a monitor.||implemented||
|I5|Map option. Prints map of area out to sensor range (15 * 15 size). Sx = ship x, Gx = Gorn x, **  two or more ships within square. Zero degrees is straight up, negative degrees left and positive degrees righthand side.||implemented||
|I6|Prints damage on, azimuth to and range to gorn bases still on, if within range set by G command or +/- 15 degrees azimuth.||implemented||
|L command|fire lasers||implemented||
|M command|fire missile||implemented||
|N command|null command||implemented||
|P command|distribute repair rate between two shields and ship||implemented||
|R command|rotate ship||implemented||
|S command|individual shield power adjustment. Sx,y from 0 to 25 power/sec||implemented||
|STOP command|destructs ship and logs you off game, but only if you are at least 30000 away from the nearest ship||implemented||
|Vx command|track ship x||implemented||
|Z command|zero power on both shield. Useful utility command to help conserve ships energy||implemented||
|Disconnect|If a person hangs up the phone, the person who hit them last gets the hung-up persons power and credit for killing that ship. Therefore, hanging up the phone can no longer deprive some worthy soul of a kill and energy||implemented|
