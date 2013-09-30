#### Check that positional arguments are supplied
```bash
if [ -z "$1" ]; then
  echo "No argument supplied"
fi
```

#### `rsync` a subset of directories
```bash
rsync --partial --progress -av src1/ src2/ src3/ dest/
```