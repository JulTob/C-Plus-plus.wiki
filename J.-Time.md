```cpp
#include <ctime>
#include <string>
using namespace std;
```

use | output | Explanation
:---|:------:|---------:
long sec | long | Variable to handle seconds
time( & sec) | process | Reads the present time in seconds into secV_long
string tm = ctime( & sec) | string | Converts the seconds to a string with format `Weekday Month Day hh:mm:ss yyyy\n\0`,     `3ch     3ch   2ch`,  `Wed Jan 02 02:03:55 2019`
string hr(tm, 11, 2); | string | Substring of tm starting at position 11, 2 characters long.
