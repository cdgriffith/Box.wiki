# Box 8.0.1

Box 8.0.1 changes how `update()` stores values, and with it the `|` and `|=` operators, which
use `update()`. Before 8.0.1, `update()` skipped the rules that `box[key] = value` and the
`Box(...)` constructor follow. It now follows them too. Code that relied on the old behavior may
end up with different data, or an error, after upgrading.

## `update()` treats dotted keys as paths with `box_dots`

With `box_dots=True`, a key with a `.` in it is now a path in `update()`, the same as in
`box['a.b'] = 1` and `Box({'a.b': 1}, box_dots=True)`. Every earlier version (6.x, 7.x and
8.0.0) stored the key exactly as written instead. See [[Types of Boxes|Types-of-Boxes#box-dots]].

Now:

```
my_box = Box({'a': {'x': 1}}, box_dots=True)
my_box.update({'a.b': 2})
print(my_box)
# {'a': {'x': 1, 'b': 2}}

Box(box_dots=True).update({'a.b': 1})
# box.exceptions.BoxKeyError: "'<class 'box.box.Box'>' object has no attribute a"
```

Previously:

```
my_box = Box({'a': {'x': 1}}, box_dots=True)
my_box.update({'a.b': 2})
print(my_box)
# {'a': {'x': 1}, 'a.b': 2}

Box(box_dots=True).update({'a.b': 1})
# {'a.b': 1}
```

Looking up `my_box['a.b']` gives `2` in both versions, but `to_dict()`, `to_json()`,
`to_yaml()` and iterating over the keys show the new structure.

To get the old behavior back:

* Turn on `default_box=True` to create missing parents instead of raising an error.
* Use `box_dots_exclude` for keys that should keep their dots, such as IP addresses or
  version numbers.
* Turn off `box_dots` if you need literal dotted keys everywhere.

## `update()` applies `box_recast`, `camel_killer_box` and `box_duplicates`

`update()` now converts values and keys just like assignment does.

`box_recast` converts updated values, and raises `BoxValueError` when a value cannot be
converted:

```
my_box = Box(box_recast={'batch_size': int})
my_box.update(batch_size='12')
print(repr(my_box.batch_size))
# 12, previously '12'

my_box.update(batch_size='twelve')
# box.exceptions.BoxValueError: Cannot convert twelve to <class 'int'>
# previously stored 'twelve'
```

`camel_killer_box` converts updated keys, so an update replaces the existing snake_case key
instead of adding a second key:

```
my_box = Box({'time_out': 1}, camel_killer_box=True)
my_box.update(TimeOut=2)
print(my_box)
# {'time_out': 2}, previously {'time_out': 1, 'TimeOut': 2}
```

`box_duplicates="error"` raises `BoxError`, and `box_duplicates="warn"` warns, when an
updated key collides with an existing key on attribute access, such as `a_b` and `a-b`.

Box subclasses that override `__setitem__` now have it called for every key passed to
`update()`, `|` and `|=`.

# Box 8

## Default boxes no longer store keys on lookup

`default_box_create_on_get` now defaults to `False`. Looking up a missing key returns the
default without adding it to the box, so attribute probing from IPython, Spyder or `hasattr`
no longer fills your box with keys like `size`. Assigning through missing keys still creates
them. See [[Types of Boxes|Types-of-Boxes#default-box]].

Now:

```
my_box = Box(default_box=True)
my_box.a.b
print(my_box)
# {}

my_box.a.b = 1
print(my_box)
# {'a': {'b': 1}}
```

Previously:

```
my_box = Box(default_box=True)
my_box.a.b
print(my_box)
# {'a': {'b': {}}}
```

Changing a default value in place is no longer kept, because the value was never stored:

```
tags_box = Box(default_box=True, default_box_attr=[])
tags_box.tags.append('new')
print(tags_box)
# {}, previously {'tags': ['new']}
```

Pass `default_box_create_on_get=True` to get the old behavior back.

## YAML comments are kept

`from_yaml` now keeps the comments of the document and `to_yaml` writes them back (with
ruamel.yaml's default round trip mode). If you relied on comments being dropped, dump with
`ruamel_typ="safe"`, or remove them with `del_comment`. `get_comment`, `set_comment` and
`del_comment` are new protected names, so keys with those names only work with item access.
See [[Comments]].

## YAML keys are written in insertion order

`to_yaml` now keeps insertion order with PyYAML and with the ruamel `safe` / `unsafe` dumpers,
which used to sort keys alphabetically. The default ruamel dumper already kept the order.
Pass `sort_keys=True` to sort them. See [[Converters|Converters#yaml]].

## ConfigBox keys are case-insensitive and the latest write wins

`ConfigBox` string keys are now case-insensitive for every kind of access, not only
attribute lookups, and a `ConfigBox` no longer holds two keys that differ only by
case. When two keys collide, the latest write wins: its value and its spelling are
kept. See [[ConfigBox]] for the details.

Now:

```
ConfigBox({'Foo': 1, 'foo': 2})
# ConfigBox({'foo': 2})

ConfigBox({'HOST': 'localhost'})['host']
# 'localhost'
```

Previously:

```
ConfigBox({'Foo': 1, 'foo': 2})
# ConfigBox({'Foo': 1, 'foo': 2})

ConfigBox({'HOST': 'localhost'})['host']
# box.exceptions.BoxKeyError: "'host'"
```

If you need to keep keys that differ only by case, use a regular `Box`.

## `popitem()` removes the most recently inserted item

`Box.popitem()` now works like `dict.popitem()` and removes the last inserted item.
Previously it removed the first one.

```
Box(a=1, b=2).popitem()
# ('b', 2), previously ('a', 1)
```

## `merge_update` rejects unknown `box_merge_lists` values

An unrecognized `box_merge_lists` value now raises `BoxValueError`. Previously a
typo silently replaced the list. The accepted values are `None`, `"extend"`,
`"unique"` and the new `"merge"`.

## Copies keep the subclass

`Box.copy()`, `copy.copy()` and `copy.deepcopy()` now return the same class as the
original. Previously a subclass of `Box`, `ConfigBox`, `SBox` or `DDBox` came back as
a plain `Box`, `ConfigBox` or `SBox`.

## Box options are keyword arguments only

Box options such as `default_box` are no longer named parameters of `Box.__new__` and
`Box.__init__`, they are read from the keyword arguments. Calling Box works the same, but
`inspect.signature(Box)` no longer lists them (the type stubs still do). This is what makes
[[_box_defaults|Subclassing-Box#changing-the-default-options]] possible.

`DDBox` options can now be overridden, for example `DDBox(default_box=False)`. Before Box 8
`box_dots` and `default_box` were always forced on.

## Python 3.11 or newer is required

Python 3.10 has reached end of life and is no longer supported.

## Building from source

Package metadata moved to `pyproject.toml`. Installing from the source distribution
needs `setuptools>=77`, and building the Cython version from source needs
`--no-build-isolation` with Cython 3.3 or newer installed. Wheels from PyPI are
not affected.

# Box 7.1

## Removed support for lists that had circular references of themselves

Due to https://github.com/cdgriffith/Box/issues/251

# Box 7 

## box dots now treats any key with `.` in it as if it should be split

That means if you provide `my_box['a.b.c'] = 3` to a new default box, it will split it down into sub boxes! 

```
my_box = Box(box_dots=True, default_box=True)
my_box['a.b.c']
# Box({'a': {'b': {'c': {}}}})
```

However this now means trying to set it without `default_box` also true will result in an error: 

```
my_box = Box(box_dots=True)
my_box['a.b.c'] = 3 

# box.exceptions.BoxKeyError: ''Box' object has no attribute a'
```


## tomli and tomli_w are installed by default with `all` setup extra instead of `toml` 

`pip install python-box[all]` is now equivlenet to `pip install python-box["ruamel.yaml>=0.17", "tomli; python_version < '3.11'", "tomli-w", "msgpack"]` 

## Right side union (`|`) and additions (`+`) now update in order of operation

Now: 

```
my_box = Box(a=1, b=2) 

{'a': 5} | my_box == Box(a=1, b=2) 
```

Previously: 


```
my_box = Box(a=1, b=2) 

{'a': 5} | my_box == Box(a=5, b=2) 
```



## New `box_namespace` keyword argument

If you were using the key `box_namespace` before it must be changed as it will no longer work

## New protected method `getdoc` 

Doing `Box().getdoc()` or `Box()?` in iPython will return the Box docstring 

# Box 6 

## UTF-8 supported attributes

Box 6 comes with extended UTF-8 support for anything that is valid python. Which means in previous cases where characters outside the ascii latin alphabet were removed. Now they will be there. 

```
my_box = Box({"σeq": 1}) 

# 6.0 behavior
my_box.σeq

#5.x and lower - will remove the σ
my_box.eq   
```

## ruamel.yaml updates

Box 6 removed support for older `ruamel.yaml` versions, and requires 0.17 at minimum. It also uses the Round Trip loader for ruamel.yaml by default. 

This means if you get the error `ruamel.yaml.representer.RepresenterError: cannot represent an object` you need to either fix your code (as you should probably not be dumping python objects) or use `.to_yaml(ruamel_typ='unsafe')` in your code. 

## Cython optimizations

Box 6 is also now using Cython for speed ups on supported platforms. If you have any weird errors and need an easier to debug version, grab the `*-any.whl` file and manually install https://pypi.org/project/python-box/#files 


# Box 5 

Box 5.0 no longer installs all possible converter libraries, nor requires them for use (unless you are trying to run that missing transform.) To install them when box is installed, you can include them as extra requirements via `pip install -r requirements.txt`. 

```
pip install --upgrade python-box[ruamel.yaml,toml,msgpack]
```

You can install all, none, or just the one(s) you need. The options are: 

* `ruamel.yaml` 
* `PyYAML` (if `ruamel.yaml` is also detected, Box will use `ruamel.yaml` first)
* `toml`
* `msgpack`



# Box 4

Box 4.0 has brought a lot of great new features, but also some breaking changes. They are documented here to help you upgrade.

To install the latest 4.x you will need at least Python 3.6 (or current supported python 3.x version)


```
pip install --upgrade python-box>=4
```


If your application is no longer working, and need a quick fix:

```
pip install --upgrade python-box<4
```

## Additions


### Dot notation access by keys!


Enabled with `box_dots=True`.

``` python 
from box import Box
my_box = Box(a={'b': {'c': {'d': 'my_value'}}}, box_dots=True)
print(my_box['a.b.c.d'])
# 'my_value

my_box['a.b.c.d'] = 'test'
# <Box: {'a': {'b': {'c': {'d': 'test'}}}}>

del my_box['a.b.c.d']
# <Box: {'a': {'b': {'c': {}}}}>
```

This only works with keys that are string to begin with, as we don't do any automatic conversion behind the scene.

4.1 Update: This now also supports list traversal, like `my_box['my_key[0][0]']`


### Support for adding two Boxes together


```python
from box import Box
Box(a=4) + Box(a='overwritten', b=5)
# <Box: {'a': 'overwritten', 'b': 5}>
```

### Additional additions


* Added toml conversion support
* Added CSV conversion support
* Added box_from_file helper function

## Changes


### Adding merge_update as its own function, update now works like the default dictionary update


Traditional update is destructive to nested dictionaries.

```python
from box import Box
box_one = Box(inside_dict={'data': 5})
box_two = Box(inside_dict={'folly': True})
box_one.update(box_two)
repr(box_one)
# <Box: {'inside_dict': {'folly': True}}>
```

Merge update takes existing sub dictionaries into consideration

```python
    from box import Box
    box_one = Box(inside_dict={'data': 5})
    box_two = Box(inside_dict={'folly': True})
    box_one.merge_update(box_two)
    repr(box_one)
    "<Box: {'inside_dict': {'data': 5, 'folly': True}}>"
```

### Camel Killer Box now changes keys on insertion


There was a bug in the 4.0 code that meant camel killer was not working at all under normal conditions due
to the change of how the box is instantiated.

```python
from box import Box

my_box = Box({'CamelCase': 'Item'}, camel_killer_box=True)
assert my_box.camel_case == 'Item'
print(my_box.to_dict())
# {'camel_case': 'Item'}
```

### Conversion keys are now a bit smarter with how they are handled


Keys with safety underscores used to be treated internally as if the underscores didn't always exist, i.e.

```python
from box import Box
b = Box(_out = 'preserved')
b.update({'out': 'updated'})
# expected:
# {'_out': 'preserved', 'out': 'updated'}
# observed:
# {'_out': 'updated'}
```

Those issues have been (hopefully) overcome and now will have the expected  `<Box: {'_out': 'preserved', 'out': 'updated'}>`

### YAML 1.2 default instead of 1.1


ruamel.yaml is now an install requirement and new default instead of PyYAML.
By design ruamel.yaml uses the newer YAML v1.2 (which PyYAML does not yet support as of Jan 2020).

To use the older version of 1.1, make sure to specify the version while using the from_yaml methods.

```python
from box import Box
Box.from_yaml("fire_ze_missiles: no")
<Box: {'fire_ze_missiles': 'no'}>

Box.from_yaml("fire_ze_missiles: no", version='1.1')
<Box: {'fire_ze_missiles': False}>
```

You can read more about the differences `here <https://yaml.readthedocs.io/en/latest/pyyaml.html#differences-with-pyyaml>`_

To use PyYAML instead of ruamel.yaml you must install box without dependencies (such as `--no-deps` with `pip`)

If you do chose to stick with PyYaML, you can suppress the warning on just box's import:
```python
import warnings
with warnings.catch_warnings():
    warnings.simplefilter("ignore")
    from box import Box
```

### Additional changes


* Default Box will also work on `None` placeholders

## Removed


### No more Python 2 support


Python 2 is soon officially EOL and Box 4 won't support it in anyway. Box 3 will not be updated, other than will consider PRs for bugs or security issues.

### Removing Ordered Box


As dictionaries are ordered by default in Python 3.6+ there is no point to continue writing and testing code outside of that.

### Removing `BoxObject`


As BoxObject was not cross platform compatible and had some `issues <https://github.com/GrahamDumpleton/wrapt/issues/132>`_ it has been removed.

### Removing `box_it_up`


Everything is converted on creation again, as the speed was seldom worth the extra headaches associated with such a design.
