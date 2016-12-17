# To-do, thoughts, questions.

# Things to Do

- Provide a mechanism for indicating that a ship has been destroyed.
- Provide a mechanism for queuing and transmitting messages.
- Store the last time each ship/Gorn/bot/... went through the command cycle.
- Provide a means of recording that engines are now useless.
- Establish a set of unit tests for
    - Command stack processing
    - Ship update behavior
    - Gorns
    - Bots (separate from Gorns, not in original game)


# Random Thoughts

1. Should the message mechanism deal with blind text or know more about the semantics of the messages?  Knowing more could allow the UI more flexibility if we start getting fancy later.
  I'd say keep the load off the server as much as possible. The command input should be sent to the ship as-is; make the ship responsible for interpreting and implementing the commands. Server just pokes ships for status and recieves Vector data, plus gets callbacks to resolve combat.
1. We can use listeners to separate motion from ship maintenance, to some extent. Exception:  engine heat.
  I think it's a delegative model - the server gets ship updates and sends the summary to the browser, and the ship does all of the work of resolving commands, etc. Isolates the talk between the client-server (and brings back the mainframe youll-get-your-update-when-I'm-good-and-ready-to-give-it-to-you model).
1. Should we provide a live, graphical monitor mode?
  Two parts - GUI addins for the players and a monitoring app. Monitoring app yes - player GUI sounds like a great candidate for some of those Google Visualization tools in phase 2.
1. Should we provide a mechanism for allocating user names, saving profiles & statistics, etc.?
  Except for the need to keep the player names unique, my reaction is that personalization is a phase 2 feature. Stats for games, etc - logs could be written somewhere? Maybe game summaries? Have an app which can read the summaries and, well, summarize the stats?
1. Is it best to store time remaining for things like acceleration, rotation, etc. or the actual time at which those things are to cease?  If we store time remaining, its easier to pause the world, if needed.
  Understand what you are saying here - does the server provide a centralized timing service and just tells the objects what time it is, or do the object tell the server how much they have remaining. If this was a real-time MMO or trigger-finger game this would have to be more sophisticated, but since this is about re-creating the mainframe experience I'd say the server stays as passive as possible and simply asks the objects to update themselves and call back to the server with their current vectors and firing commands. However, this is an important aspect of the game and definitely needs to be validated with playtesting. Lots and lots of playtesting. Yeth.
1. What does command generation look like for Gorns & bots?
  Bots - phase 2. 
  Gorns - I think we have a GameObject abstract class which specifies an update method called by the server. Gorns implement GameObject but not Moveable. When the server polls everyone to ask for updates, Gorns look for any Ship objects whose x or y position is > absolute 70000 and sends a fire request to the server at the Ship (or closest Ship if there is more than one). The server executes the laser attack. 
1. Original game defined angles and positions using +/- 0-180 model. Should we use 360 degrees?
1. Does the server send filtered or unfiltered output back to the client? One approach would be for the server to return an array of Vectors, one for all ships and Gorns in the game, to the client and let the client do the rendering. Only item here is that it would be relatively trivial using Javascript to take that data and develop an autopilot that finds firing solutions, automatically determines and issues commands, etc. The fact that there are likely to only be two people and some of their acquaintences playing this game reduces the urgency of this concern somewhat, but the issue remains - send everything to the clients and let them work out what to show or make the server determine which specific response goes to a given client?
1. Should we track missiles as separate objects with burn time? This would allow ships to destroy (accidentally or no) missiles with laser fire - assume missile-missile collisions are rare.



# Resolved Items

<img src="http://yuml.me/diagram/usecase/(note: figure 1.2{bg:beige}), [[User]]-(Login),[[Site|Maintainer]]-(Add User),(Add User)<(Add Company),[[Site|Maintainer]]-(Upload Docs),(Upload Docs)<(Manage Folders),[[User]]-(Upload Docs), [[User]]-(Full Text Search Docs), (Full Text Search Docs)>(Preview Doc),(Full Text Search Docs)>(Download Docs), [[User]]-(Browse Docs), (Browse Docs)>(Preview Doc), (Download Docs), [[Site|Maintainer]]-(Post New Event To The Web Site), [[User]]-(View Events)"/>