## Writing values to sections and fields.

```C++
#include "ini-parser.h"

int main()
{
	IniParser parser("example.ini");
	parser.WriteValue("First_Section", "Field1", "Test");
	parser.WriteValue("First_Section", "Field2", "Test");
	parser.WriteValue("First_Section", "Field3", "Test");
	parser.WriteValue("First_Section", "Field4", "Test");
	parser.WriteValue("Second_Section", "Field1", "Test");
	parser.WriteValue("Second_Section", "Field2", "Test");
	parser.WriteValue("Second_Section", "Field3", "Test");
	parser.WriteValue("Second_Section", "Field4", "Test");
	parser.SaveFile();
	return 0;
}
```

Pretty simple to understand. Assuming said ini file doesn't exist, it would look like this after saved:

```
[First_Section]
Field1 = Test
Field2 = Test
Field3 = Test
Field4 = Test
Field5 = Test

[Second_Section]
Field1 = Test
Field2 = Test
Field3 = Test
Field4 = Test
```

## Reading values.

```C++
#include "ini-parser.h"

int main()
{
	IniParser parser("example.ini");
	std::cout << parser.ReadValueAsString("First_Section", "Field1") << std::endl;
	std::cout << parser.ReadValueAsInteger("First_Section", "Field2") << std::endl;
	std::cout << parser.ReadValueAsFloat("First_Section", "Field3") << std::endl;
	return 0;
}
```

Assuming this is the file:
```
[First_Section]
Field1 = Test
Field2 = 16
```

This would be the output:

```
Test
16
0.0
```
The last being 0.0 because such field (Field3), doesn't exist, therefore it returns the default value passed on the third parameter on the read methods (such parameter is 0 by default for ReadValueAsInteger and ReadValueAsFloat, and "None" for ReadValueAsString)..