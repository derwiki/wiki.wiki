### list all functions
```
ripgrep -o 'def [^\(]+' | grep def | cut -d' ' -f2 | sort | uniq
```