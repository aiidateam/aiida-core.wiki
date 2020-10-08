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
```
handle = node.open('filename.txt')
content = handle.read()
handle.close()
```
In AiiDA v2.0, this will raise and instead it should be used in a context manager
```
with node.open('filename.txt') as handle:
    content = handle.read()
```
This is good practice in any case, because in this case the file handle will be properly closed even if the `read` call excepts for some reason. In normal Python, although ill-advised, it *is* possible to call `open` on a file on the file system without a context manager, but in AiiDA v2.0 this raises. The reason is that by requiring a context manager, the file repository can be implemented in a more efficient manager, making the reading of files faster.
