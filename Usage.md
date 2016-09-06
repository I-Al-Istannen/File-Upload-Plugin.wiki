# Usage

## Contents:
1. [[Plugin|Usage#plugin]]
  1. Setup
  2. Create the Token
2. [[JavaFx client|Usage#javafx-client]]
3. [[Console client|Usage#console-client]]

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
  1. Open the downloaded jar file. You should see a window like this:  
![The login window](images/usage/fxclient/login_window.png)
  2. Enter the hostname in the first text field, the port in the second and the token you generated in the third text field
  3. Click `Login`
  4. If a "normal" error message appears, try to fix it... :)

**Up- and download:**
  1. Now that you are connected, you can start to download or upload files.
  2. The window you see now should look like this (Default config and I expanded all nodes):  
![The action window](images/usage/fxclient/action_window.png)
  3. In the tree are all the files you have access to.
  4. To download select any node and click `Download` on the right. Select the path to save to and save. If you selected a Directory, only the files inside will be donwloaded, not child directories. In the picture, if I select `FileUploaded`, only the `config.yml` will be downloaded.
  5. To upload select a file in the treee and click `Upload` on the right. Select the file to upload and click open.
  6. An alert will appear and notify you if it was successful and what files were uploaded.

<br>
### Console client