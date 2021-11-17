This Python module has several small utilities to deal with some collections, text, and files (compressed or not), as well as to monitor a Git repository, check config values, synchronize class methods, download files, configure logging and doing some unit test based on files. The idea is to simply some usual Python operations. For example, if you want to remove several dictionary keys:

```python
from mysutils.collections import del_keys
del_keys(d, 'key1', key2', key3')
```

Or to add a dictionary item, remove other, and modify the keys and values of the dictionary:

```python
from mysutils.collections import add_keys, del_keys, mod_key, mod_value
d = {'name': 'Pablo', 'lastname': 'Escobar', 'email': 'pabloescobar@example.com'}
mod_value(mod_key(del_keys(add_keys(d, country='Colombia'), 'email'), 'name', 'firstname'), 'lastname', 'Smith')
```

Also you can create auto-removable files, that means, temporal files that do not need to be removed when the program finish, for example:

```python
from mysutils.tmp import removable_files
from tempfile import mktemp
with removable_files('test2.json', mktemp(), 'data/', ignore_errors=True) as (f1, f2, f3):
    # f1, f2, f3 will contain the file names and you can use them
# When the with finished, all the files will be removed
```