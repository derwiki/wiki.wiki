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

#### `rsync` between two hard drives
Useful for mirroring one drive to another
```bash
time rsync --partial -av /Volumes/src/* /Volumes/dst
```

#### Extract response times from Rails log
```bash
grep -Eo '200 OK in (\d{1,4})ms' log/development.log | sed 's/200 OK in //' | sed 's/ms//'
```

#### Summing a list of numbers
```awk '{s+=$1} END {print s}'```

#### Find git repositories in a directory
```find . -type d -name .git [-maxdepth 2]```

`-maxdepth X` will limit the depth traversal to X directories, useful for speeding things up if you can make this assumption about where the repository is.

#### All shell expansions
[Bash Reference: Shell Expansions](https://www.gnu.org/software/bash/manual/bashref.html#Shell-Expansions)
* brace expansion
* tilde expansion
* parameter and variable expansion
* command substitution
* arithmetic expansion
* word splitting
* filename expansion

#### Strip newlines
```
tr --delete '\n' < input.txt > output.txt
```

#### Subdirectories larger than 500mb
```
du -k . | awk '$1 > 500000'
```