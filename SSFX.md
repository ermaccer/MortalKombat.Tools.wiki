### SSFX

SSFX (SSF Extractor) is a tool used to extract and create SSF archives (or SEC, as referenced by the game) which can contain any data.

### Struct (prototype)
```cpp 
char header[4];
char pad[12];
int  files;
char _pad[8];

struct filesStruct{
for (i = 0; i < files; i++)
{
  struct file{
   int filetype;
   int offset;
   int size;
   int pad;
  }entry;


}
}block;

struct names{
for (i =0 ; i <files; i++)
{
   string name;
}
} block;


 ```
### Usage (to be changed in a update)

```ssfx <mode> <input> <optional_table> <pad> ```

<mode> - extract or create

<input> - pass file when mode is extract, folder when mode is create

<optional_table> - pass the .txt generated from extract command when mode is create

<pad> - small or big, use small for archives in .ssf and use big for main .ssf archives