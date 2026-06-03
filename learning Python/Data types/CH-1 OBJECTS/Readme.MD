# Python Chapter 1 — Objects, Mutable & Immutable (Beginner Notes)

# Introduction

In Python, almost everything is an **object**.

Examples:

* integers
* strings
* lists
* sets
* dictionaries

All of these are objects in Python.

To deeply understand Python, we need to understand these concepts:

1. Object
2. Identity
3. Type
4. Value
5. Mutable
6. Immutable
7. Reference

---

# 1. What is an Object?

An object is the actual data stored in memory.

Example:

```python
x = 10
```

Here:

* `10` is an object
* `x` is a variable/reference

In Python:

* variables point to objects
* variables themselves do not directly store values

---

# 2. Every Object Has 3 Important Parts

Every object in Python has:

## (A) Identity

## (B) Type

## (C) Value

---

# 2.1 Identity

Identity is the unique memory address of an object.

Python uses the `id()` function to get the identity of an object.

Example:

```python
x = 10
print(id(x))
```

Output:

```python
4378075360
```

Every object has a unique identity.

---

# 2.2 Type

Type tells us the category of the object.

Examples:

* int
* float
* string
* list
* set

Example:

```python
x = 10
print(type(x))
```

Output:

```python
<class 'int'>
```

---

# 2.3 Value

Value is the actual data stored inside the object.

Example:

```python
x = 10
```

Value = `10`

---

# 3. Variables and References

In Python, variables do not directly store values.

Variables only reference objects.

Example:

```python
sugar_amount = 2
```

Visualization:

```text
sugar_amount -----> 2
```

Here:

* `2` is the object
* `sugar_amount` is the reference to that object

---

# 4. Immutable Objects

Immutable objects cannot be changed after creation.

If we change the value:

* the old object is not modified
* a new object is created

Examples:

* int
* float
* string
* tuple

---

## Integer Example

```python
sugar_amount = 2
print(id(sugar_amount))

sugar_amount = 12
print(id(sugar_amount))
```

Here:

* `2` and `12` are different objects
* therefore their IDs are different

Visualization:

```text
sugar_amount -----> 2

sugar_amount -----> 12
```

The reference changed, but the original object was not modified.

---

# 5. Mutable Objects

Mutable objects can be changed after creation.

The object remains the same, but its contents can be modified.

Examples:

* list
* set
* dictionary

---

# Set Example

```python
spice_mix = set()

print(id(spice_mix))

spice_mix.add("Ginger")
spice_mix.add("cardamom")
spice_mix.add("lemon")

print(id(spice_mix))
```

Here:

* the same set object is modified
* the ID remains the same

Visualization:

```text
spice_mix -----> set()

spice_mix -----> {"Ginger"}

spice_mix -----> {"Ginger", "cardamom"}

spice_mix -----> {"Ginger", "cardamom", "lemon"}
```

The same object is being updated.

---

# 6. Mutable vs Immutable

| Feature              | Mutable | Immutable |
| -------------------- | ------- | --------- |
| Change possible?     | Yes     | No        |
| Same object remains? | Yes     | No        |
| New object created?  | No      | Yes       |
| Same ID remains?     | Yes     | No        |

---

# 7. Common Data Types

| Data Type  | Mutable? |
| ---------- | -------- |
| int        | No       |
| float      | No       |
| string     | No       |
| tuple      | No       |
| list       | Yes      |
| set        | Yes      |
| dictionary | Yes      |

---

# 8. Important Functions

## `id()`

Returns the identity (memory address) of an object.

Example:

```python
x = 10
print(id(x))
```

---

## `type()`

Returns the type of an object.

Example:

```python
x = 10
print(type(x))
```

---

# 9. Important Notes About Sets

## Empty Set

Wrong:

```python
{}
```

This creates an empty dictionary.

Correct:

```python
set()
```

---

## Adding Values

```python
spice_mix.add("Ginger")
```

The `.add()` method adds a value to the set.

---

# 10. Real-Life Analogy

## Immutable = Paper

Once something is written on paper, you usually create a new paper instead of modifying the old one.

---

## Mutable = Whiteboard

You can erase and modify the same whiteboard again and again.

---

# 11. Golden Rules

## Rule 1

Everything in Python is an object.

---

## Rule 2

Variables are references to objects.

---

## Rule 3

Immutable objects create new objects after changes.

---

## Rule 4

Mutable objects modify the same object.

---

# 12. Quick Revision

## Every object has:

* Identity
* Type
* Value

---

## Immutable Types:

* int
* float
* string
* tuple

A new object is created after modification.

---

## Mutable Types:

* list
* set
* dictionary

The same object is modified.

---

# 13. Final Understanding

## Immutable Example

```python
x = 2
x = 12
```

A new object is created.

---

## Mutable Example

```python
spice_mix.add("lemon")
```

The same object is modified.

---

# Conclusion

In Python, variables are simply references to objects.

Understanding:

* objects
* references
* mutable
* immutable

is extremely important because these concepts are used everywhere in Python:

* functions
* classes
* OOP
* memory management
* data structures
* advanced Python

A strong foundation makes advanced learning much easier.
