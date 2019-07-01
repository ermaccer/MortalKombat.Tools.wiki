### SSFX

SSFX (SSF Extractor) is a tool used to extract and create SSF archives (or SEC, as referenced by the game) which can contain any data.

### Struct (prototype)
```cpp 
char header[4];
char pad[12];
int  files;
char pad[8];

for (i = 0; i < files; i++)
{
   int filetype;
   int offset;
   int size;
   int pad;
}

for (i =0 ; i <files; i++)
{
   string name;
}


 ```
### Usage (to be changed in a update)

``` ssfx <mode> <input> <optional_table> <pad> ```
