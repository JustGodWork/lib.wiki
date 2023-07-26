---

# Class

---

# Class.GetMetatable


```lua
function Class.GetMetatable(var: any)
  -> table|nil
```


---

# Class.GetName


```lua
function Class.GetName(var: any)
  -> string|nil
```


---

# Class.HasMetatable


```lua
function Class.HasMetatable(var: any)
  -> boolean
```


---

# Class.IsInstance


```lua
function Class.IsInstance(var: any)
  -> boolean
```


---

# Class.IsInstanceOf


```lua
function Class.IsInstanceOf(var: any, class: string|BaseObject)
  -> boolean
```


---

# Class.IsSingleton


```lua
function Class.IsSingleton(var: any)
  -> boolean
```


---

# Class.IsValid


```lua
function Class.IsValid(var: any)
  -> boolean
```


---

# Class.extends

```lua
function Class.extends(name: string, fromClass: BaseObject | string, callback?: fun(class: BaseObject))
  -> BaseObject
```

---

# Class.new


```lua
function Class.new(name: string, callback?: fun(class: BaseObject))
  -> BaseObject
```

---

# Class.require

```lua
function Class.require(name: string)
  -> BaseObject
```

---

# Class.singleton

```lua
function Class.singleton(name: string, callback?: fun(class: BaseObject))
  -> BaseObject
```

---

# Class.singleton_extends

```lua
function Class.singleton_extends(name: string, fromClass: BaseObject | string, callback?: fun(class: BaseObject))
  -> BaseObject
```


---

# Class.singleton_require

```lua
function Class.singleton_require(name: string)
  -> BaseObject
```

---