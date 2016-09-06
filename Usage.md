# Usage

## Contents:
1. Plugin
  1. Setup
  2. Create the Token
2. JavaFx client
3. Console client

<br>
### Plugin
**1. Setup:**  
  1. Stop the server
  2. Download the plugin and place it in the plugins folder.
  3. Download and install BukkitUtils
  4. Start the server and stop it again
  5. Now a `FileUploader` folder was created in the `plugins` folder
  6. Open it and edit the config, which is explained here.

**2. Create the Token**  
  1. You will need the permission for the getToken command, which is defined in the `Messages.properties` in the `plugins/FileUploader/language` folder. The default is **`fup.getToken`**.
  2. Join the server
  3. Enter `/fup getToken` in the chat
  4. You will get an output like this:  
![Created Token](images/usage/created_token.png)  
The red part is the token. You will need this to connect with the client.

<br>
### JavaFx client
**Requirements:**  
* Java 8 Update 40 or newer
* The plugin installed on a server
* The JavaFx client from here

**Connect:**  
1. Open the downloaded jar file.  
You should see a window like this:  
![The JavaFx client login window](images/usage/fxclient/login_window.png)  
2. Enter the hostname in the first text field, the port in the second and the token you generated in the third text field
3. Click `Login`

<br>
### Console client