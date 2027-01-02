---
article: LuaJIT syntax
authors: catinsurance
blurb: Learn how to use syntax exclusive to LuaJIT.
comments: true
tags:
    - Tutorial
    - Beginner friendly
    - Repentance+
    - REPENTOGON
    - Lua
---

{% include-markdown "hidden/repentogon_notice.md" start="<!-- start -->" end="<!-- end -->" %}

## Introduction

Version 2.0.0 of REPENTOGON rewrote the modding API from scratch to use LuaJIT.

LuaJIT implements Lua version 5.1 with some backported 5.2 and 5.3 features, and compiles Lua code into machine code at runtime. The benefit of this is that all mods will run significantly faster, with no changes needed for existing mods.

LuaJIT also extends Lua's syntax. This article will go over the syntax changes in regards to modding The Binding of Isaac with REPENTOGON.

For more generalized documentation, see [this comment](https://github.com/LuaJIT/LuaJIT/issues/1475#issuecomment-4769582883) on the issue for syntax extensions in the LuaJIT repository, which this article is heavily based on. For a full outline of LuaJIT language changes and extensions, [see here](https://luajit.org/extensions.html).

???+ warning "Modified LuaJIT"
	REPENTOGON is running a modified version of LuaJIT 2.1 with some specific changes. This includes backported syntax from Lua 5.3, such as the floor division `//` operator, but excludes backported syntax from versions of Lua that mods couldn't use before anyway, such as a named variable argument parameter `...example`.

???+ warning "Code snippet highlighting"
	This article currently does not have proper highlighting in the code snippets for the extended syntax. This will be added later.

## Compound assignment operators

Compound assignments allow you to combine a variable assignment with a binary operator. This means that you can perform arithmetic, bitwise, and string concatenation operations while setting the variable you're operating on.

If adding to a variable, instead of writing the expression like this:
```lua
local example = 1
example = example + 3
print(example) -- Prints 4
```

You can instead write it like this:
```lua
local example = 1
example += 3
print(example) -- Also prints 4
```

Below is an table denoting every compound assignment operator in REPENTOGON's version of LuaJIT.

???+ info "Compound assignment operators"
	|Operator|Purpose|Longform equivalent|
	|:--|:--|:--|
	| a += b | Addition | a = a + b |
	| a -= b | Subtraction | a = a - b |
	| a *= b | Multiplication | a = a * b |
	| a /= b | Division | a = a / b |
	| a %= b | Modulo | a = a % b |
	| a &= b | Bitwise and | a = a & b |
	| a \|= b | Bitwise or | a = a \| b |
	| a ~= b | Bitwise exclusive or | a = a ~ b |
	| a <<= b | Left shift | a = a << b |
	| a >>= b | Right shift | a = a >> b |
	| a ~>>= b | Arithmetic right shift | a = a >> b |
	| a ..= b | String concatenation | a = a .. b |

Notes:

- **There is still no ++ or -- operator.** You can instead write `a += 1` or `a -= 1`.
- Despite a floor division operator existing in REPENTOGON's LuaJIT, **there is no floor division compound operator.** You can instead write `a = a // b`.
- **The `~=` operator can still be used as to check inequality in expressions.**
	- `if a ~= b then` still works.
	- Defining `a` as a variable, then writing `a ~= b` on a new line will now also work.

## `continue` statement

`continue` is a statement used in loops. It skips the execution of the rest of the current iteration of the loop. `continue` is commonplace in many other programming languages.

This can be used similarly to `break`, but will not stop the loop entirely, instead proceeding to the next iteration.

```lua
local a = 0
local b = 0
for i = 1, 10 do
	a += 1

	if i > 5 then
		continue
	end

	b += 1
end

print(a) -- Prints 10
print(b) -- Prints 5
```

Despite being a keyword, `continue` can still be used as a variable name. This is for the purpose of backwards compatibility. Using `continue` as a variable name should be avoided for better code readability.

## Ternary condition operator

The ternary operator takes 3 operands:

- A conditional statement, followed by a `?`.
- An expression to execute if the condition is truthy (any value other than `nil` or `false`), followed by a `:`.
- An expression to execute if the condition is falsy (`nil` or `false`).

In practice, this code snippet:

```lua
local a
if b == 0 then
	a = "B is 0!"
else
	a = "B is not 0..."
end
```

Can instead be written in one line as:

```lua
local a = b == 0 ? "B is 0!" : "B is not 0..."
```

While similar expressions were possible before with `and` and `or` (`a and b or c`), there was a caveat. If `b` was `false`, `c` would always be returned, even if `a` was truthy. With ternary condition operators, `b` can be returned even if it is `false`.

```lua
local a = b == 0 ? false : true -- a = false

local c = b == 0 and false or true -- c = true
```

The old pattern's behavior is usually unexpected, which is where the ternary condition operator becomes useful.

## `const` declaration

Like `local`, `const` defines a variable within the current scope. `const` variables are constant, meaning they cannot be reassigned. They are defined exactly like `local` variables.

The following example defines many different constant variables:

```lua
const MY_CONSTANT = 100

const function a(b)
	print(b)
end

a(1) -- This prints 1

const myTable = {
	c = 0
}

print(myTable.c) -- Prints 0
```

Placing this code snippet underneath the above example will throw many errors, as constant variables cannot be reassigned:

```lua
MY_CONSTANT = 2 -- Errors!

myTable.c = 2 -- This works, as you are not changing the variable `myTable`, instead only editing the table that the variable contains.
myTable = nil -- This WILL error, however.

a(1) -- This still prints 1
a = nil -- Errors!
```

Notes:

- Defining constants does not substantially improve your Lua code's performance, and are defined mostly for readability.
- Despite being a keyword, `const` can still be used as a variable name. This is for the purpose of backwards compatibility. Using `const` as a variable name should be avoided for better code readability.
- While it's common practice to define constants in SHOUTING_SNAKE_CASE, this is not an enforced restriction, so any variable name is okay.

## Customary operators

Some Lua operators can now be written in a more customary syntax shared by other coding languages.

???+ info "Customary operators"
	|Customary operator|Classic syntax|Example|Purpose|
		|:--|:--|:--|:--|
		| ! | not | if !a then | Logical negation |
		| && | and | if a && b then | Conjunction |
		| \|\| | or | if a \|\| b then | Disjunction |
		| != | ~= | if a != b then | Unequal comparison |

These operations are used exactly like the classic operations.

There is no performance benefit to using these over the classic syntax. Just use what is personally preferred.

## Safe navigation operator

The safe navigation operator `?.` performs conditional evaluation for indexing or calls. So, `?.` checks that what is on its left side is not `nil` before continuing, otherwise stopping and never indexing or calling with the right side.

This allows you to call or index a class or table in a concise manner, without needing to check if the index is `nil` first.

```lua

-- The below example sets b to nil.
local a = {}

local b = a.c?.d
print(b) -- Prints nil


-- The below example sets b to "Hi!".
local a = {
	c = {
		d = "Hi!"
	}
}

local b = a.c?.d
print(b) -- Prints "Hi!"
```

The base Lua version of this syntax might look something like this:

```lua
local a = {}

local b
if a.c then
	b = a.c.d
end
```

For method calls, the safe navigation operator syntax will look something like this:

```lua
-- Assume we have an "entity" variable, but we don't know if it's casted to an EntityNPC or not.
-- This will only print if the entity has the IsChampion method (meaning it must be an EntityNPC).
-- Then, it will only print if IsChampion is true.
-- Notice how the safe navigation operator is put before the "()" rather than the ":".
if entity:IsChampion?.() then
	print("This entity is a champion!")
end
```

This also works for non-method functions.

```lua
local a = {
	b = {
		c = function (str)
			print(str)
		end,
	}
}

-- Prints "Hi!" only if "c" exists
a.b.c?.("Hi!") -- Prints "Hi!"

```

`?.` can be used in all places that `.` can be used.

???+ info "Safe navigation operator valid uses with unique behavior"
	The following is a table showing all places that the `?.` operator can be put in that have unique behavior.

	|Safe navigation|Original expression|Purpose|
	|:--|:--|:--|
	| a?.(...) | if a then a(...) end | Calls a function IF `a` exists. |
	| a?."..." | if a then a"..." end | Calls a function with a string argument IF `a` exists. |
	| a?.{...} | if a then a{...} end | Calls a function with a table argument IF `a` exists.  |
	| a?.:method(...) | if a then a:method(...) end | Calls a method IF `a` exists. |
	| a:method?.(...) | if a.method then a:method(...) end | Calls a function IF `method` exists. |
	| a?.:method?.(...) | if a and a.method then a:method(...) end | Calls a function IF **both** exist. |


## Nil coalescing operator

The nil coalescing operator `a ?? b` evalutes and retuns `b`, but only if `a` is `nil`.

This can be used to provide default values when defining variables.

```lua
local function a(str)
	str = str ?? "Hello!"
	print(str)
end

a("Goodbye!") -- Prints "Goodbye!"
a() -- Prints "Hello!
```

While similar expressions were possible before with `or` (`a or b`), `b` was also returned if `a` was `false`. This can be undesirable in certain situations, such as when having a default value for a function argument.

## Short function expression

Short functions (also known as lambda expressions) are a more concise way to declare an anonymous function (a function defined without a name).

The function parameters go between two pipe symbols, and are followed by an arrow (`->`) which is what the function will return. The pipe symbols can also be omitted when there's only one argument.

```lua

local func = |a, b| -> a + b
print(func(0, 2)) -- Prints 2

local otherFunc = a -> a + 2
print(otherFunc(0)) -- Also prints 2

```

Short functions will only return a single result, unlike normal functions which may return multiple results separated by a comma.

This syntax is for convenience and designed with singular, short expressions in mind. If you want to write anything complex, or anything that wouldn't fit in one line in a readable manner, consider defining functions normally instead.

## Underscores in numbers

Underscores defined within a number are now ignored. This may improve code readability in certain contexts.

```lua

local myBigInt = 1_540_220 -- Equivalent to just typing 1540220
local myBigNumber = 1_540.2_20 -- Equivalent to 1540.220

```

Note that `tonumber()` **will not** accept numbers with underscores. Concatenating a string with a number, or converting a number to a string with `tostring()`, will still work when given numbers defined this way.

```lua

local myBigString = "My favorite number is: " .. 1_540_220
print(myBigString) -- Prints "My favorite number is: 1540220"

print(tostring(1_540_220)) -- Prints 1540220

```