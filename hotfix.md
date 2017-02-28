### 热更新方法
* skynet服务源代码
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
* 引用模块testReload源码
```Lua
local my = {}
local skynet = require "skynet"
function my.test()
	skynet.error("old modle")
end
return my
```