Gc-simple-home (GCSH) implements a pretty REST server for the Comelit ecosystem (Simple Home,Vedo and VIP).


## Configuration
The configuration file (**conf/configuration.json**) includes all system parameters (such as Comelit Serial Bridge address, module addresses, custom commands and so on).
The configuration can change at runtime (system will load it when some change happens).
Every env (an env can be a room, i.e. kitchen) can be addressed with more names.
You can set many name by separating the using the **|** symbol (i.e. **kitchen|kitchen one|small kitchen**).

`"kitchen|kitchen one|small kitchen":{&nbsp;
    "id":"3",  
    "type":"env"  
}`  
NOTE: the id should be fetch from the serial bridge. You can use the browser and look at the URL request.