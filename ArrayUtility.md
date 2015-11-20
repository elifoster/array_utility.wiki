The ArrayUtility module is the main module for using this gem.

## Refinement methods
These methods require `using` the module. For example:
``` ruby
require 'array_utility'
using ArrayUtility
# do stuff
```

### next
Gets the next value in the Array.

#### Parameters
* `single` [`Any`] The starting value.

#### Return
* [`Any`] The value directly after single.
* [`Nil`] If there is no value after single.

#### Examples
``` ruby
require 'array_utility'

using ArrayUtility
array = [1, 2, 3, 4, 5, 6]
array.next(1)
# => 2

array.next(6)
# => nil
```

### before
Gets the previous value in the Array. Unlike #next, this method will never return Nil. Instead it will simply loop back to the end of the Array.

#### Parameters
* `single` [`Any`] The starting value.

#### Return
* [`Any`] The value directly before single.

#### Examples
``` ruby
require 'array_utility'

using ArrayUtility
array = [1, 2, 3, 4, 5, 6]
array.before(1)
# => 6

array.before(3)
# => 2
```