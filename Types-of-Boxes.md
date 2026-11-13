Argument | Default | Modifies Keys | Description
--- | --- | --- | ---
[conversion_box](#conversion-box) | **true** | no | Make keys such as `"my key"` attribute accessible, into `.my_key` 
[default_box](#default-box) | false | no | If a key doesn't exist on lookup, it will be created with an empty Box as the value
[box_dots](#box-dots) | false | no | Makes `my_box.a.b.c` also be accessible via `my_box["a.b.c"]`
[camel_killer_box](#camel-killer-box) | false | **yes** | Got PeskyAndAnnoyingKeys? Turn them into less pesky_and_annoying_keys
[frozen_box](#frozen-box) | false | no | After the first insert of data, make the box unchangeable, and hashable! 
[box_recast](#box-recast-values) | false | no | Automatically convert all incoming values of a particular key to a specified type.
[box_intact_types](#box-intact-types) | false | no | Don't allow conversions for certain types.

## Conversion Box
supplemental argument | default | description 
--- | --- | ---
   box_safe_prefix | "x"     |  Character or prefix to prepend to otherwise invalid attributes
   box_duplicates |  "ignore" | When conversion duplicates are spotted, either ignore, warn or error

By default, Box is now a conversion_box that adds automagic attribute access for keys that could not normally be attributes. It can of course be disabled with the keyword argument conversion_box=False.

```python
movie_box.movies.Spaceballs["personal thoughts"] = "It was a good laugh"
movie_box.movies.Spaceballs.personal_thoughts
# 'It was a good laugh'

movie_box.movies.Spaceballs.personal_thoughts = "On second thought, it was hilarious!"
movie_box.movies.Spaceballs["personal thoughts"]
# 'On second thought, it was hilarious!'

# If a safe attribute matches a key exists, it will not create a new key
movie_box.movies.Spaceballs["personal_thoughts"]
# KeyError: 'personal_thoughts'
```

Keys are modified in the following steps to make sure they are attribute safe:

1. Convert to string (Will encode as UTF-8 with errors ignored)
2. Replaces any spaces with underscores
3. Remove anything other than ascii letters, numbers or underscores
4. If the first character is an integer, it will prepend a lowercase 'x' to it
5. If the string is a built-in that cannot be used, it will prepend a lowercase 'x'
6. Removes any duplicate underscores

This does not change the case of any of the keys.

```python
bx = Box({"321 Is a terrible Key!": "yes, really"})
bx.x321_Is_a_terrible_Key
# 'yes, really'
```

These keys are not stored anywhere, and trying to modify them as an attribute will actually modify the underlying regular key's value.

*Warning: duplicate attributes possible*

If you have two keys that evaluate to the same attribute, such as "a!b" and "a?b" would become .ab, there is no way to discern between them, only reference or update them via standard dictionary modification.

## Default Box

supplemental argument | default | description 
--- | --- | ---
default_box_attr | Box | What will be used as the default value for missing keys
default_box_none_transform | **true** | If a key exists, but has a value of `None` return the default attribute instead
default_box_create_on_get | **false** | On lookup of a key that doesn't exist, also store the default value (**true** before Box 8)

It's boxes all the way down. At least, when you specify `default_box=True` it can be.

```python

empty_box = Box(default_box=True)

empty_box.a.b.c.d.e.f.g
# Box({})

# Looking a key up does not change the box
print(empty_box)
# {}

# Assigning through missing keys creates them
empty_box.a.b.c.d.e.f.g = "h"
print(empty_box)
# {'a': {'b': {'c': {'d': {'e': {'f': {'g': 'h'}}}}}}}
```

*Changed in Box 8:* `default_box_create_on_get` is now `False` by default. Before Box 8 every
lookup stored the default, so tools that probe attributes (IPython, Spyder, `hasattr`) added
keys like `size` to your box.

One thing to know: changing a default value in place is not kept, because the value was
never stored. Assign it instead, or use `default_box_create_on_get=True` for the old behavior.

```python
tags_box = Box(default_box=True, default_box_attr=[])

tags_box.tags.append("new")
print(tags_box)
# {}

tags_box.tags = tags_box.tags + ["new"]
print(tags_box)
# {'tags': ['new']}

old_style = Box(default_box=True, default_box_attr=[], default_box_create_on_get=True)
old_style.tags.append("new")
print(old_style)
# {'tags': ['new']}
```

Unless you want it to be something else.

```python

evil_box = Box(default_box=True, default_box_attr="Something Something Something Dark Side")

evil_box.not_defined
# 'Something Something Something Dark Side'

# Keep in mind it will no longer be possible to go down multiple levels
evil_box.not_defined.something_else
# AttributeError: 'str' object has no attribute 'something_else'
```

`default_box_attr` will first check if it is callable, and will call the object
if it is, otherwise it will see if has the `copy` attribute and will call that,
lastly, will just use the provided item as is.

With a default box, `pop` of a missing key returns the default instead of raising `KeyError`,
and deleting a missing attribute (`del my_box.missing`) does nothing. `del my_box["missing"]`
still raises `KeyError`, like a `dict`.

## Box Dots

A new way to traverse the Box!

```python
my_box = Box(box_dots=True)

my_box.incoming = {'new': {'source 1': {'$$$': 'money'}}}

print(my_box['incoming.new.source 1.$$$'])
# money

my_box['incoming.new.source 1.$$$'] = 'spent'
print(my_box)
# {'incoming': {'new': {'source 1': {'$$$': 'spent'}}}}
```

Any key with a `.` in it is treated as a path. If the sub boxes along the path don't exist,
setting it raises an error, unless `default_box` is also on, in which case they are created.
This also applies when creating a box from a dict that has dotted keys, and (*changed in
Box 8.0.1*) to `update()`, `|` and `|=`, which stored dotted keys as they were before. See
[[Major Version Breaking Changes|Major-Version-Breaking-Changes#box-801]].

```python

del my_box['incoming']
my_box['incoming.new.source 1.$$$'] = 'test'
# box.exceptions.BoxKeyError: "'<class 'box.box.Box'>' object has no attribute incoming"

Box({'a.b': 1}, box_dots=True)
# box.exceptions.BoxKeyError: "'<class 'box.box.Box'>' object has no attribute a"

auto_box = Box(box_dots=True, default_box=True)
auto_box['incoming.new.source 1.$$$'] = 'test'
print(auto_box)
# {'incoming': {'new': {'source 1': {'$$$': 'test'}}}}
```

To keep keys that contain dots as they are, such as IP addresses or version numbers, exclude
them with a regular expression:

```python
servers = Box({'10.0.0.1': {'role': 'db'}}, box_dots=True, box_dots_exclude=r'\d+\.\d+\.\d+\.\d+$')
print(servers)
# {'10.0.0.1': {'role': 'db'}}
print(servers['10.0.0.1'].role)
# db
```

The pattern is matched against the start of the whole key, so a path that starts with an
excluded key is not split either. Access the excluded key on its own, as above.

Support for traversing box lists as well!

```python
my_box = Box({'data': [ {'rabbit': 'hole'} ] }, box_dots=True)
print(my_box['data[0].rabbit'])
# hole
```

*New in Box 8:* a path segment made of digits also matches an integer key. A string key with
the same value wins, and only path segments are matched this way, not plain keys.

```python
info = Box({'uno': {2: 'tres'}}, box_dots=True)
print(info['uno.2'])
# tres
```


## Camel Killer Box

Similar to how conversion box works, allow CamelCaseKeys to be found as
snake_case_attributes.

```python
cameled = Box(BadHabit="I just can't stop!", camel_killer_box=True)

cameled.bad_habit
# "I just can't stop!"
```

This is destructive to the incoming dictionary keys for this modification. So if you send it `.to_dict()`, it will still appear with the newly snake_cased keys. 

*New in Box 8:* add `camel_killer_box_keep_keys=True` to keep the original keys and only add
snake_case attribute names for them. This is handy for data you need to send back unchanged,
such as Kubernetes objects.

```python
service = Box({'spec': {'loadBalancerIP': '10.0.0.5', 'sessionAffinity': 'None'}},
              camel_killer_box=True, camel_killer_box_keep_keys=True)

service.spec.session_affinity = 'ClientIP'
print(service.to_dict())
# {'spec': {'loadBalancerIP': '10.0.0.5', 'sessionAffinity': 'ClientIP'}}
```

The snake_case names work for attribute access only (like a conversion box), item access
uses the original keys: `service['spec']['sessionAffinity']`. It needs `conversion_box`,
which is on by default.

## Frozen Box


Want to show off your box without worrying about others messing it up? Freeze it!

```python
frigid = Box(data={'Python': 'Rocks', 'inferior': ['java', 'cobol']}, frozen_box=True)

frigid.data.Python = "Stinks"
# box.BoxError: Box is frozen

frigid.data.Python
# 'Rocks'

hash(frigid)
# 4021666719083772260

frigid.data.inferior
# ('java', 'cobol')
```

It's hashing ability is the same as the humble `tuple`, it will not be hashable
if it has mutable objects. Speaking of `tuple`, that's what all the lists
becomes now.

## Box Recast Values

Automatically convert all incoming values of a particular key (at root or any sub box)
to a different type.

For example, if you wanted to make sure any field labeled 'id' was an integer:

```python
my_box = Box(box_recast={'id': int})

my_box.new_key = {'id': '55', 'example': 'value'}

print(type(my_box.new_key.id))
# 55
```

*Changed in Box 8.0.1:* `update()`, `|` and `|=` recast values too, before they stored them
unchanged.

If it cannot be converted, it will raise a `BoxValueError` (catchable with either `BoxError` or `ValueError` as well)

```python
my_box = Box(box_recast={'id': int})

my_box.id = 'Harry'

# box.exceptions.BoxValueError: Cannot convert Harry to <class 'int'>
```

The recast does not have to be a type, any function that takes the value works:

```python
my_box = Box(box_recast={'name': lambda value: value.title()})

my_box.name = 'harry potter'
print(my_box.name)
# Harry Potter
```

## 

Do you not want box to convert lists or tuples or incoming dictionaries for some reason?
That's totally fine, we got you covered!


```python
my_box = Box(box_intact_types=[list, tuple])

# Don't automatically convert lists into #BoxList
my_box.new_data = [{'test': 'data'}]

print(type(my_box.new_data))
# <class 'list'>
```