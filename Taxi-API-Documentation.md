<div class="public" id="var-add-cookie"><h3>add-cookie</h3><div class="usage"><code>(add-cookie cookie)</code></div><pre class="doc">Add the given `cookie` to the browser session.
</pre></div><div class="public" id="var-attribute"><h3>attribute</h3><div class="usage"><code>(attribute q attr)</code></div><pre class="doc">For the first element found with query `q`, return the value of the given `attribute`.
</pre></div><div class="public" id="var-back"><h3>back</h3><div class="usage"><code>(back)</code><code>(back n)</code></div><pre class="doc">Navigate back in the browser history, optionally `n` times.

Examples:
=========

;; Simple example
(back)

;; Specify number of times to go back
(back 2)</pre></div><div class="public" id="var-clear"><h3>clear</h3><div class="usage"><code>(clear q)</code></div><pre class="doc">Clear the contents (the HTML value attribute) of the first form element found with query `q`.
</pre></div><div class="public" id="var-click"><h3>click</h3><div class="usage"><code>(click q)</code></div><pre class="doc">Click the first element found with query `q`.
</pre></div><div class="public" id="var-close"><h3>close</h3><div class="usage"><code>(close)</code></div><pre class="doc">Close the browser. If multiple windows are open, this only closes the active window.

Examples:
=========

(close)</pre></div><div class="public" id="var-cookie"><h3>cookie</h3><div class="usage"><code>(cookie cookie-name)</code></div><pre class="doc">Return the cookie with name `cookie-name`.
</pre></div><div class="public" id="var-cookies"><h3>cookies</h3><div class="usage"><code>(cookies)</code></div><pre class="doc">Return all cookies in the browser session.
</pre></div><div class="public" id="var-css-finder"><h3>css-finder</h3><div class="usage"><code>(css-finder q)</code></div><pre class="doc">Given a CSS query `q`, return a lazy seq of the elements found by calling `find-elements` with `by-css`. If `q` is an `Element`, it is returned unchanged.

This function is used internally by the Taxi API as `*finder*`. See the documentation for `set-finder!` for examples of extending this function or creating your own custom finder function.</pre></div><div class="public" id="var-current-url"><h3>current-url</h3><div class="usage"><code>(current-url)</code></div><pre class="doc">Return the current url of the browser.

Examples:
=========

(current-url)</pre></div><div class="public" id="var-delete-all-cookies"><h3>delete-all-cookies</h3><div class="usage"><code>(delete-all-cookies)</code></div><pre class="doc">Delete all cookies from the browser session.
</pre></div><div class="public" id="var-delete-cookie"><h3>delete-cookie</h3><div class="usage"><code>(delete-cookie name-or-obj)</code></div><pre class="doc">Provided the name of a cookie or a Cookie record itself, delete it from the browser session.
</pre></div><div class="public" id="var-deselect"><h3>deselect</h3><div class="usage"><code>(deselect q)</code></div><pre class="doc">If the first form element found with query `q` is selected, click the element to deselect it. Otherwise, do nothing and just return the element found.
</pre></div><div class="public" id="var-deselect-all"><h3>deselect-all</h3><div class="usage"><code>(deselect-all q)</code></div><pre class="doc">Deselect all options within the first select list found with query `q`.
</pre></div><div class="public" id="var-deselect-by-index"><h3>deselect-by-index</h3><div class="usage"><code>(deselect-by-index q idx)</code></div><pre class="doc">Deselect the option element at index `idx` (zero-based) within the first select list found with query `q`.
</pre></div><div class="public" id="var-deselect-by-text"><h3>deselect-by-text</h3><div class="usage"><code>(deselect-by-text q text)</code></div><pre class="doc">Deselect the option element with visible text `text` within the first select list found with query `q`.
</pre></div><div class="public" id="var-deselect-by-value"><h3>deselect-by-value</h3><div class="usage"><code>(deselect-by-value q value)</code></div><pre class="doc">Deselect the option element with `value` within the first select list found with query `q`.
</pre></div><div class="public" id="var-deselect-option"><h3>deselect-option</h3><div class="usage"><code>(deselect-option q attr-val)</code></div><pre class="doc">Deselect the option element matching `attr-val` within the first select list found with query `q`. 

The `attr-val` can contain `:index`, `:value`, or `:text` keys to find the target option element. Index is the zero-based order of the option element in the list, value is the value of the HTML value attribute, and text is the visible text of the option element on the page.</pre></div><div class="public" id="var-displayed%3F"><h3>displayed?</h3><div class="usage"><code>(displayed? q)</code></div><pre class="doc">Return true if the first element found with query `q` is visible on the page.
</pre></div><div class="public" id="var-drag-and-drop"><h3>drag-and-drop</h3><div class="usage"><code>(drag-and-drop qa qb)</code></div><pre class="doc">Drag the first element found with query `qa` onto the first element found with query `qb`.
</pre></div><div class="public" id="var-drag-and-drop-by"><h3>drag-and-drop-by</h3><div class="usage"><code>(drag-and-drop-by q x y)</code></div><pre class="doc">Drag the first element found with query `q` by `x` pixels to the right and `y` pixels down. Use negative numbers for `x` or `y` to move left or up respectively.
</pre></div><div class="public" id="var-element"><h3>element</h3><div class="usage"><code>(element q)</code></div><pre class="doc">Given a query `q`, return the first element that the default finder function returns.

Examples:
=========

;; Simple example
;;
;; Create a var that points to an element for later use.
(def login-link (element "a[href*='login']"))

;; More useful example: composing actions on an element
;;
;; When threading actions together, it's more performant to thread an actual element,
;; than to thread simply the query string. Threading the query string makes clj-webdriver
;; locate the same element multiple times, while threading an actual element only
;; requires one lookup.
(-&gt; (element "input#password")
  (input-text "my-password")
  submit)</pre></div><div class="public" id="var-elements"><h3>elements</h3><div class="usage"><code>(elements q)</code></div><pre class="doc">Given a query `q`, return the elements that the default finder function returns.

Examples:
=========

;; Simple example; save a seq of anchor tags (links) for later
(def target-elements (elements "a"))</pre></div><div class="public" id="var-enabled%3F"><h3>enabled?</h3><div class="usage"><code>(enabled? q)</code></div><pre class="doc">Return true if the first form element found with query `q` is enabled (not disabled).
</pre></div><div class="public" id="var-execute-script"><h3>execute-script</h3><div class="usage"><code>(execute-script js &amp; js-args)</code></div><pre class="doc">Execute the JavaScript code `js` with arguments `js-args`. 

See http://selenium.googlecode.com/svn/trunk/docs/api/java/org/openqa/selenium/remote/RemoteWebDriver.html#executeScript(java.lang.String, java.lang.Object...) for full details.</pre></div><div class="public" id="var-exists%3F"><h3>exists?</h3><div class="usage"><code>(exists? q)</code></div><pre class="doc">Return true if the first element found with query `q` exists on the current page in the browser.
</pre></div><div class="public" id="var-find-element"><h3>find-element</h3><div class="usage"><code>(find-element attr-val)</code></div><pre class="doc">Return the first `Element` record that matches the given `attr-val`. Prefer the default behavior of `element` when possible.

Whereas the `element` function uses a query `q` with the default finder function, this function requires an `attr-val` parameter which is either a map or a vector of maps with special semantics for finding elements on the page.

The `attr-val` map can consist of one or more of the following:

 * The key `:css` or `:xpath` and a query value (e.g., `{:css "a.external"}`)
 * The key `:tag` and an HTML tag (e.g., `{:tag :a}`)
 * An HTML element attribute and its value (e.g., `{:class "external"}`)
 * An HTML element attribute and a regular expression that partially matches the value (e.g., `{:class #"exter"}`)
 * A 'meta' tag `:button*`, `:radio`, `:checkbox`, `:textfield`, `:password`, `:filefield` (e.g., `{:tag :button*}`)
 * The key `:index` and the zero-based index (order) of the target element on the page (e.g., `{:index 2}` retrieves the third element that matches)</pre></div><div class="public" id="var-find-element-by"><h3>find-element-by</h3><div class="usage"><code>(find-element-by by-clause)</code></div><pre class="doc">Find an element using the provided `by-clause`. See the functions in `core_by.clj`, available as in the `clj-webdriver.core` namespace.
</pre></div><div class="public" id="var-find-element-under"><h3>find-element-under</h3><div class="usage"><code>(find-element-under q-parent by-clause)</code></div><pre class="doc">Find the first element that is a child of the element found with query `q-parent`, using the given `by-clause`. If `q-parent` is an `Element`, it will be used as-is. See the functions in `core_by.clj`, available as in the `clj-webdriver.core` namespace.

Note that this function is intended to fit better with `find-element` by allowing a full `attr-val` map instead of a `by-clause`, which will be implemented pending a re-write of `find-elements`.</pre></div><div class="public" id="var-find-elements"><h3>find-elements</h3><div class="usage"><code>(find-elements attr-val)</code></div><pre class="doc">Return `Element` records that match the given `attr-val`. Prefer the default behavior of `elements` when possible.

Whereas the `elements` function uses a query `q` with the default finder function, this function requires an `attr-val` parameter which is either a map or a vector of maps with special semantics for finding elements on the page.

The `attr-val` map can consist of one or more of the following:

 * The key `:css` or `:xpath` and a query value (e.g., `{:css "a.external"}`)
 * The key `:tag` and an HTML tag (e.g., `{:tag :a}`)
 * An HTML element attribute and its value (e.g., `{:class "external"}`)
 * An HTML element attribute and a regular expression that partially matches the value (e.g., `{:class #"exter"}`)
 * A 'meta' tag `:button*`, `:radio`, `:checkbox`, `:textfield`, `:password`, `:filefield` (e.g., `{:tag :button*}`)
 * The key `:index` and the zero-based index (order) of the target element on the page (e.g., `{:index 2}` retrieves the third element that matches)</pre></div><div class="public" id="var-find-elements-by"><h3>find-elements-by</h3><div class="usage"><code>(find-elements-by by-clause)</code></div><pre class="doc">Find elements using the provided `by-clause`. See the functions in `core_by.clj`, available as in the `clj-webdriver.core` namespace.
</pre></div><div class="public" id="var-find-elements-under"><h3>find-elements-under</h3><div class="usage"><code>(find-elements-under q-parent by-clause)</code></div><pre class="doc">Find the elements that are children of the element found with query `q-parent`, using the given `by-clause`. If `q-parent` is an `Element`, it will be used as-is. See the functions in `core_by.clj`, available as in the `clj-webdriver.core` namespace.

Note that this function is intended to fit better with `find-element` by allowing a full `attr-val` map instead of a `by-clause`, which will be implemented pending a re-write of `find-elements`.</pre></div><div class="public" id="var-find-table-cell"><h3>find-table-cell</h3><div class="usage"><code>(find-table-cell table-q coords)</code></div><pre class="doc">Within the table found with query `table-q`, return the table cell at coordinates `coords`. The top-left cell has coordinates `[0 0]`.
</pre></div><div class="public" id="var-find-table-row"><h3>find-table-row</h3><div class="usage"><code>(find-table-row table-q row)</code></div><pre class="doc">Within the table found with query `table-q`, return the cells at row number `row`. The top-most row is row `0`.
</pre></div><div class="public" id="var-find-window"><h3>find-window</h3><div class="usage"><code>(find-window attr-val)</code></div><pre class="doc">Return the first `WindowHandle` record that matches the given `attr-val` map.

Attributes can be anything in a `WindowHandle` record (`:title` or `:url`) or you can pass an `:index` key and a number value to select a window by its open order.</pre></div><div class="public" id="var-find-windows"><h3>find-windows</h3><div class="usage"><code>(find-windows attr-val)</code></div><pre class="doc">Return all `WindowHandle` records that match the given `attr-val` map.

Attributes can be anything in a `WindowHandle` record (`:title` or `:url`) or you can pass an `:index` key and a number value to select a window by its open order.</pre></div><div class="public" id="var-flash"><h3>flash</h3><div class="usage"><code>(flash q)</code></div><pre class="doc">Flash the background color of the first element found with query `q`.
</pre></div><div class="public" id="var-focus"><h3>focus</h3><div class="usage"><code>(focus q)</code></div><pre class="doc">Explicitly give the first element found with query `q` focus on the page.
</pre></div><div class="public" id="var-forward"><h3>forward</h3><div class="usage"><code>(forward)</code><code>(forward n)</code></div><pre class="doc">Navigate forward in the browser history.

Examples:
=========

;; Simple example
(forward)

;; Specify number of times to go back
(forward 2)</pre></div><div class="public" id="var-get-url"><h3>get-url</h3><div class="usage"><code>(get-url url)</code></div><pre class="doc">Navigate the browser to `url`.

Examples:
=========

;; Simple example
(get-url "https://github.com")

;; Custom function for building URL's from a base url
(defn go
 [path]
 (let [base-url "http://example.com/"]
   (get-url (str base-url path))))
;; (go "test-page") would navigate to "http://example.com/test-page"</pre></div><div class="public" id="var-html"><h3>html</h3><div class="usage"><code>(html q)</code></div><pre class="doc">Return the inner html of the first element found with query `q`.
</pre></div><div class="public" id="var-implicit-wait"><h3>implicit-wait</h3><div class="usage"><code>(implicit-wait timeout)</code></div><pre class="doc">Set the global `timeout` that the browser should wait when attempting to find elements on the page, before timing out with an exception.
</pre></div><div class="public" id="var-input-text"><h3>input-text</h3><div class="usage"><code>(input-text q s)</code></div><pre class="doc">Type the string `s` into the first form element found with query `q`.
</pre></div><div class="public" id="var-intersect%3F"><h3>intersect?</h3><div class="usage"><code>(intersect? q &amp; qs)</code></div><pre class="doc">Return true if the first element found with query `q` intersects with any of the elements found with queries `qs`.
</pre></div><div class="public" id="var-location"><h3>location</h3><div class="usage"><code>(location q)</code></div><pre class="doc">Return a map of `:x` and `:y` coordinates for the first element found with query `q`.
</pre></div><div class="public" id="var-location-once-visible"><h3>location-once-visible</h3><div class="usage"><code>(location-once-visible q)</code></div><pre class="doc">Return a map of `:x` and `:y` coordinates for the first element found with query `q` once the page has been scrolled enough to be visible in the viewport.
</pre></div><div class="public" id="var-multiple%3F"><h3>multiple?</h3><div class="usage"><code>(multiple? q)</code></div><pre class="doc">Return true if the first select list found with query `q` allows multiple selections.
</pre></div><div class="public" id="var-options"><h3>options</h3><div class="usage"><code>(options q)</code></div><pre class="doc">Return all option elements within the first select list found with query `q`.
</pre></div><div class="public" id="var-other-window-handles"><h3>other-window-handles</h3><div class="usage"><code>(other-window-handles)</code></div><pre class="doc">Return a `WindowHandle` for all open windows except the active one.

Examples:
=========

(other-window-handles)</pre></div><div class="public" id="var-page-source"><h3>page-source</h3><div class="usage"><code>(page-source)</code></div><pre class="doc">Return the source code of the current page in the browser.

Examples:
=========

;; Simple example
(page-source)

;; Do something with the HTML
;;
;; Selenium-WebDriver will instantiate a Java object for every element you query
;; or interact with, so if you have huge pages or need to do heavy-duty DOM
;; inspection or traversal, it could be more performant to do that "offline".
(let [source (page-source)]
  ;; do hard-core parsing and manipulation here
  )</pre></div><div class="public" id="var-present%3F"><h3>present?</h3><div class="usage"><code>(present? q)</code></div><pre class="doc">Return true if the first element found with query `q` both exists and is visible on the page.
</pre></div><div class="public" id="var-quick-fill"><h3>quick-fill</h3><div class="usage"><code>(quick-fill &amp; query-action-maps)</code></div><pre class="doc">A utility for filling out multiple fields in a form in one go. Returns all the affected elements (if you want a list of unique elements, pass the results through the `distinct` function in clojure.core).

`query-action-maps`   - a seq of maps of queries to actions (queries find HTML elements, actions are fn's that act on them)

Note that an "action" that is just a String will be interpreted as a call to `input-text` with that String for the target text field.

Example usage:
(quick-fill {"#first_name" "Rich"}
            {"a.foo" click})</pre></div><div class="public" id="var-quick-fill-submit"><h3>quick-fill-submit</h3><div class="usage"><code>(quick-fill-submit &amp; query-action-maps)</code></div><pre class="doc">A utility for filling out multiple fields in a form in one go. Always returns nil instead of the affected elements, since on submit all of the elements will be void.

`query-action-maps`   - a seq of maps of queries to actions (queries find HTML elements, actions are fn's that act on them)

Note that an "action" that is just a String will be interpreted as a call to `input-text` with that String for the target text field.

Example usage:
(quick-fill {"#first_name" "Rich"}
            {"a.foo" click})</pre></div><div class="public" id="var-quit"><h3>quit</h3><div class="usage"><code>(quit)</code></div><pre class="doc">Quit the browser completely, including all open windows.

Examples:
=========

(quit)</pre></div><div class="public" id="var-rectangle"><h3>rectangle</h3><div class="usage"><code>(rectangle q)</code></div><pre class="doc">Return a `java.awt.Rectangle` with the position and dimensions of the first element found with query `q` (using the `location` and `size` functions).
</pre></div><div class="public" id="var-refresh"><h3>refresh</h3><div class="usage"><code>(refresh)</code></div><pre class="doc">Refresh the current page in the browser. Note that all references to elements will become "stale" and unusable after a page refresh.

Examples:
=========

(refresh)</pre></div><div class="public" id="var-select"><h3>select</h3><div class="usage"><code>(select q)</code></div><pre class="doc">If the first form element found with query `q` is not selected, click the element to select it. Otherwise, do nothing and just return the element found.
</pre></div><div class="public" id="var-select-all"><h3>select-all</h3><div class="usage"><code>(select-all q)</code></div><pre class="doc">Select all options within the first select list found with query `q`.
</pre></div><div class="public" id="var-select-by-index"><h3>select-by-index</h3><div class="usage"><code>(select-by-index q idx)</code></div><pre class="doc">Select the option element at index `idx` (zero-based) within the first select list found with query `q`.
</pre></div><div class="public" id="var-select-by-text"><h3>select-by-text</h3><div class="usage"><code>(select-by-text q text)</code></div><pre class="doc">Select the option element with visible text `text` within the first select list found with query `q`.
</pre></div><div class="public" id="var-select-by-value"><h3>select-by-value</h3><div class="usage"><code>(select-by-value q value)</code></div><pre class="doc">Deselect the option element with `value` within the first select list found with query `q`.
</pre></div><div class="public" id="var-select-option"><h3>select-option</h3><div class="usage"><code>(select-option q attr-val)</code></div><pre class="doc">Select the option element matching `attr-val` within the first select list found with query `q`. 

The `attr-val` can contain `:index`, `:value`, or `:text` keys to find the target option element. Index is the zero-based order of the option element in the list, value is the value of the HTML value attribute, and text is the visible text of the option element on the page.</pre></div><div class="public" id="var-selected-options"><h3>selected-options</h3><div class="usage"><code>(selected-options q)</code></div><pre class="doc">Return all selected option elements within the first select list found with query `q`.
</pre></div><div class="public" id="var-selected%3F"><h3>selected?</h3><div class="usage"><code>(selected? q)</code></div><pre class="doc">Return true if the first element found with the query `q` is selected (works for radio buttons, checkboxes, and option tags within select lists).
</pre></div><div class="public" id="var-send-keys"><h3>send-keys</h3><div class="usage"><code>(send-keys q s)</code></div><pre class="doc">Type the string `s` into the first form element found with query `q`.
</pre></div><div class="public" id="var-set-driver%21"><h3>set-driver!</h3><div class="usage"><code>(set-driver! browser-spec)</code><code>(set-driver! browser-spec url)</code></div><pre class="doc">Set a default `Driver` for this thread, optionally sending it to a starting `url`.

Available browsers are `:firefox`, `:chrome`, `:ie`, `:opera`, and `:htmlunit`.

Examples:
=========

;; Simple Example
(set-driver! {:browser :firefox})

;; Full Example
(set-driver! {:browser :firefox
              :cache-spec {:strategy :basic,
                           :args [{}],
                           :include [ (fn [element] (= (attribute element :class) "external"))
                                      {:css "ol#pages"}]}</pre></div><div class="public" id="var-set-finder%21"><h3>set-finder!</h3><div class="usage"><code>(set-finder! finder-fn)</code></div><pre class="doc">Set a default finder function, which will be used with all `q` parameters in functions that require an Element.

Examples:
=========

;; Simple Example
(set-finder! xpath-finder)

;; Derivative finder function
;;
;; Takes the query string and always prepends "div#container ", which would be
;; useful in situations where you know you're always inside that particular div.
(set-finder! (fn [q]
               (if (element? q)
                 q
                 (css-finder (str "div#container " q)))))

;; Custom finder function
;;
;; If you want to easily switch between using CSS and XPath (e.g., because
;; XPath has the text() function for which no CSS equivalent exists), then
;; you could write something like this, where `q` would become either the map
;; {:css "query"} or {:xpath "query"} instead of just a string.
(set-finder! (fn [q]
               (if (element? q)
                 q
                 (case (first (keys q))
                   :css   (core/find-elements-by *driver* (by-css (first (values q))))
                   :xpath (core/find-elements-by *driver* (by-xpath (first (values q))))))))

;; (Note: This last example is written to show how to use the lowest-level functions
;; `find-elements-by`, `by-css` and `by-xpath`. The maps `{:css "query"}` and
;; `{:xpath "query"}` are themselves acceptable arguments to the `find-elements`,
;; function, so that function could have been used instead without the `case` statement.)</pre></div><div class="public" id="var-size"><h3>size</h3><div class="usage"><code>(size q)</code></div><pre class="doc">Return the size of the first element found with query `q` in pixels.
</pre></div><div class="public" id="var-submit"><h3>submit</h3><div class="usage"><code>(submit q)</code></div><pre class="doc">Submit the form that the first form element found with query `q` belongs to (this is equivalent to pressing ENTER in a text field while filling out a form).
</pre></div><div class="public" id="var-switch-to-active"><h3>switch-to-active</h3><div class="usage"><code>(switch-to-active)</code></div><pre class="doc">Switch to the page element that currently has focus, or to the body if this cannot be detected.

Examples:
=========

(switch-to-active)</pre></div><div class="public" id="var-switch-to-default"><h3>switch-to-default</h3><div class="usage"><code>(switch-to-default)</code></div><pre class="doc">Switch focus to the first first frame of the page, or the main document if the page contains iframes.

Examples:
=========

(switch-to-default)</pre></div><div class="public" id="var-switch-to-frame"><h3>switch-to-frame</h3><div class="usage"><code>(switch-to-frame frame-q)</code></div><pre class="doc">Switch focus to the frame found by the finder query `frame-q`.

If you need the default behavior of `.frame()`, you can use clj-webdriver.core/switch-to-frame. For that function, you can pass either a number (the index of the frame on the page), a string (the `name` or `id` attribute of the target frame), or an `Element` of the frame.

Examples:
=========

(switch-to-frame "#target-frame")</pre></div><div class="public" id="var-switch-to-other-window"><h3>switch-to-other-window</h3><div class="usage"><code>(switch-to-other-window)</code></div><pre class="doc">If two windows are open, switch focus to the other.

Examples:
=========

(switch-to-other-window)</pre></div><div class="public" id="var-switch-to-window"><h3>switch-to-window</h3><div class="usage"><code>(switch-to-window handle)</code></div><pre class="doc">Switch focus to the window for the given one of the following:

 * A string representing the target window name (as seen in the application titlebar)
 * A number representing the index (order) of the target window
 * A `WindowHandle` record

Examples:
=========

;; By name
(switch-to-window "Name Of Window")

;; By index (order), open the 3rd window
(switch-to-window 2)

;; Passing a `WindowHandle` record directly (as returned by the `window-handle` function)
(switch-to-window a-window-handle)</pre></div><div class="public" id="var-tag"><h3>tag</h3><div class="usage"><code>(tag q)</code></div><pre class="doc">Return the HTML tag for the first element found with query `q`.
</pre></div><div class="public" id="var-take-screenshot"><h3>take-screenshot</h3><div class="usage"><code>(take-screenshot)</code><code>(take-screenshot format)</code><code>(take-screenshot format destination)</code></div><pre class="doc">Take a screenshot of the browser's current page, optionally specifying the format (`:file`, `:base64`, or `:bytes`) and the `destination` (something that `clojure.java.io/file` will accept).

Examples:
=========

;; Simple example, return screenshot as file object
(take-screenshot :file)

;; Specify a default destination for the file object
(take-screenshot :file "/path/to/save/screenshot.png")</pre></div><div class="public" id="var-text"><h3>text</h3><div class="usage"><code>(text q)</code></div><pre class="doc">Return the text within the first element found with query `q`.
</pre></div><div class="public" id="var-title"><h3>title</h3><div class="usage"><code>(title)</code></div><pre class="doc">Return the title of the current page in the browser.

Examples:
=========

(title)</pre></div><div class="public" id="var-to"><h3>to</h3><div class="usage"><code>(to url)</code></div><pre class="doc">Navigate the browser to `url`.

Examples:
=========

;; Simple example
(to "https://github.com")

;; Custom function for building URL's from a base url
(defn go
 [path]
 (let [base-url "http://example.com/"]
   (to (str base-url path))))
;; (go "test-page") would navigate to "http://example.com/test-page"</pre></div><div class="public" id="var-toggle"><h3>toggle</h3><div class="usage"><code>(toggle q)</code></div><pre class="doc">Toggle is a synonym for click. Click the first element found with query `q`.
</pre></div><div class="public" id="var-value"><h3>value</h3><div class="usage"><code>(value q)</code></div><pre class="doc">Return the value of the HTML value attribute for the first element found with query `q`. The is identical to `(attribute q :value)`
</pre></div><div class="public" id="var-visible%3F"><h3>visible?</h3><div class="usage"><code>(visible? q)</code></div><pre class="doc">Return true if the first element found with query `q` is visible on the current page in the browser.
</pre></div><div class="public" id="var-wait-until"><h3>wait-until</h3><div class="usage"><code>(wait-until pred)</code><code>(wait-until pred timeout)</code><code>(wait-until pred timeout interval)</code></div><pre class="doc">Make the browser wait until the predicate `pred` returns true, providing an optional `timeout` period of time an optional `interval` on which to attempt the predicate.
</pre></div><div class="public" id="var-window-handle"><h3>window-handle</h3><div class="usage"><code>(window-handle)</code></div><pre class="doc">Return a `WindowHandle` that contains information about the active window and can be used for switching.

Examples:
=========

(window-handle)</pre></div><div class="public" id="var-window-handles"><h3>window-handles</h3><div class="usage"><code>(window-handles)</code></div><pre class="doc">Return `WindowHandle` records as a seq for all open windows.

Examples:
=========

(window-handles)</pre></div><div class="public" id="var-with-driver"><h3>with-driver</h3><div class="usage"><code>(with-driver browser-spec &amp; body)</code></div><pre class="doc">Given a `browser-spec` to start a browser, execute the forms in `body`, then call `quit` on the browser. Uses the default finder function.

Examples:
=========

;; Log into Github
(with-driver {:browser :firefox}
  (to "https://github.com")
  (click "a[href*='login']")

  (input-text "#login_field" "your_username")
  (-&gt; "#password"
    (input-text "your_password")
    submit))</pre></div><div class="public" id="var-with-driver-fn"><h3>with-driver-fn</h3><div class="usage"><code>(with-driver-fn browser-spec finder-fn &amp; body)</code></div><pre class="doc">Given a `browser-spec` to start a browser and a `finder-fn` to use as a finding function, execute the forms in `body`, then call `quit` on the browser.

Examples:
=========

;; Log into Github
(with-driver {:browser :firefox} xpath-finder
  (to "https://github.com")
  (click "//a[text()='Login']")

  (input-text "//input[@id='login_field']" "your_username")
  (-&gt; "//input[@id='password']"
    (input-text "your_password")
    submit))</pre></div><div class="public" id="var-xpath"><h3>xpath</h3><div class="usage"><code>(xpath q)</code></div><pre class="doc">Return an absolute XPath path for the first element found with query `q`. NOTE: This function relies on executing JavaScript in the browser, and is therefore not as dependable as other functions.
</pre></div><div class="public" id="var-xpath-finder"><h3>xpath-finder</h3><div class="usage"><code>(xpath-finder q)</code></div><pre class="doc">Given a XPath query `q`, return a lazy seq of the elements found by calling `find-elements` with `by-xpath`. If `q` is an `Element`, it is returned unchanged.

This function is used internally by the Taxi API as `*finder*`. See the documentation for `set-finder!` for examples of extending this function or creating your own custom finder function.</pre></div></div>