To use PhantomJS, as with other browsers, you must install it for your platform. *Mac OSX Yosmite* users should download an unofficial, patched version from [here](https://github.com/eugene1g/phantomjs/releases).

As of this writing, if you are able to use the currently most up-to-date version of PhantomJS, you should add the following to your project's dependencies:

```clj
:dependencies [[com.codeborne/phantomjsdriver "1.2.1"
                                              :exclusions [org.seleniumhq.selenium/selenium-java
                                                          org.seleniumhq.selenium/selenium-server
                                                          org.seleniumhq.selenium/selenium-remote-driver]]
               [org.seleniumhq.selenium/selenium-java "x.y.z"]]
```

If you don't add the `:exclusions` you are likely to see aberrant behavior.

PhantomJS supports JavaScript execution and even screenshots. Read up on PhantomJS' [documentation](http://phantomjs.org/documentation/) as well as the [implementation of the driver](https://github.com/detro/ghostdriver) (note that this source code is for the 1.2.0 version and under a different group id, but the implementation is much the same and I couldn't find the source code for the com.codeborne artifact).