### list all function definitions
```
ripgrep -o 'def [^\(]+' | grep def | cut -d' ' -f2 | sort | uniq
```

### all standardly invoked functions
```
egrep -ro --include=*.py --exclude=venv/* '\b([a-zA-Z0-9_]+)\(' * | cut -d':' -f2 | sed 's/.$//' | sort | uniq -c | sort -n
```