### turn a list of strings into a constant assignments for an enum
```
import re

def constantize(s)
    return re.sub('[\W_]+', '_', s).upper()

for s in [f"{constantize(role)} = '{role}'" for role in roles]:
    print(s)
```