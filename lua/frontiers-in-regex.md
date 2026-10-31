# Frontiers in Lua string patterns

**Problem:**

```lua
local function ids(l)
    local found = {}
    for id in string.gmatch(l, "%f[%w]B%d%d%-%d%d%d%d%d%f[%W]") do
        -- equivalent to table.insert(found, id)
        found[#found + 1] = id
    end
    return found
end

local line = "B26-01432, B26-01433;B26-01440 and B25-00017 (not B2-1)"
local result = ids(line)

print(#result, result[1], result[4])
-- output is 4  B26-01432   B25-00017
```

A frontier `%f[set]` is a zero-width check on a position between two characters. It consumes nothing, so it never appears in the match. It succeeds at a position where:

1. the character **before** it is **not** in the set, and
2. the character **after** it **is** in the set.

At the very start and end of the string, Lua treats the missing character as `"\0"`.

**The two frontiers in the pattern**

- `%f[%w]` at the front: the previous character is not alphanumeric and the next one is. This is the start of an alphanumeric run, so it fails in `XB26-01432`, where the `B` is preceded by `X`.
- `%f[%W]` at the end (`%W` is the complement of `%w`, meaning any non-alphanumeric): the previous character is alphanumeric and the next one is not, or the string ends. This is the end of an alphanumeric run, so it fails when more digits follow.

**Demonstration**

```lua
local plain  = "B%d%d%-%d%d%d%d%d"
local framed = "%f[%w]B%d%d%-%d%d%d%d%d%f[%W]"

print(("B26-0143299"):match(plain))   -- B26-01432
print(("B26-0143299"):match(framed))  -- nil
print(("B26-01432,"):match(framed))   -- B26-01432
print(("B26-01432"):match(framed))    -- B26-01432
```

The second line is `nil` because after the fifth digit comes `9`, which is in `%w`, so the closing frontier fails. The last line still matches because the end of the string counts as `"\0"`, and `"\0"` is in `%W`.

**Two details**

- The hyphen inside the ID doesn’t interfere, because frontiers are checked only at the two positions where you put them.
- `_` is not in `%w`, so `B26-01432_HE.svs` still matches, which is handy for scan file names.

The set after `%f` must be written in brackets, so `%f%w` is an error.
