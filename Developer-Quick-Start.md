# Introduction

After returning to this project after a long absence, I realized I didn't remember how things worked.  I created this page to jog my memory, for this time and the next time and ...

# Web Application

ncombat is packaged as a Java EE web application.

- Eclipse metadata is stored with the project to enable easy development in Eclipse.  ncombat can be launched using a standard Tomcat server from within Eclipse.

# Spring Web MVC

- The standard Spring `ContextLoaderListener` is used to start the root `WebApplicationContext`.
- The root context config is located at /WEB-INF/ncombat-context.xml.
- The root context defines the `org.ncombat.GameManager` bean.

- The Spring Dispatcher Servlet is set to load on startup.
- URLs matching `**`.do are mapped to Spring.  These support page-level requests.
- URLs matching `**`.json are mapped to Spring.  These support AJAX requests.

- The context config is located at /WEB-INF/ncombat-servlet.xml.
- Controllers are defined and mapped:
- `/app*` --> `AppController`
- `/game*` --> `GameController`
- `/admin*` --> `AdminController`
- A `JsonView` is set up to render JSON.
- A `JsonInterceptor` is set up, which sets the rendering view to `jsonView` whenever a requested URL ends with `.json`.
- View resolvers are set up:
- First priority is a `BeanNameViewResolver`.  This processes JSON requests.
- Second priority is an `InternalResourceViewResolver`, which renders `/WEB-INF/jsp/`*{view name}*`.jsp`.

# Startup Sequence

- The Spring `ContextLoaderListener` instantiates the root `WebApplicationContext`.
- The root context instantiates the `GameManager` bean.
- The master combatants map is instantiated with it.  This map includes all combatants from all games.
- The `GameManager` bean implements Spring's `InitializingBean` interface, so it is invoked after the properties are set.
- `afterPropertiesSet()` creates a new `GameServer` and starts it.
- The `GameServer` bean:
- Initializes the state of the game on construction.
- On `start()`, a timer is started that calls `runGameCycle()` periodically, i.e. every second (as of this writing).

# main web page
- The index.html