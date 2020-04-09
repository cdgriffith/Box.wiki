![Box Logo](https://raw.githubusercontent.com/cdgriffith/Box/master/box_logo.png)

Box is designed to be an easy drop in transparently replacements for dictionaries that adds dot notation access and a load of other features!

```python 
my_box = Box(funny_movie='Hudson Hawk', best_movie='Kung Fu Panda')

my_box.funny_movie
# 'Hudson Hawk'
```

By default, aka when `conversion_box` is set to `True`, it will also tweak keys that have spaces or bad characters to be dot accessible. 

```python
my_box["good tv series"] = "I Dream of Jeannie"
my_box["amazing tv series"] = "Avatar: The Last Airbender"

my_box.good_tv_series
# 'I Dream of Jeannie'
```

It's also super easy to convert boxes to and from markup languages such as `json` and `yaml` (see all the [converters here](https://github.com/cdgriffith/Box/wiki/Converters))

```python
my_box.to_json(filename="films.json")

new_box = Box.from_json(filename="films.json")
new_box.keys()
# dict_keys(['funny_movie', 'weird_movie', 'best_movie', 
#             'good tv series', 'amazing tv series'])
```

Any sub dictionaries or ones set after initiation will be automatically converted to a Box object. You can always run `.to_dict()` on it to return the object and all sub objects back into a regular dictionary.

```python
big_box = Box({"boxes": {"the": {"whole": {"way": {"down": "yup"}}}}})

big_box.boxes.the.whole.way.down
#  'yup'
```

[Next - Check out the Quick Start](https://github.com/cdgriffith/Box/wiki/Quick-Start)