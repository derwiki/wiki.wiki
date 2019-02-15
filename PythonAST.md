```
import ast                                                                      
import  glob                                                                    
import sys                                                                      
                                                                                
                                                                                
sys.path = sys.path[1:-1]  # works around issue where `token.py` exists in the same directory
                                                                                
                                                                                
for filename in glob.glob('*.py'):                   
    with open(filename) as f:                                                   
        module = ast.parse(f.read())                                            
        for class_definition in [x for x in module.body if isinstance(x, ast.ClassDef)]:
            print(f'== {class_definition.name} ==')                             
            for f in [node for node in class_definition.body if isinstance(node, ast.FunctionDef)]:
                if ast.get_docstring(f) is not None:                            
                    print(f.name)                                               
                    print(ast.get_docstring(f))                                 
                    print()                                                                           
```