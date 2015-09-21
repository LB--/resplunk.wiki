Resplunk was going to be a game library, but I soon gave up on that. I've split up some of the code into separate smaller libraries:
* [cloning](https://github.com/LB--/cloning) - my implementation of the clone pattern
* [tuples](https://github.com/LB--/tuples) - compile-time type vector utilities
* [events](https://github.com/LB--/events) - the heart of the project, the event library
* [optional](https://github.com/LB--/optional) - my implementation of `std::optional`/`boost::optional`

This repository remains for historical reasons, and because there's some code that is not yet split out.