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
* 更新模块流程
```Bash
interface$ rlwrap nc 127.0.0.1 18007         #连接sknyet调试控制台
Welcome to skynet console                    #连接成功信息
list                                         #输入list显示服务列表
:00000004	snlua cdummy
:00000006	snlua datacenterd
:00000007	snlua service_mgr
:00000008	snlua test_main
:00000009	snlua clusterd
:0000000a	snlua gate
:0000000b	snlua sgoly_log
:0000000c	snlua protoloader
:0000000d	snlua console
:0000000e	snlua debug_console 18007
:0000000f	snlua test                   #test服务地址
OK
inject :0000000f ../lualib/hotfixPatch.lua       #打补丁
call :0000000f "TEST"                        #测试更新是否成功
```
* 更新服务中的RPC函数TEST的hotfixPatch.lua
```Lua
local skynet = require "skynet"
local CMD = _P.lua.CMD  
CMD.TEST = function()
	skynet.error(1234)  
	return  "789" 
end 
```
* 更新RPC函数流程
```Bash
interface$ rlwrap nc 127.0.0.1 18007         #连接sknyet调试控制台
Welcome to skynet console                    #连接成功信息
list                                         #输入list显示服务列表
:00000004	snlua cdummy
:00000006	snlua datacenterd
:00000007	snlua service_mgr
:00000008	snlua test_main
:00000009	snlua clusterd
:0000000a	snlua gate
:0000000b	snlua sgoly_log
:0000000c	snlua protoloader
:0000000d	snlua console
:0000000e	snlua debug_console 18007
:0000000f	snlua test                   #test服务地址
OK
inject :0000000f ../lualib/hotfixPatch.lua       #打补丁
call :0000000f "TEST"                        #测试更新是否成功
```
* 注意  
打完补丁后记得根据补丁中的修改地方更新源码