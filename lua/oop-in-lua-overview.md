# Objects in Lua

Lua has no built-in classes, but tables and metatables let you build any object model you like. Here are the most common approaches, from simplest to most featureful (all work in Lua 5.1 to 5.4).

## 1. Plain table and constructor function

The simplest approach: every instance carries its own copy of the functions.

```lua
local function newCounter(start)
  local self = { value = start or 0 }
  function self.inc() self.value = self.value + 1 end
  function self.get() return self.value end
  return self
end

local c = newCounter(10)
c.inc()
print(c.get())  --> 11
```

Easy, but each object duplicates its methods in memory.

## 2. Closures for private state

Locals captured by closures can't be reached from outside, which gives true encapsulation.

```lua
local function newAccount(balance)
  local self = {}   -- balance is private
  function self.deposit(n) balance = balance + n end
  function self.balance() return balance end
  return self
end

local a = newAccount(100)
a.deposit(50)
print(a.balance())  --> 150
print(a.balance_)   --> nil, no access to the private variable
```

## 3. Metatable and `__index` (the standard idiom)

Methods live once in the class table, and instances look them up through `__index`.

```lua
local Animal = {}
Animal.__index = Animal

function Animal.new(name, sound)
  local self = setmetatable({}, Animal)
  self.name  = name
  self.sound = sound
  return self
end

function Animal:speak()           -- colon = implicit `self`
  print(self.name .. " says " .. self.sound)
end

local dog = Animal.new("Rex", "woof")
dog:speak()  --> Rex says woof
```

`obj:method(x)` is just sugar for `obj.method(obj, x)`.

## 4. Calling the class directly (`Class(...)`)

A `__call` metamethod on the class makes construction look like in other languages.

```lua
local Point = {}
Point.__index = Point

setmetatable(Point, {
  __call = function(cls, x, y)
    return setmetatable({ x = x or 0, y = y or 0 }, cls)
  end
})

function Point:length()
  return math.sqrt(self.x^2 + self.y^2)
end

local p = Point(3, 4)
print(p:length())  --> 5.0
```

## 5. Operator overloading and `__tostring`

```lua
local Vec = {}
Vec.__index = Vec

function Vec.new(x, y) return setmetatable({ x = x, y = y }, Vec) end

Vec.__add      = function(a, b) return Vec.new(a.x + b.x, a.y + b.y) end
Vec.__eq       = function(a, b) return a.x == b.x and a.y == b.y end
Vec.__tostring = function(v) return "(" .. v.x .. ", " .. v.y .. ")" end

local v = Vec.new(1, 2) + Vec.new(3, 4)
print(v)                              --> (4, 6)
print(v == Vec.new(4, 6))             --> true
```

Other useful metamethods: `__lt`, `__le`, `__len`, `__concat`, `__newindex`, and `__close` (5.4).

## 6. Inheritance

A reusable `class` helper keeps the boilerplate in one place.

```lua
local function class(parent)
  local cls = {}
  cls.__index = cls
  if parent then setmetatable(cls, { __index = parent }) end

  cls.new = function(...)
    local obj = setmetatable({}, cls)
    if obj.init then obj:init(...) end
    return obj
  end
  return cls
end

-- base class
local Animal = class()
function Animal:init(name) self.name = name end
function Animal:speak() print(self.name .. " makes a sound") end

-- derived class
local Dog = class(Animal)
function Dog:init(name, breed)
  Animal.init(self, name)         -- call the parent constructor
  self.breed = breed
end
function Dog:speak()              -- override
  print(self.name .. " (" .. self.breed .. ") barks")
end
function Dog:fetch() print(self.name .. " fetches!") end

local d = Dog.new("Rex", "beagle")
d:speak()   --> Rex (beagle) barks
d:fetch()   --> Rex fetches!
Animal.speak(d)  --> Rex makes a sound  (explicit parent call)
```

Lookup chain: `d` → `Dog` → `Animal`.

## 7. Prototype-based objects (like JavaScript)

There are no classes at all, only objects that delegate to other objects.

```lua
local Base = { greeting = "Hello" }
function Base:greet() print(self.greeting .. ", " .. self.name) end

local function clone(proto, props)
  props = props or {}
  props.__index = props       -- not needed if proto has its own __index
  return setmetatable(props, { __index = proto })
end

local alice = clone(Base, { name = "Alice" })
local bob   = clone(alice, { name = "Bob", greeting = "Hi" })

alice:greet()  --> Hello, Alice
bob:greet()    --> Hi, Bob
```

## 8. Multiple inheritance (mixins)

`__index` can be a function that searches several parents.

```lua
local function createClass(...)
  local parents = { ... }
  local cls = {}
  setmetatable(cls, {
    __index = function(_, key)
      for _, p in ipairs(parents) do
        local v = p[key]
        if v ~= nil then return v end
      end
    end
  })
  cls.__index = cls
  function cls.new(o) return setmetatable(o or {}, cls) end
  return cls
end

local Walker = { walk = function(self) print(self.name .. " walks") end }
local Swimmer = { swim = function(self) print(self.name .. " swims") end }

local Duck = createClass(Walker, Swimmer)
local d = Duck.new({ name = "Donald" })
d:walk()  --> Donald walks
d:swim()  --> Donald swims
```

## Which one to use?

| Need                         | Approach |
| ---------------------------- | -------- |
| Quick data holder            | #1       |
| True private state           | #2       |
| General-purpose OOP          | #3 or #4 |
| Class hierarchy              | #6       |
| Flexible, dynamic delegation | #7       |
| Combining behaviours         | #8       |

**Common pitfalls:**

- Using `.` instead of `:` when calling methods (`obj.speak()` passes no `self`).
- Forgetting `Class.__index = Class`, so method lookups silently return `nil`.
- Putting mutable tables (like `items = {}`) in the _class_ instead of in `init`, which makes all instances share them.

