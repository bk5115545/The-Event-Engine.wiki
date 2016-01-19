##EVENT_INITIAL_HOOK##
###Expects `none`###

This event is thrown after `Dispatcher::GetInstance` but very early in the engine initialization chain.
This event is meant to be the hook for Code Packs to load very early.
This event is thrown by `int main` and should not be rethrown by an Code Packs.
