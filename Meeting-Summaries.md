# Notes from telecons, etc.

# 09/20/09

- Vector model and specifics of ship motion
- MotionState object: pair of vectors (inertia and thrust) plus heading
- scenario: ship starting at 0 with heading 0 and v=10; how does ship come to a stop?
- Game server threading and state updates: how does server interact with objects?
- Server asks objects for updates but needs to apply results fairly
- Object model
- Combatant class is supertype for Ship and Gorn objects
- Ship and Gorn need separate damage implementations (rule spec)
- Concrete implementations with override
- Performance unlikely to be a constraint here
- Role of GameServer in calculating result
- Laser damage - ship fires laser w/no target;server must identifies any hits and notifies object to determine results
- Signature of damage method: firing ship position and power
- Other items
- UI discussion - simple two-pane UI updating to GameManager servlet
- log4j as logger
- no persistence for now
- ToDos
1. MotionComputer utility class - stateless calculator to update position based on vector input
1. Add Spring libraries for constructing initial servlet implementation
1. Complete proposed object model
1. Complete basic UI page



# Details

Add your content here.  Format your content with:
- Text in **bold** or *italic*
- Headings, paragraphs, and lists
- Automatic links to other wiki pages