This page describes how a translation from [the AuthMe translation web interface](https://jalu.ch/ext/authme/) can be integrated into the project.

### Import messages
You need to know the public link of the translation to include (something like `https://jalu.ch/ext/authme/?p=b256dee50`). By appending `&json` to the URL you get the output in JSON (e.g. `https://jalu.ch/ext/authme/?p=b256dee50&json`).

**Run the tool task `importMessages`** and supply the URL with `&json`:
```shell
Please enter the task to run:
> importMessages
Enter URL to import from
> https://jalu.ch/ext/authme/?p=b256dee50&json
```

This will fetch the data and update the messages YML file with the new data. Verify the changes before committing. 

### Export messages
After importing and verifying the messages, export the messages so that the server has the most recent version of the messages. **Run the tool task `exportMessages`.**

```shell
Please enter the task to run:
> exportMessages
Enter language code of messages to export:
> fr
```

---

### Running tool tasks
Tool tasks are located in `src/tools`. Execute the `ToolsRunner` class, which will prompt you for the task to run.

If your IDE does not recognize the class as runnable (because src/tools is not marked as a source folder in pom.xml), in IntelliJ you can right-click src/tools and "Mark as test directory". In eclipse, you can select `Build Path > Use as Source Folder` on the folder.

### Authorization to export messages to the server
Updating the messages on the server (i.e. doing `exportMessages`) is protected by an IP address whitelist. If your request is rejected, go to `https://jalu.ch/ext/authme/admin` (login prompt) and add your IP address. 