## Rationale ##

As with the Driver record, wrapping the WebElement Java object provides a number of benefits, namely: one can add fields or metadata to an Element record; we can allow for nil-constructed Elements (where Selenium-WebDriver throws an immediate exception) and check for `exists?` explicitly; we can define the entire API of Element in a set of easy-to-follow protocols.

At the end of the day, it's also nice not to throw Java objects at Clojure developers with nearly every function call. Interaction with the clj-webdriver API should be completely in Clojure, which is the primary blocker for a 1.0 release of clj-webdriver.

## Implementation ##

The current implementation of the Element record contains only one field: `webelement`. The `find-*` functions act as Element "constructors," returning Element record instances.

If no elements match the `find-*` query provided, a single Element will be instantiated whose `:webelement` field will be `nil`. Note that this means, instead of `NoSuchElementException` calls, you will see more `NullPointerException` calls when acting on Element records that don't exist on the page.