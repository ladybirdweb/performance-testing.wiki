# Prerequisites

### Software requirements

* **JMeter:** Install the latest version from the [Apache JMeter website](https://jmeter.apache.org/).
* **Java:** Ensure that Java is installed and configured correctly on your machine.
* **Selenium Web Driver:** Download the required Selenium WebDriver binaries and libraries.
* **Chrome Driver:** A standalone server that implements the WebDriver protocol for Chromium-based browsers, including Google Chrome. 

**Dependencies**

To run the JMeter test with Selenium WebDriver, add the following dependencies to the JMeter lib or lib/ext folder

**Selenium standalone server:** 
* _selenium-server-standalone-<version>.jar_

**Selenium web driver bindings**
* _failsafe-<version>.jar_
* _guava-<version>-jre.jar_
* _selenium-java-<version>.jar_
* _selenium-api-<version>.jar_
* _selenium-chrome-driver-<version>.jar (for Chrome)_
* _selenium-firefox-driver-<version>.jar (for Firefox)_
* _selenium-chromium-driver-<version>.jar_
* _selenium-devtools-<version>.jar_
* _selenium-http-<version>.jar_
* _selenium-java-<version>.jar_
* _selenium-json-<version>.jar_
* _selenium-manager-<version>.jar_
* _selenium-os-<version>.jar_
* _selenium-remote-driver-<version>.jar_
* _selenium-support-<version>.jar_


**Other required libraries**

Download the zip file from [Apache Commons Download](https://commons.apache.org/proper/commons-csv/download_csv.cgi) and  add 

* _commons-csv-<version>.jar_ 

Above files are part of zip files downloaded collectively as selenium-java-version.zip and commans-csv-version.zip.

While other jar files are used to integrate selenium to JMeter , commons-csv is used to read csv files inside the selenium script. 
