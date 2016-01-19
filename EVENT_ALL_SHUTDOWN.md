##EVENT_ALL_SHUTDOWN##
###Expects `none`###

This event can be thrown by any Code Pack or the engine at any time.  
It is meant to be used to signal the Engine to shutdown or to signal Code Packs and the App that the Engine must shutdown.

Expect this event to require an argument in the future which describes the shutdown reason.
