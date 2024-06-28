# GUI test cases configuration

### Setting Up JSR223 Sampler

The JSR223 Sampler is used to run Selenium WebDriver code. 

**Test plan**

* Add a Thread Group to your Test Plan.
* Add a JSR223 Sampler to the Thread Group.

### JSR223 sampler configuration

**Language:** groovy

Written selenium script in JSR223 editor part.
![image](https://github.com/ladybirdweb/performance-testing/assets/153915182/a30739b9-c412-40cc-b9ee-1da2b186ef9d)

### Configuring CSV Data Set Config

To parameterise your test with different data, use the CSV Data Set Config element:

**Test Plan:**

  Add a CSV Data Set Config to the Thread Group.

  CSV Data Set Config Configuration:
* **Filename:** /path/to/your/csvfile.csv
* **Variable Names:** variable1,variable2,...
* **Delimiter:** ,
* **Recycle on EOF:** True/False
* **Stop thread on EOF:** True/False
* **Sharing mode:** All threads/Current thread group

### Listeners

* Serve the same purpose as in API test Cases . "View Result Tree" and "Summary Report" are used here too for better error handling and detailed test results.
* Multiple JSR223 Samplers are not usually required as most requests as per script functionality can be handled in one script only. 