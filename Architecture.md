The application uses two backend servers.
* Node http server
* WebSocket server

The node http server sends the connected user the index.html page along with necessary JavaScript files to make the application work.

The WebSocket server handles data communication of collected information. This involves sending the information from the client to the server for database saving, as well as loading the data from the database to send to the client (if the user has previously connected).

This diagram shows the relationships between the different components of the privacy site:
![Privacy Site UML Diagram](https://github.com/Sakari-Woods/InternetPrivacy/blob/main/docs/PrivacyDiagramUML.png)

Docker is used to provide easy containerization for the entire application and ensures the program can be moved to different hosting platforms.
Additionally, Docker integration was a crucial integration that assisted in the development, especially when multiple people were working on the application.

![Docker Diagram](https://github.com/Sakari-Woods/InternetPrivacy/blob/main/docs/DockerDiagram.png)