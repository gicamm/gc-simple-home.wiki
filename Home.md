Gc-simple-home (GCSH) implements a pretty REST server for the Comelit ecosystem (Simple Home,Vedo and VIP).


## Configuration
The configuration file (**conf/configuration.json**) includes all system parameters (such as Comelit Serial Bridge address, module addresses, custom commands and so on).
The configuration can change at runtime (system will re-load it when something change).
Every env (an env can be a room, i.e. the kitchen) can be addressed with more names.
You can set many name by separating the using the **|** symbol (i.e. **kitchen|kitchen one|small kitchen**).
Below an example, inside the light section, for correctly set light's parameters for the kitchen.

`"kitchen|kitchen one|small kitchen":
    "id":"3",
    "type":"env"
}`
NOTE: the id should be fetch from the serial bridge. You can use the browser and look at the URL request.