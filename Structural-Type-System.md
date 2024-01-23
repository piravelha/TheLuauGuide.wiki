Luau's Type System is structural instead of nominal, which means that the Type Checker analyzes the structure of objects to compare them, instead of the name of the object types.

```lua
type A = {x: number, y: number, z: number?}
type B = {x: number, y: number, z: number}

local a1: A = {x = 1, y = 2} --[[ ok ]]
local b1: B = {x = 1, y = 2, z = 3} --[[ ok ]]

local a2: A = b1 --[[ ok ]]
local b2: B = a1 --[[ not ok ]]
```
> Example from the [Luau Type Checking](https://luau-lang.org/typecheck) page