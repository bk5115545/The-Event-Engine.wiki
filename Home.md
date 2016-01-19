Welcome to the The-Event-Engine wiki!

###In the following pages you can find several How-To's and documentation on The Event Engine's startup/shutdown process.###
###Specific events will be documented below until enough are created that warrent a seperate page.###

###Engine Thrown/Used Events###
| Event ID           | Used By           | Expected Arguments | Description |
| ------------------ | ----------------- | ------------------ | ----------- |
| EVENT_INITIAL_HOOK | int main          | none | Thrown by engine as initial hook for early-init packs |
| EVENT_APP_READY    | EngineCoreMinimal | std::shared_ptr<App> | Must be thrown by pack so that the engine knows that the App is ready |
| EVENT_APP_INIT_SUCCESS_LATE | EngineCoreMinimal | std::shared_ptr<App> | Thrown by engine for packs that must init after the App and before the App processing has started |
| EVENT_APP_RUN      | EngineCoreMinimal | none | Thrown by engine before App::Run is called |
| EVENT_ALL_SHUTDOWN | EngineCoreMinimal | none | Thrown by any pack to signal to the engine or other packs that the App needs to shutdown |

TODO(bk5115545)
I really do need indiviual pages with a nice search function for these but this is fine for now.


