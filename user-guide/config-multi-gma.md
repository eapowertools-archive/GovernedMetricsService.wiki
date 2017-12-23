# Multiple GMA Configuration

Beginning with GMS version 3.0.0, it is possible to support multiple Global Metrics Application apps within a single deployment of the Governed Metrics Service.  The purpose of this capability is to support multiple lines of business within a single Qlik deployment who have their own set of metrics they do not wish to share, or may conflict in naming or definition from one another.

To activate this capability, please follow the configuration steps below.

## Configuring Governed Metrics Service for Multi GMA

### Setting the multiGma feature flag in GMS configuration

1. Open the config.js file located in the config folder of the Governed Metrics Service installation path. _The default path for the Governed Metrics Service is C:\Program Files\Qlik\Sense\EAPowertools\GovernedMetricsService_

2. Find the property labeled _featureFlags_.  Inside the featureFlags property is a property labeled _multiGma_.  Set this property to **true**.

3. Save the config.js file and restart the Governed Metrics Service by stopping and starting the Qlik EAPowertools Service Dispatcher service.

### Add a tag in the QMC "gma"

1. Open the QMC for the Qlik Sense server GMS will work with.

2. Click on the Tags menu item in the Manage Resources section of the QMC menu.

3. At the bottom of the Tags interface, click on the Create new button.

4. Enter the name "gma" (without quotes) into the Name dialog and click the Apply button.

### Apply the gma tag to applications within the QMC.

1. To add the gma tag to apps in the QMC, click on the Apps menu item in the Manage Content section of the QMC menu.

2. From the list of applications that appear, choose one more apps (holding the control key while selecting) and click the Edit button.

3. In the window that appears, click on the Tags menu item on the right side of the screen to make it visible.

4. When the Tags section appears in the middle of the screen, add the gma tag to the dialog box.  Click Apply to commit changes.

    ___Warning:___ Adding the gma tag to apps that do not have the correct field definitions and structure will cause errors in GMS processing.  For more information on the field definitions and structure of a global metrics application, please navigate **[here](https://github.com/eapowertools/GovernedMetricsService/wiki/app#fieldDefs)**. 
