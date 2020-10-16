# Introduction

After returning to ncombat after a long absence, I realized I didn't remember how things worked.  I created this page to jog my memory, for this time and the next time and ...

# Web Application

Ncombat ...

- is packaged as a Spring Boot application, built by Maven
- can be imported to Eclipse as an "Exising Maven project."
- after running mvn clean install, can be launched standalone using Spring Boot's built-in server with java -jar /path/to/jar

# Spring Web MVC

## web.xml

- The standard Spring `ContextLoaderListener` is used to start the root `WebApplicationContext`.
- The Spring Dispatcher Servlet is set to load on startup.
- URLs matching `*.do` are mapped to Spring.  These support page-level requests.
- URLs matching `*.json` are mapped to Spring.  These support AJAX requests.

## Root Context

- The root context config is located at `/WEB-INF/ncombat-context.xml`.
- The root context defines the `org.ncombat.GameManager` bean.

## Servlet Context

- The servlet context config is located at `/WEB-INF/ncombat-servlet.xml`.  
- Controllers are defined and mapped:
  - `/app*` --> `AppController`
  - `/game*` --> `GameController`
  - `/admin*` --> `AdminController`  
- A `JsonView` is set up to render JSON.
- A `JsonInterceptor` is set up, which sets the rendering view to `jsonView` whenever a requested URL ends with `.json`.
- View resolvers are set up:
  - First priority is a `BeanNameViewResolver`.  This processes JSON requests.
  - Second priority is an `InternalResourceViewResolver`, which renders `/WEB-INF/jsp/`*{view name}*`.jsp`.

# Server Startup Sequence

- The Spring `ContextLoaderListener` instantiates the root `WebApplicationContext`.  
- The root context instantiates the `GameManager` bean.
- The `GameManager` bean:
  - Instantiates the master combatants map, which includes all combatants from all games.
  - Creates a new `GameServer` and starts it.
- The `GameServer` bean:
  - Initializes the state of the game on construction.
  - On `start()` (called by `GameManager`), a timer is started that calls `runGameCycle()` periodically, i.e. every second (as of this writing).

# Player Startup Sequence

- The web entry point is `game.do`.
- `GameController` method `game()` forwards to `ncombat.jsp`.
- `ncombat.jsp:`
  - Loads jQuery.
  - Loads the teletype simulator (from `teletype.js`).
  - Starts a timer that invokes `gamePing.json` asynchronously every 30 seconds (see [Ping](#ping)).
  - Presents the user interface.
  - Calls `start()` on the teletype simulator.
  - Loads the instructions from `html/content/docs/COMINFO.txt` into the DOM.
  - Performs an AJAX post to `gameJoin.json` to introduce the user to the server (see [Game Join](#game-join)).

# Game Join

The Game Join operation is intended to introduce a new player to the server.  When all goes well, an HTTP session is created for the user, the welcome message is displayed, and the new player is prompted to enter his name.

-  The web entry point is `gameJoin.json`.
- `GameController` method `gameJoin()`:
  - Creates an HTTP session, if necessary.
  - Checks if a `Combatant` already exists for this session.  If it does, it probably happened because the user hit refresh in the middle of a game.  In that case, an AJAX response is returned here to return the user to the command cycle (see [Game Login](#game-login)).
  - Displays the startup message.
  - Returns an AJAX response.
    - The prompt will request the user's name.
    - The URL for the response with the user's name is set to `gameLogin.json`.

# Game Login
- The web entry point is `gameJoin.json`.
- `GameController` method `gameLogin()`:


# Game Commands
- The web entry point is `ncombat/gameCommands.json`.



# Ping

- On startup, `ncombat.jsp` starts a timer that invokes `gamePing.json` asynchronously every 30 seconds.
- `GameController.gamePing()` processes the response:
  - Results are returned using JSON defined by the Java classes `GameStatusModel` and `GameStatus`.
  - Error conditions are checked
    - On failure, if any, the AJAX call returns to the UI with `success = false` in the JSON.  
    - **As I write this, I see no processing for the `success` flag in `ncombat.jsp`.  This might be a bug, and should be investigated.**
    - Conditions checked:
      - Session must exist.
      - `Combatant` must exist.  The session property `COMBATANT_ID` is used to check this against the record maintained by the Java `GameManager` class.
      - The combatant must be alive.  If this is not the case, `alive = false` is returned to the UI, causing it to close the command console and announce end of game.
    - If all is well, `Combatant.lastContactTime` is populated with the current system time to indicate a successful ping and the AJAX call returns with `success = true`.
