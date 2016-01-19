##EVENT_APP_RUN##
###Expects `none`###

This event is spawned by the engine before every call of `App::Run` in `EngineCoreMinimal::main_loop`.  
Specifically, `Dispatcher::Pump` and `Dispatcher::NonSerialProcess` will complete before `App::Run` is called.

This event is meant to be a consistent hook for Code Packs.
If your App doesn't return from the call to `App::Run`, make sure to spawn `EVENT_APP_RUN` regurarly so that Code Packs function correctly.

