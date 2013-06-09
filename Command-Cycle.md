# Description of ncombat command cycle and event model.

When the user enters a command, thus begins The Command Cycle:

- If somebody destroyed us, convey the message and short-circuit here.  We’re done.
- All of the following is a critical section:
- Fix the time of this command cycle.
- Regeneration:  For each combatant (ship/Gorn/bot/...) :
- Effect repairs: ships, shields
- Record cooling: engines, lasers (can we do engines now or must this be done when motion is calculated?)
- Update missile data: loading state, restocking
- Motion:  For each combatant (ship/Gorn/bot/...) :
- Obtain the last time this combatant (ship/Gorn/bot/...) was updated (either by birth or by participating in this cycle). That time will be the start of the processing interval for this entity.
- Motion involving rotation requires different equations of motion than linear motion.  Determine if rotation will stop in the middle of this interval.  If so, there will be two motion intervals for this entity, otherwise one.  Determine the time endpoints of each interval.
- For each motion interval:
- Apply equations of motion:  Recalculate position and velocity.
- Implement engine heating and energy loss for cooling.
- Deal with the possibility of energy exhaustion.
- Deal with the possibilities of engine overheat destruction.  If overheat occurs:
- Add the 10% damage.
- Mark the engines useless.
- Detect total destruction.
- If it occurred before the end of the interval, only acceleration before the blowup should be reflected.
- Reset the update times for each combatant
- Command processing:  For each combatant (ship/Gorn/bot/...) :
- For each command in the (ordered) queue:
- Implement it
- Implementation might involve message generation, such as damage received, damage caused, or ship-to-ship communication messages.
- Message processing (Must follow command processing because the results of same must be reflected):
- If in Gorn space, issue the warning message.
- Generate data display
- Remember to implement user’s preference for headers.
- Display extended ship data:
- If tracking mode on, for the tracked ship.
- If tracking mode off, for all other ships in sensor range.
- For own ship.
- Display abbreviated heading data for non-tracked ships if tracking mode is on.
- Display status data on own ship (energy, shield damage, etc.)

Things to Do:

	See [Random Thoughts

 	See [ToDosAndThoughts#Random_Thoughts](ToDosAndThoughts#Things_To_Do])
 	