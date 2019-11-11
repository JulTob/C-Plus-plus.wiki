# File Processing

**`Files`** are a subclass from the Stream class.  
For all intended purposes, they are an array (that starts in 0).  
A very long array of bytes of data, `chars`.  

The _current byte_ position is the position of the next byte to read or write. 

They can be input file streams (**`ifstream`**) or output file streams (**`ofstream`**).  
Also to combine both, file streams (**`fstream`**) are a double channel.  
First we…   




## Declare our File Objects.
```cpp
#include <fstream>
```
```cpp
ifstream input_file;  //input reading
ofstream output_file; //output writing
fstream duplex_file;  //both
```




## Open a File

Then we ought to open a channel between the Storage Disk and the file object.  
We establish the name as scoped by the Operating System.

If a file is opened just in Output Mode, if a file with the same name existed it will be truncated (deleted) by the new file. It **O**ver**w**rites.

```cpp
input_file.open(“Read_File.txt”);
output_file.open(“Write_File.txt”);  //OW
duplex_file.open(“Edit_File.txt”);
```
Or we can define in one step.

```cpp
ifstream  input_file(“Read_File.txt”);
ofstream  output_file(“Write_File.txt”);  //OW
fstream   duplex_file(“Edit_File.txt”);
```
The path must be stated or it has  to be in the current directory.




## Modes
Modes can be set to define the settings to work with the file.

mode | Effect
----:|:------
**`ios::in `**| Opens an existing file for input.
**`ios::out`** | Opens a file for output. With: `ios::trunc by default.` 
_`ios::app`_ | Appends the output mode, no Overwriting. 
_`ios::trunc`_ | Truncates file to zero length, Overwriting. Also, creates new file.
_`ios::ate`_ | Open and start at EOF.
**`ios:binary`** | Perform input-output in binary mode


By default they are set as follows.

file | default
----:|:------
**`ifstream`**| `ios::in`
**`ofstream`** | `ios::out \| ios::trunc`
**`fstream`** | `ios::in \| ios::out`

To change this you have to provide the mode.
```cpp
fstream   d_file;
d_file.open(“File.txt”, ios::in | ios::out);
```
```cpp
fstream   d_file(“File.txt”, ios::in | ios::out);
```
```cpp
ios::openmode mode =  ios::in | ios::out;
d_file.open(“File.txt”, mode);
```


## Check File
We should check that the file is opened properly and without failure. A function in the following parameters should do the trick:
```cpp
bool is_ok( Xfstream X_file){
   if( X_file.is_open() ){
      return !X_file; //if status is not 0, is not ok
      // return X_file.fail(); // Alternative
   }else{
     return false;
  }
}
```

```cpp
bool is_ok( Xfstream X_file){
   return (X_file.is_open() || X_file.fail() );
}
```
`is_open` is a method of the stream variable that checks if there’s a communication channel open.

fail is a method that checks a flag that can be set from a number of reasons that include no permissions or end of file.
