# Version Number

The `ferrum.version()` command can be used to retrieve the ferrum API version. This is more specific than `km.version`,
which is typically used to decern hardware.

The response is typically a 'v', followed by the Ferrum API version in `major.minor.patch` form.

## Examples

### Fetching the Ferrum API Version

Input:
```python
ferrum.version()
```

Output:
```python
ferrum.version()
v2.0.5
>>>
```
