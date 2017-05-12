## JSON Functions

String (string_var) read and write:
```
string_var:value JsonGetString string_var:filename string_var:key string_var:defaultreturn
                 JsonSetString string_var:filename string_var:key string_var:value
```
TESForm (ref) read and write:
```
       ref:value JsonGetForm string_var:filename string_var:key ref:defaultreturn
                 JsonSetForm string_var:filename string_var:key ref:value
```

Integer (int) read and write:
```
       int:value JsonGetInt string_var:filename string_var:key int:defaultreturn
                 JsonSetInt string_var:filename string_var:key int:value
```
Floating point (float) read and write:
```
     float:value JsonGetFloat string_var:filename string_var:key float:defaultreturn
                 JsonSetFloat string_var:filename string_var:key float:value
```
Key listing, for listing all keys in a path, returns an array of strings:
```
 array_var:value JsonListKeys string_var:filename string_var:key
```
