##\Core\App
###__construct
Constructs app object with entry point
Sets application root path and static instance to this.

###__destruct
Shows debugger console on fail

###get
Static method.
Returns app instance

###run
Main app method.
It initialises session, sets timezone and debug handlers,
launches requested controller by route and outputs result