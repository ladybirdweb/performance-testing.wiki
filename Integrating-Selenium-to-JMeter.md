* Prerequisites : 

**Software Requirements**

JMeter: Install the latest version from the [Apache JMeter website](https://jmeter.apache.org/).

Java: Ensure that Java is installed and configured correctly on your machine.

Selenium WebDriver: Download the required Selenium WebDriver binaries and libraries.

ChromeDriver : A standalone server that implements the WebDriver protocol for Chromium-based browsers, including Google Chrome. 

**Dependencies**

To run the JMeter test with Selenium WebDriver, add the following dependencies to the JMeter lib or lib/ext folder:

Selenium Standalone Server: selenium-server-standalone-<version>.jar

Selenium WebDriver bindings:

selenium-java-<version>.jar

selenium-api-<version>.jar

selenium-chrome-driver-<version>.jar (for Chrome)

selenium-firefox-driver-<version>.jar (for Firefox)

selenium-chromium-driver-<version>.jar

selenium-devtools-<version>.jar

selenium-http-<version>.jar

selenium-java-<version>.jar

selenium-json-<version>.jar

selenium-manager-<version>.jar

selenium-os-<version>.jar

selenium-remote-driver-<version>.jar

selenium-support-<version>.jar


Other Required Libraries:

commons-csv-<version>.jar

Above files are part of zip files downloaded collectively as selenium-java-version.zip and commans-csv-version.zip.

while other jar files are used to integrate selenium to JMeter , commons-csv is used to read csv files inside the selenium script. 
