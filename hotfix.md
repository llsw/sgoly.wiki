### 热更新方法
#### 1 skynet服务源代码
```Lua
local skynet = require "skynet"
local CMD = {}
local reload = require "testReload"

function CMD.TEST() 
	reload.test()
	return "TEST"
end

skynet.start(function()
	skynet.dispatch("lua", function(session, source, cmd, ...)
		local f = assert(CMD[cmd], cmd .. "not found")
		skynet.retpack(f(...))
	end)
	skynet.register(".test")
end)
```