# Sequence of commands - needs to be reconciled with Command Cycle - this is just to get my thoughts organizaed for that discussion.



# Questions

1. how to minimize threading and synchronized code? 

# Summary

Proposed sequence of commands
 
|| **Step** || **Component** || **Implemented** || **Sends** || **Recieves** ||  **Logs?** ||
|| 1 || User interface - WebBrowser ||  Standard web browser || commandString, guid || statusUpdate ||  none (browser) ||
|| 2 || Session Manager-GameManager || servlet || commandString, guid || statusUpdate ||  server ||
|| 3 || Game Server - GameServer || Java package of classes to complete computations and resolve game rounds || update request to GameObjects || recieves/reads Status object ||  server ||

# System Use Cases

 == User input == 

 == Game Initialization - No Active Game == 
precondition: no active games
 
 == Game Initialization - Existing Games  == 
Precondition: active games
1. User loads landing page. Landing page gathers handle.
1. Handle submitted to GameManager with IP address, etc.
1. Optional pre-processing of handle, browser, etc
1. Exception: If user has Javascript disabled, display warning and stop.
1. Exception: If user or IP is on BanList, display warning and stop.
1. GameManager passes GUID and PlayerHandle to GameServer
- GameServer is a singleton so if active it just hands itself back
- Alternate: If GameServer does not exist
- GameServer initializes with default parameters
- GameServer creates four GornBase objects and adds to GornArray
1. GameServer initalizes new Ship object with guid, playerhandle
1. Ship initial values set
1. GameServer adds Ship object to ShipArray
1. GameServer shuffles array and iterates over Ship object, calling getStatus() on each and adding output to Ship[n].MessageQueue.

 == Game play == 
1. User command string (commandString) submitted to GameManager.
1. GameManager performs minimal validation and calls GameServer.addCommand(guid, commandString).
1. GameServer uses guid to reference appropriate Ship object and call Ship.addCommand()
1. Ship.addCommand(commandString) parses command sting and makes appropriate changes in ship internal objects (setRotation, fire missile, fire laser, adjust shiels, etc)
1. GameServer calls update() method.
1. Update method
1. Shuffles ShipArray and GornArray
1. Calls Ship.update() on each Ship object
1. Ship.update()
1. checks for destruction
1. conditions: >=100% damage or 0 power
1. if destroyed
1. add destroyed message to all ship message queues
1. award kill credit and remaining power to last successful attacker
1. delete ship from ShipArray.
1. call GameManager.killShip(guid) - GameManager no longer accepts entries for that GUID
1. resolves displacement based on current KineticVector
1. applies commandStack for 1 second interval
1. updates ThrustVector with orientation
1. rotation remaining
1. thrust remaining
1. engine heat increase/decrease
1. engine heat status check
1. Updates KineticVector by cross-product with result of ThrustVector
1. decrements missile tube reload times, laser cooldown time
1. fire Missile
1. ship checks for free tube (loaded)
1. calls GameServer.fireMissile(guid, ship id)
1. deducts missiles from inventory
1. sets tube reload time
     
# YUML test

Trying to figure out how to include images in this wiki. YUML (http://yuml.me/) seems like a good choice because you can create diagrams without using a GUI, but the syntax is a web call and Google Code wants an image extension. Testing how I can include the YUML in this wiki page - right now looks like adding a ?.png makes both entities happy enough to show the pic on this page.

<img src="http://yuml.me/diagram/scruffy/class/[[Web Browser]]->[[Game Manager]]?.png"/>

# end YUML test
