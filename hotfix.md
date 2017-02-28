### 热更新方法
* 服务test.lua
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
* 模块testReload.lua
```Lua
local my = {}
local skynet = require "skynet"
function my.test()
	skynet.error("old modle")
end
return my
```
* 更新testReload模块中test函数的补丁文件hostfixPatch.lua
```Lua
local skynet = require "skynet"

local reload = package.loaded["testReload"]
reload.test = function ()
	skynet.error("reload success")
end
```
* 更新命令
```Bash
interface$ rlwrap nc 127.0.0.1 18007 #连接sknyet调试控制台
```