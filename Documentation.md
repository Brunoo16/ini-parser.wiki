```C++
explicit IniParser(const std::string &file_name);
```
IniParser constructor. You must pass the file name (with path). If it doesn't exist, it will be created.
***

```C++
std::string ReadValueAsString(const std::string &section, const std::string &field, const std::string &default_value = "None") const;
```
This method will return a value as a string, from given section and field. If the field and section weren't found, default_value is returned instead.
***

```C++
int ReadValueAsInteger(const std::string &section, const std::string &field, const int default_value = 0) const;
```
This method will return a value as an integer, from given section and field. Internally, std::stoi might throw (invalid_argument or either out_of_range), depending on what you try to read as an integer, so, in such case, default_value will be returned. The same applies if the field or section weren't found.
***

```C++
float IniParser::ReadValueAsFloat(const std::string &section, const std::string &field, const float default_value) const;
```
This method will return a value as float, from given section and field. Internally, std::stof might throw (invalid_argument or either out_of_range), depending on what you try to read as float, so, in such case, default_value will be returned. The same applies if the field or section weren't found.
***

```C++
void WriteValue(const std::string &section, const std::string &field, const std::string &value);
```
Writes a value to a section and field. If the section or field weren't found, they will be created for you.

```C++
void SaveFile();
```
This method will write all the changes to your ini file.

