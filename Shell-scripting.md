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

#### Extract response times from Rails log
```bash
grep -Eo '200 OK in (\d{1,4})ms' log/development.log | sed 's/200 OK in //' | sed 's/ms//'
```

#### Summing a list of numbers
```awk '{s+=$1} END {print s}'```