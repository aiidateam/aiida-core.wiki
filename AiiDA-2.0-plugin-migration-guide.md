This page will contain a summary of the backwards incompatible changes going from v1.0 to v2.0 of `aiida-core` with, where applicable, more detailed guides on how to migrate existing plugin code or scripts.

## Repository
The file repository arguably underwent the greatest change of all components of AiiDA in v2.0 and as such various backwards incompatible changes had to be introduced.

 * `FileType`: moved from `aiida.orm.utils.repository` to `aiida.repository.common`
 * `File`: moved from `aiida.orm.utils.repository` to `aiida.repository.common`
 * `File`: changed from namedtuple to class
 * `File`: can no longer be iterated over
 * `File`: `type` attribute was renamed to `file_type`
 * `Node.put_object_from_tree`: `path` argument was renamed to `filepath`
 * `Node.put_object_from_file`: `path` argument was renamed to `filepath`
 * `Node.put_object_from_tree`: `key` argument was renamed to `path`
 * `Node.put_object_from_file`: `key` argument was renamed to `path`
 * `Node.put_object_from_filelike`: `key` argument was renamed to `path`
 * `Node.get_object`: `key` argument was renamed to `path`
 * `Node.get_object_content`: `key` argument was renamed to `path`
 * `Node.open`: `key` argument was renamed to `path`
 * `Node.list_objects`: `key` argument was renamed to `path`
 * `Node.list_object_names`: `key` argument was renamed to `path`
 * `SinglefileData.open`: `key` argument was renamed to `path`
 * `Node.open`: can no longer be called without context manager
 * `Node.open`: only mode `r` and `rb` are supported
 * `Node.get_object_content`: only mode `r` and `rb` are supported
 * `Node.put_object_from_tree`: argument `contents_only` was removed
 * `Node.put_object_from_tree`: argument `force` was removed
 * `Node.put_object_from_file`: argument `force` was removed
 * `Node.put_object_from_filelike`: argument `force` was removed
 * `Node.delete_object`: argument `force` was removed

### Using `open` in a context manager
In AiiDA v1.0 it was possible to call `Node.open` without a context manager, for example:
```python
handle = node.open('filename.txt')
content = handle.read()
handle.close()
```
In AiiDA v2.0, this will raise and instead it should be used in a context manager
```python
with node.open('filename.txt') as handle:
    content = handle.read()
```
This is good practice in any case, because in this case the file handle will be properly closed even if the `read` call excepts for some reason. In normal Python, although ill-advised, it *is* possible to call `open` on a file on the file system without a context manager, but in AiiDA v2.0 this raises. The reason is that by requiring a context manager, the file repository can be implemented in a more efficient manner, making the reading of files faster.

### Writing cross-compatible code

Despite the changes listed above, it should be possible to write code that is compatible with both AiiDA 1.x and 2.x. The most important things to consider are:

1. Always use `.open()` with a context manager (as detailed above).
2. Use `key` or `path` as _positional_ arguments, not keyword arguments. For example, write

   ```python
   with node.open('filename.txt') as in_f:
       <...>
   ```

   instead of 
   ```python
   with node.open(key='filename.txt') as in_f:
       <...>
   ```
3. Use try / except clauses to handle imports that have moved. For example:
   
   ```python
   try:
       from aiida.orm.utils.repository import FileType
   except ImportError:
       from aiida.repository.common import FileType
   ```

4. To access the ``type`` / ``file_type`` attribute of a ``File``, you can again use try / except clauses:
   ```python
   some_file = File(<...>)
   try:
       file_type = some_file.file_type
   except AttributeError:
       file_type = some_file.type
   ```

   Or alternatively, ``getattr`` chaining:

   ```python
   some_file = File(<...>)
   file_type = getattr(some_file, 'file_type', getattr(some_file, 'type'))
   ```

Points 3 & 4 are needed only for cross-compatibility between AiiDA versions <=1.3, and >=2.0. The 1.4 release is compatible with both the old and new syntax, but will show `DeprecationWarning` if the old syntax is used.

When using these workarounds (3 & 4), we recommend placing a comment into your code. For example:

```python
# Workaround for compatibility with AiiDA version < 1.4
``` 

This will let you know to remove the workaround once your code no longer needs to be compatible with older AiiDA versions. Make sure the comment is always exactly the same, to simplify searching for it.