use | output | Explanation
---:|:------:|:--------
strcpy(s1, s2); | string | Copies string s2 into string s1.
strcat(s1, s2); | string | Concatenates string s2 onto the end of string s1.
strlen(s1); | int | Returns the length of string s1.
strcmp(s1, s2); | int | Returns 0 if s1 and s2 are the same; less than 0 if s1<s2; greater than 0 if s1>s2.
strchr(s1, ch); | char *| Returns a pointer to the first occurrence of character ch in string s1.
strstr(s1, s2); | char * | Returns a pointer to the first occurrence of string s2 in string s1.



## Example

`c_strings.cpp`
```cpp
#include <iostream>
#include <cstring>

using namespace std; 

int main(){ 
   char str1[10] = "Hello";
   char str2[10] = "World";
   char str3[10];
   int  len ;

   // copy str1 into str3
   strcpy( str3, str1);
   cout << "strcpy( str3, str1) : " << str3 << endl;

   // Compare strings
   if( str1 == str3 ) {
      cout << str1;
   }

   // concatenates str1 and str2
   strcat( str1, str2);
   cout << "strcat( str1, str2): " << str1 << endl;

   // total lenghth of str1 after concatenation
   len = strlen(str1);
   cout << "strlen(str1) : " << len << endl;

   return 0;
};

```