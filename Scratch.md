### list all function definitions
```
egrep -r --include=*.py --exclude=venv/* -o 'def [^\(]+' * | grep def | cut -d' ' -f2 | egrep -v '^test_' | sort | uniq > defined.txt
```

### all standardly invoked functions
```
grep -r --include=*.py --exclude=venv/* -v 'def ' * | egrep -o '\b([a-zA-Z0-9_]+)\('  | cut -d':' -f2 | sed 's/.$//' | sort | uniq > called.txt
```

### diff two CSVs
```
grep -v -F -x -f called.txt fns.txt > maybe-dead.txt
```

### altogether
```
egrep -r --include=*.py --exclude=venv/* -o 'def [^\(]+' * | grep def | cut -d' ' -f2 | egrep -v '^test_' | sort | uniq > defined.txt
grep -r --include=*.py --exclude=venv/* -v 'def ' * | egrep -o '\b([a-zA-Z0-9_]+)\('  | cut -d':' -f2 | sed 's/.$//' | sort | uniq > called.txt
grep -v -F -x -f called.txt fns.txt > maybe-dead.txt
```
