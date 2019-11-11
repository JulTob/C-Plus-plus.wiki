# Interfaces
Interfaces allow horizontal protocols.  
_Interface_ is the communication between two layers:  
The services provided.

```cpp
alarm_settings s{};
s.enabled = true;
s.displayMode = alarm_settings::mode::spinning_light;
s.frequency = alarm_settings::every_10_seconds;
set_settings(s);
```





## Preconditions
`Expects ()`
```cpp
int area(int height, int width){
   Expects(height > 0 && width > 0); // good
   /***/
} 
```




## Postconditions
`Ensures()`
```cpp
int area(int height, int width){   
   /***/
   Ensures(result > 0);            // good
} 
```







## But… Why not both? 
```cpp
int area( int height, int width){ 
   /***/
   Expects(height > 0 && width > 0); 
   auto result = height * width ;
   Ensures(result > 0);            // Perfect
   return result ;
}
```




## Use exceptions to signal a failure
Not all exceptions are errors.




