# overview of sequence of play


# Overview

1. Status Display
1. Command Entry
1. Command Cycle
1. Status Display

# Status Display

# Command Entry

At this point the user is offered a prompt to issue a Command or Command Set to the system. The user enters text at the prompt and sends the command to the server by strinking the Enter key.

* Rule: No GUI components (button, etc.) are offered for command submittal to server.


# Command Cycle

When the user enters a command, thus begins The Command Cycle:

1. If somebody destroyed us, convey the message and short-circuit here.  We are done.
- implementation:
1. All of the following is a critical section:
   <ol> 
   <li> Fix the time of this command cycle.</li> 
   <li> Regeneration:  For each (ship/Gorn/bot/...) :</li> 
   <li> Effect repairs: ships, shields</li> 
   <li> Record cooling: engines, lasers (can we do engines now or must this be done when motion is calculated?)</li> 
   <li> Update missile data: loading state, restocking</li> 
   <li> Motion:  For each (ship/Gorn/bot/...) :</li> 
   <li> Obtain the last time this ship/Gorn/bot/... was updated (either by birth or by participating in this cycle). That time will be the start of the processing interval for this entity.</li> 
   <li> Motion involving simultaneous rotation and acceleration requires different equations of motion than linear motion.  Determine if rotation/acceleration will stop in the middle of this interval.  If so, there will be two motion intervals for this entity, otherwise one.  Determine the time endpoints of each interval.</li> 
   <li> For each motion interval:</li>
   <ol> 
   <li> Apply equations of motion:  Recalculate position and velocity.</li> 
   <li> Implement engine heating and energy loss for cooling.</li> 
   <li> Deal with the possibilities of engine overheat destruction.</li>
   </ol>
   </ol>
1. If overheat occurs:
   <ol>
   <li> Add the 10% damage.</li> 
   <li> Mark the engines useless.</li> 
   <li> Detect total destruction.</li> 
   <li> If it occurred before the end of the interval, only acceleration before the blowup should be reflected.</li> 
   </ol>

1. Command processing (for this ship only):
   <ol> 
   <li> Parse the command line</li> 
   <li> Apply each command.</li> 
   </ol>

1. Message processing (Must follow command processing because the results of same must be reflected):
   <ol> 
   <li>If in Gorn space, issue the warning.</li> 
   <li>If messages have been sent from other players, convey them.</li> 
   <li>Generate data display</li> 
   <li>Remember to implement user’s preference for headers.</li> 
   <li>Display extended ship data:</li> 
   <li>If tracking mode on, for the tracked ship.</li> 
   <li>If tracking mode off, for all ships in sensor range.</li> 
   <li>For own ship.</li> 
   <li>Display abbreviated heading data for non-tracked ships if tracking mode is on.</li>
  </ol>



 