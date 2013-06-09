# ncombat application architecture

# Deployment

- JDK 5, Tomcat 5.5 or equivalent
- WAR archive
  ** Servlets
  ** HTML/JSP client interaction


# Layers

## Model

- Game server
- Player ship
- Gorn base

## View

- HTML/JSP pages - teletype interface
- AJAX for command - status interchange between client and server

## Controller

- Client interaction servlet [[Command Processor]]
- Game server manager driving state management and updates for all players [[Ncombat Server]]


# Risks

1. Handling 2-D vector math for ship computations
1. Concurrency - latency between clients