## Rationale ##

When clj-webdriver was initially developed, it passed around the WebDriver Java object directly. The main selling point of this tactic was that it exposed the whole power of the Java Selenium-WebDriver API directly in the return values of all browser-related (as opposed to element-related) functions in clj-webdriver's API. For any corner of the Selenium-WebDriver API not covered by clj-webdriver, it was very easy to drop to Java interop.

However, passing around Java objects in Clojure code is less than ideal. Once I identified a clear, constructive use-case for replacing (or more accurately, wrapping) the plain Java WebDriver object in a Clojure record, I set about making this transition and defining the entire browser-oriented API in terms of Clojure protocols implemented by the Driver record.

## Implementation ##

The Driver record currently contains fields for the following items:

 * `:webdriver` - The Java WebDriver object
 * `:browser` - The browser (Firefox, Chrome, etc.) defined for this Driver
 * `:cache-spec` - A map containing the desired cache `:strategy`, a vector of `:args` to pass to the constructor of that cache, and an `:include` or `:exclude` entry for defining cache rules
 * `:element-cache` - An atom containing the current cache of elements
 * `:middlewares` - Placeholder for future feature

The Driver record currently implements the following Clojure protocols (not all by default in the core namespace):

 * `IDriver` - the "browser basics" of navigation and retrieving browser information
 * `ITargetLocator` - for handling browser windows and frames
 * `IFind` - for finding elements on the page
 * `IFormHelper` - functions that help interacting with forms more efficiently
 * `IOptions` - cookie handling functions
 * `IWait` - functions for implicit or explicit waiting
 * `IElementCache` - functions for managing the driver element cache, if enabled

As is probably apparent, the addition of the caching mechanism was the impetus for refactoring clj-webdriver to use a Driver record wrapped around a WebDriver instance. It is likely that, at some point, the element-oriented API for clj-webdriver will also be refactored to use an Element record with related functions organized into relevant protocols, if but for consistency with the Driver API's.