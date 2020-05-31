This framework managers driver lifecycle as a listener, thus you cannot directly run from IDE (assuming you are using IntelliJ) unless you modify configuration as below.

## Step 1: Setup base configuration

![TestNG Configuration](https://i.imgur.com/AEuK143.png)

## Step 2: Add below listeners to base configuration 

* io.headspin.hackathon.listeners.SiteListener
* io.headspin.hackathon.listeners.DriverListener
* io.headspin.hackathon.listeners.ReportListener

![](https://i.imgur.com/mWIxOrt.png)

## Step3: You can now run the tests from IDE