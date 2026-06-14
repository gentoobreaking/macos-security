# system immutable flag

## How to use chflags schg

### Lock a file:
```
sudo chflags schg /path/to/target
```

### Lock a directory recursively:
```
sudo chflags -R schg /path/to/folder
```

## How to remove the schg flag

### Unlock a file:
```
sudo chflags noschg /path/to/target
```

### Unlock a directory recursively:
```
sudo find . -type f -exec chflags noschg {} +
OR
sudo find . -type f -exec chflags noschg {} \;
```

