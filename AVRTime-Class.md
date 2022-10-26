#### Make sure to enstanciate the `time` class by using `AVRTime time(__DATE__, __TIME__)` (or `AVRTime Time(__DATE__, __TIME__)` on RP2040 archetecture since `time` is already a keyword) to be able to use the functions

### In order to keep time, include `time.begin()` in `void setup()`, and include `time.keepTime()` in `void loop()`.