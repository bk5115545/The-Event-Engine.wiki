##EVENT_APP_READY##
###Expects `std::shared_ptr<App>`###

This event must be thrown by a Code Pack with a shared pointer to the App instance.  This event informs the engine that the App is ready to begin processing.
Any Code Pack can subscribe to this event to reterieve a pointer to the App however the need to do so usually is a sign of non-event-based programming.
All Code Packs subscribed to this event should look at using `EVENT_APP_INIT_SUCCESS_LATE` to guarantee that the Code Pack's initialization is completed before the call to `App::Run.`

