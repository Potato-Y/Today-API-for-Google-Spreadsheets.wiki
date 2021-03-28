
**This is the content of [this article](https://github.com/Potato-Y/Today-API-for-Google-Spreadsheets/wiki/%ED%95%9C%EA%B5%AD%EC%96%B4) translated by Google Translator.**
# 1. Create a new Google Spreadsheets
First of all, go to [Google Drive](https://drive.google.com/).<br>
Add "Google Sheets" to any folder you want.<br>
Access the'Apps Script' page through'Tools'>'Script Editor'.

# 2. Add code
Copy the code content through [Code.gs](https://github.com/Potato-Y/Today-API-for-Google-Spreadsheets/blob/main/Code.gs). Make `Code.gs` empty by deleting `function myFunction() {}`. <br>
Paste the copied code content and click the save button at the top.<br>
Click the'Distribute' button at the top and select the type as'Web App'. Set the authentication information to yourself and the access rights to all users. Shortly after hitting the deploy button, the web app will request access. Click the'Approve Access' button to grant permission.<br>

# 3. Using
When deployment is complete, the web app URL is generated. **Refresh the Spreadsheets window before using the URL.** This will set the basic data. Be careful not to touch the Y1 and Z1 areas.<br>
When you access the URL provided by Google, the result is'JSON' with the following values: `{"result":"success","total":"1","today":"1"}`.<br>

# 4. Finding out what the code is intended for
-For load protection reasons, the function to check duplicate visits using IP is not basically used.<br>
-When connecting, the access time and information transmitted by `GET` remain in the log[] file.
-For information sent to'GET', see [here](#ip-%EC%A0%95%EB%B3%B4-%EC%A0%80%EC%9E%A5%ED%95%98% EA%B8%B0).
-Today is based on Korean time. If you want to change to another country related to this, modify the code `function dayReset() {}`.

### Saving IP information
This code uses the `GET` method. This script does not accept the `POST` method to prevent errors. If you want to use the `POST` method [here](#post-%EB%B0%A9%EC%8B%9D-%EC%82%AC%EC%9A%A9%ED%95%98%EA% B8%B0).
Basically, an error occurs when connecting with [.../exec](), but it works. For normal operation, assign a value to IP like [.../exec?IP=](). <br>
**! Pay attention to security when using the `GET` method. It is recommended to partially anonymize the IP information.**

### Using POST method
Add the following to Code.gs.
```js
function doPost(e) {
  return handleResponse(e);
}
```