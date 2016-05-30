== Idea ==

Have a central server where clients can request a new game started with -s, and a list of currently running games

This is a simple web service, no performance constraints. The service, if needed, spawns a new `main -s`, and sends the hosts IP and port to the requesting client. The client can then start `main -c ${received_host}`.

For this, for the server we need to allow listening on the first open port in a range of possible ports, so a single node can serve multiple games simultaneously.

The server needs to be accessed on these ports from outside, so setting up port forwarding is necessary.

It's also possible for the users to host games themselves, as the central server is bandwith / computing power capped.

When starting main -s, the game registers itself with the central server. The central server checks if the machine the game is running on can be accessed from outside, as in, if port forwarding at the end user is set up correctly. If it is, the user's machine ( and the running instance of main ) is accessible from the central server, clients will now possibly receive its access details when looking for a game.

== basic workflow ==

HM: host machine

CM: client machine

CS: central server

main -s:

     - HM->CS: request registration

     - CS->HM: check reachability (port forwarding)

     - need a kind of heartbeat to handle if HM is shut down

main -c:

     - CM->CS: request available server

     - CS: no available server? spawn main -s locally, bind to client IP ( see later )

           also need a kind of heartbeat, so the process is shut down if no clients connect

     - CS->CM: return available servers

     - CM: select server ( how to determine which one to use? 1st draft: use first found)

     - CM<->HM game

== Undef ==

main -h: how to handle actually starting the game? idea: main -s is locked to a list of IPs ( localhost, own outside IP, first client's IP that initiated the spawning of the process ) for a preconfigured time. if game is not started until then, anyone can start the game

limit max gametime to prevent idleing?

forced halt of server process after goals reached? (need goals for all game modes!)
