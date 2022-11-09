# console:
- lua_runstring \<lua\> // runs string inside \<lua\>
- lua_run \<filename\> // runs lua file from JBMod/jbmod/lua/\<filename\>.lua
- lua_debugcallback \<value\> // calls callback called "test" with value \<value\>

# lua:
hook.set(string hookName, function callback) // sets a hook for hookName. currently doesn't support multiple hooks

## standard lib imports:
<https://www.lua.org/manual/5.4/manual.html#6>
- base

  TODO: remove dangerous functions like dofile
- string
- table
- math

## hooks:
TODO for some hooks: pass classes to callbacks
- LevelInit(string MapName)
- GameFrame(boolean simulating)
- LevelShutdown
- ClientActive
- ClientDisconnect
- ClientCommand(string cmd)

## interfaces:
### ServerTools
- BaseEntity CreateEntityByName(String name) // creates an entity by name. for example physics_prop
- DispatchSpawn(BaseEntity entity) // spawns an entity.

## types:
**TODO: USING CUSTOM TYPES AFTER THEIR DELITION WILL CRASH YOUR GAME OR LEAD TO UNDEFINED BEHAVIOUR**
### BaseEntity
- KeyValue(string key, string value) 

  sets different values. see:
  - https://github.com/ValveSoftware/source-sdk-2013/blob/0d8dceea4310fde5706b3ce1c70609d72a38efdf/sp/src/game/server/props.cpp#L5927-L5944
  - https://github.com/ValveSoftware/source-sdk-2013/blob/0d8dceea4310fde5706b3ce1c70609d72a38efdf/sp/src/game/shared/baseentity_shared.cpp#L330-L445

  there's most likely more. i didn't bother searching
- Precache() // dunno
- Activate() // don't know either. see the first link in KeyValue

## examples:
create a bunch of cabinets in the middle of the map
```lua
for i=1572,1672,5 do
	local w = ServerTools.CreateEntityByName('physics_prop')
	w:KeyValue('origin', tostring(i)..' -7880 290')
	w:KeyValue('model', 'models/props_wasteland/controlroom_filecabinet001a.mdl')
	w:Precache()
	ServerTools.DispatchSpawn(w)
	w:Activate()
end
```