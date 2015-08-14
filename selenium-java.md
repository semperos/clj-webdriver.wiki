The [selenium-java](http://search.maven.org/#search|ga|1|g%3A%22org.seleniumhq.selenium%22%20a%3A%22selenium-java%22) JAR contains no Java classes of its own. Instead, its POM file specifies a number of dependencies that form the default Selenium-WebDriver suite for use by JVM languages.

If you're running tests locally against Firefox, Chrome, Internet Explorer, or Safari, then selenium-java is the only JAR you need to add to your project's dependencies. If you need to work with a Selenium-WebDriver hub, Saucelabs, or other remote setups, you'll likely need [[selenium-remote-driver]] and/or [[selenium-server]].

See [selenium-java's POM file](https://repo1.maven.org/maven2/org/seleniumhq/selenium/selenium-java/2.47.1/selenium-java-2.47.1.pom) for the exact JAR files it pulls in.