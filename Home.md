# console:
- lua_runstring \<lua\> // runs string inside \<lua\>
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