<h1>SIEM-Project---NewTo-training</h1>
A hands-on project building a small-scale SIEM environment with Splunk Enterprise to demonstrate core SOC Analyst skills: centralised log collection from multiple platforms, SPL search, detection of brute-force / failed authentication activity, and dashboard development for security monitoring.

**Skills demonstrated:** SIEM architecture, log ingestion & normalisation, Universal Forwarder deployment (Windows & Linux), SPL querying, detection engineering, report and dashboard development, basic incident investigation workflow.

<h1>The Project</h1>

<h2>Download and Install:</h2>
Download the latest version from <https://www.splunk.com/en_us/download/> and install. Make sure to remember the credentials entered while installing.

Once installed launch the web interface by accessing <http://localhost:8000/> (or replace localhost with the IP address of the machine)

![Photo](Screenshot/01-splunk-login-page.png)

Sign in with the username and password created during the installation process.

![Photo](Screenshot/02-splunk-home-page.png)

<h2>Adding Data – local instance</h2>

![Photo](Screenshot/03-add-data-home-screen.png)

Click the add data button on the home screen.

![Photo](Screenshot/04-select-monitor-input.png)

To monitor the system Splunk is installed on select monitor, to add other machines they will need the Splunk forwarder to be configured to forward events to the main Splunk instance. 

![Photo](Screenshot/05-select-events-to-index.png)

This screen allows you to choose which events to index.

![Photo](Screenshot/06-select-sources.png)

Selecting a source also allows you to further refine which of those logs you would like to index.

![Photo](Screenshot/07-host-field-index-config.png)

Add a host field value that should be easily recognisable and select which indexes you would like your events to be indexed to.

![Photo](Screenshot/08-review-settings.png)

Review your settings and then click submit to start indexing data.

<h2>Adding data – Setting up the receiver</h2>

Still working on the host, access the add data screen again and select the settings drop down in the top right hand of the screen and then select Forwarding and receiving under the Data heading to configure the receiver.

![Photo](Screenshot/09-set-up-reciever.png)


On the Forwarding and receiving screen under the Receive data heading click the add new option

![Photo](Screenshot/10-receiver-add-new-port.png)

On the add new screen enter the port to listen on. When selecting the port use netstat to ensure that the port is not in use

![Photo](Screenshot/11-receiver-port-entry.png)

Once the settings are saved use the cog icon and then select server controls

![Photo](Screenshot/12-server-controls.png)

Restart the server.

![Photo](Screenshot/13-restart.png)

<h2>Adding data – Linux remote host using universal forwarder</h2>

Using a terminal download the Splunk .deb forwarder from

wget -O splunkforwarder-10.4.0-f798d4d49089-linux-amd64.deb "<https://download.splunk.com/products/universalforwarder/releases/10.4.0/linux/splunkforwarder-10.4.0-f798d4d49089-linux-amd64.deb>"

![Photo](Screenshot/14-linux-uf-wget-download.png)

Install the package using: (Commands assuming root access already)

dpkg -I splunkforwarder-10.4.0-f798d4d49089-linux-amd64.deb

navigate to the directory using

cd /opt/splunkforwarder/bin

Start the forwarder using the following command to accept the license

./Splunk start –accept-license

Enter administrator credentials for this server

![Photo](Screenshot/15-linux-uf-start-splunk.png)

Add the address of the indexer using a command with the IP address and port substituted for your setup (You will be prompted to enter the username and password for the forwarder again)

./Splunk add forward-server 192.168.0.58:9997

![Photo](Screenshot/16-linux-uf-add-forward-server.png)

Add the locations to be monitored by adapting the command

./Splunk add monitor /var/log/

![Photo](Screenshot/17-linux-uf-add-monitoring-locations.png)

Your new host should now be forwarding to the indexer and results should be showing in the search

![Photo](Screenshot/18-shows-logs-being-forwarded.png)

<h2>Adding data – Windows remote host using universal forwarder</h2>

Download and run the Splunk forwarder installer from <https://www.splunk.com/en_us/download/universal-forwarder.html>

Use the Customize options button

![Photo](Screenshot/19-windows-uf-install-custom.png)

Use the default path

![Photo](Screenshot/20-windows-uf-path.png)

Skip the certificate (Unless you have one to use)

![Photo](Screenshot/21-windows-uf-certificate.png)

Select local system

![Photo](Screenshot/22-windows-uf-local.png)

Select the logs and performance monitoring items to be sent to the indexer

![Photo](Screenshot/23-windows-uf-select-logs.png)

Set up an account and password

![Photo](Screenshot/24-windows-uf-account.png)

Do not set a deployment server (unless you have one set up)

![Photo](Screenshot/25-windows-uf-deployment-server.png)

Add the details for the receiving indexer

![Photo](Screenshot/26-windows-uf-receiving-indexer.png)

Install the program

![Photo](Screenshot/27-windows-uf-install.png)

Return to the receiving indexer machine and open the Splunk homepage and select manage in the left-hand toolbar

![Photo](Screenshot/28-splunkforwarder-homepage-manage.png)

Filter the apps for "Forwarder" and select enable on the SplunkForwarder

![Photo](Screenshot/29-splunkforwarder-filter-and-enable-forwarder.png)

Next select Edit properties

![Photo](Screenshot/30-splunkforwarder-edit-properties.png)

Set to visible and save.

![Photo](Screenshot/31-splunkforwarder-set-visable.png)

Use the settings menu to access the server controls.

![Photo](Screenshot/32-splunkforwarder-server-controls.png)

Restart the server.

![Photo](Screenshot/33-splunkforwarder-restart.png)

Events should now be forwarded to the indexer, and results should show in search.

![Photo](Screenshot/34-splunkforwarder-show-results.png)


<h2>Creating reports from searches</h2>

Starting on the search page, enter a search term in the search bar.

![Photo](Screenshot/35-search-page-basic-search.png)

When building searches mousing over text highlights it and if you click it then there are options to include or exclude from your search.

Spaces function as AND command unless you state OR or NOT.

You can use special characters like quotation marks to specify a string or brackets to define what order operations are executed.

Escape special characters in your search by using the \\ around the part containing the special characters to be searched for

  index=main ("An account failed to log on" OR "Password check failed for user")

Will return both windows and Linux failed login attempts.

![Photo](Screenshot/36-search-page-advanced-search.png)

To create a report from this, select the Save As dropdown above the search bar

![Photo](Screenshot/37-search-page-save-search.png)

select report and fill in the details.

![Photo](Screenshot/38-search-page-report-details.png)

Save and close the window.

![Photo](Screenshot/39-search-page-report-created.png)

<h2>Creating a dashboard.</h2>

From the Splunk home page select Search & Reporting from the left-hand toolbar

![Photo](Screenshot/40-dashboards-homepage.png)

From the left-hand toolbar select Dashboards

![Photo](Screenshot/41-dashboards-search-and-reporting-page.png)

In the top right-hand corner select Create new Dashboard

![Photo](Screenshot/42-dashboards-dashboard-page.png)

Fill in dashboard details and select what type of dashboard you want.

![Photo](Screenshot/43-dashboards-add-details.png)

Set the Global Time Range for the dashboard.

![Photo](Screenshot/44-dashboards-time-range.png)

From the top bar select the type of visualization you want

![Photo](Screenshot/45-dashboards-select-visualization.png)

In the right-hand pane select create saved search

![Photo](Screenshot/46-dashboards-select-saved-search.png)

Locate and select the saved search you would like to add to the dashboard.

![Photo](Screenshot/47-dashboards-locate-your-saved-search.png)

Choose if you want to keep the time range from the saved search, Input (Takes the dashboard global settings) or Static (Custom range).

![Photo](Screenshot/48-dashboards-select-time-range.png)

Apply and close to finish adding the search to the dashboard

![Photo](Screenshot/49-dashboards-show.png)

Another way to add to a dashboard is by selecting the reports tab from the left-hand menu.

![Photo](Screenshot/50-dashboards-reports-page.png)

Open a report in search and select save as from the top right hand of the screen.

![Photo](Screenshot/51-dashboards-open-report.png)

Select Existing dashboard and fill in your desired details and Save to Dashboard

![Photo](Screenshot/52-dashboards-save-report-to-dashboard.png)

Your report has now been added to the dashboard.

![Photo](Screenshot/53-dashboards-show-updated.png)

Panels can be dragged around in edit mode to better display the data.

![Photo](Screenshot/54-dashboards-resize.png)
