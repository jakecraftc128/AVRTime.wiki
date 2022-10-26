Make sure to instantiate the `time` class by using `AVRTime time(__DATE__, __TIME__)` (or `AVRTime Time(__DATE__, __TIME__)` on RP2040 archetecture since `time` is already a keyword) to be able to use the functions

In order to keep time, include `time.begin()` in `void setup()`, and include `time.keepTime()` in `void loop()`.

Below, you'll find a list of the functions in this class, along with their parameters, return data, and what they should be used for.

## The `AVRTime time(__DATE__, __TIME__);` constructor

This constructor is fairly straight forward. Instead of just saying `AVRTime time;`, you must now say `AVRTime time(__DATE__, __TIME__);` in order for the variables to be properly initialized in the class.

## `time.begin();`

This function initializes the private variables in the class to the values given through the constructor. It just parses the `__DATE__` and `__TIME__` from the complier into usable data. An alternative to this function would be to say `time.setStringTime(time.parseHour(), time.parseMin(), time.parseSec());`, but with this, you would need to call `setStringTime` and `setStringDate` and give arguments (the return values from the `parse ***` functions, while `begin` is much more abstracted.