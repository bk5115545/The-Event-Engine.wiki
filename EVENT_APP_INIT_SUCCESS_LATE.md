##EVENT_APP_INIT_SUCCESS_LATE##
###Expects `std::shared_ptr<App>`###

This event is meant to be the signal to other Code Packs that the App has successfully initialized and that Code Packs dependent on the App can begin initialization.
This event is meant to be used to reterieve a pointer to the App to aid in Code Pack initialization.

Code Packs should avoid storing this pointer, not because it might change but because doing so usually leads to non-event-based programming and tight coupling with the specific App.
