This page currently contains notes and findings as I make plans to implement parts of the WebDriver client API in pure Clojure.

## Wire Protocol ##

The [Wire Protocol](http://code.google.com/p/selenium/wiki/JsonWireProtocol) forms the foundation of the WebDriver API. Any WebDriver server (i.e. the thing that runs the browser) needs to be able to respond to methods in the RESTful interface defined by the Wire Protocol. Client libraries communicate with running server instances by passing around JSON objects over HTTP.

## WebDriver Client API's ##

The job of client API's in the WebDriver ecosystem is quite complex, duties including:

 * Finding binaries for browsers in an OS-independent fashion
 * Starting up a WebDriver server and browser instance while manually handling port locking and other concurrency concerns
 * Providing a "higher level" API for issuing commands against the RESTful end-points defined in the wire protocol
 * Providing a "higher level" API for consuming responses from a running WebDriver server
 * Server/browser closing, quitting and cleanup

Each of these is implemented in slightly different ways depending on the client language, though it seems the Java is the reference implementation. 

## Where clj-webdriver Stands ##

Clj-webdriver began as a wrapper around the Java API client. And although clj-webdriver's API has continued to provide richer and higher-level API's on top of that, I'd like to implement as much of the stack in pure Clojure as is feasible.

At this point, I do not think it is a good use of clj-webdriver development time to reimplement the "grudge work" of finding browser binaries on system paths and ensuring the WebDriver server is started correctly. I intend to continue leaning on the Java API for this.

Instead, I would like to begin implementing clj-webdriver's querying- and action-oriented API's directly against the wire protocol. At first glance, a simplistic approach would be:

 1. Get an instance of a target browser's driver (e.g., `FirefoxDriver`)
 2. Pass in things to its `execute` method

The `execute` method delegates to a more generic `HTTPCommandExecutor` which accepts names of end-points (which are mapped internally to the RESTful end-points of the Wire Protocol) and data (for the request body), and generates a `Response` object with data from the server.

This, however, leaves us bound to a map in the Java implementation that correlates names to end-points, meaning that we would not have direct access to the Wire Protocol and, if new features were added to it, we'd have to wait for the Java implementation to catch up.

TODO: See about getting our hands on the host/port/sessionId needed to interact with a server once it's been started.

