# Installation

Because Docker is used to contain the application, setting up the website should be fairly simple.
There are a few caveats however that we must address:

### Ports
Because the web-server sends a web-page to the user through the tradition http port, port 80 must be open.
This is typically open by default, but if you run into any errors regarding port 80, check to make sure it is open.

Port 8005 is also used. This is for the WebSocket data communication layer to send collected information from the user to the backend for database insertion. Additionally, if the user has previously visited the site, this same connection can be used to send data queried from the database back to the client for display.

### APIS
While most of the APIs used within this project are free APIs, the Google Maps API has a limit. Because of this, the project is not guaranteed to work as the currently listed API key for the Google Maps API may be disconnected in the future.
It is recommended to change this API key to one that you are currently using.

This is located on line 18 of the public/index.html file.
For the custom map style, you may also wish to modify the mapId key to one that you have created (this can be done in a customization menu in your Google API Dashboard, similar to how you can manage your Google Maps API functionality).
TO change the map style, navigate to the public/site-script.js file and edit the mapId value on line 50.

### Dependencies

Docker handles most dependencies that are listed and required within the package.json file.
However, the "express" module must be installed before installing the docker containers.
We believe this is due to a requirement of calling express before the docker containers are initialized.
There is a bug filed for this exact issue, and the work-around involves calling "npm install express" before proceeding with the getting started steps.

### Client WebSocket Connection
By default, the client web-socket connection makes a connection to localhost:8005. This is fine if the user is testing the privacy website on their own machine. If you would like to deploy this to a server and allow others to connect to it, navigate to public/bridge.js and modify the url on line 1 to point to your server's ip address. It is advisable to use a static IP address, or at the very least, a dynamic DDNS connection (such as noIP.com).

### Installation

To install and begin running the service, simply call "docker-compose up" in a terminal.


