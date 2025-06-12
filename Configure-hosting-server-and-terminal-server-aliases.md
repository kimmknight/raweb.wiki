If you want to customize the name of the hosting server that appears in RAWeb or any of the remote desktop clients, or you want to customize the names of the terminal servers for your remote apps and desktops, follow the instructions after the example section.

# Example (before and after)

_Using `<add key="TerminalServerAliases" value="WIN-SGPBICA0161=Win-RemoteApp;" />`_

| Before | After |
| -------- | ------- |
| ![image](https://github.com/user-attachments/assets/70185ca9-b89e-4137-b381-262960d102c0) | ![image](https://github.com/user-attachments/assets/664409eb-6939-4101-a025-e07ea9ed141b) |
| ![image](https://github.com/user-attachments/assets/edbfce9f-c9df-4c52-b353-9efaf027c639) | ![image](https://github.com/user-attachments/assets/21a8dc0c-b148-4512-9901-93408de26f5e) |
| ![image](https://github.com/user-attachments/assets/7528f048-07d8-420a-bc1d-7a16d93a39d3) | ![image](https://github.com/user-attachments/assets/3afa8501-6057-433c-94a8-6b7cb6e26397) |

# Method 1: RAWeb web interface

1. Sign in to the web interface with an account that is a memeber of the Local Administrators group.
2. On the left navigation rail, click the **Policies** button.
3. Click **Configure aliases for terminal servers**.
4. In the dialog, set the **State** to **Enabled**. Under **Options**, click **Add** to add a new alias. For **Key**, specify the name of the server. For **value**, specify the alias you want to use. Click **OK** to save the alias(es).

# Method 2: IIS Manager

1. Once RAWeb is installed, open **IIS Manager** and expand the tree in the **Connections pane** on the left side until you can see the **RAWeb** application. The default name is **RAWeb**, but it may have a different name if you performed a manual installation to a different folder. Click on the **RAWeb** application.
2. In the **Features View**, double click **Configuration Editor**
![image](https://github.com/user-attachments/assets/c7995f2b-ac20-4afd-9e71-5c20613b9aa7)
3. Change the **Section** to **appSettings**.
![image](https://github.com/user-attachments/assets/163463ab-4bec-408f-a74a-7f85e3216f59)
4. In the **Actions pane**, click **Edit Items** to open the **Collection Editor**. A new window will appear.
![image](https://github.com/user-attachments/assets/2e68c9ed-c9f2-4847-b9e5-88a468828170)
5. In the **Collection Editor** window, click **Add**.
![image](https://github.com/user-attachments/assets/50eeb7a4-0260-4bf0-bfae-4c945611327e)
6. Specify the properties. For **key**, use _TerminalServerAliases_. For **value**, specify the aliases with the format _ServerName1=Alias 1;_. You can specify multiple aliases separated by semicolons. When you are finished, close the **Collection Editor** window.
![image](https://github.com/user-attachments/assets/c2a2b4dd-5706-4e52-8ff9-8503952016a7)
7. In the **Actions pane**, click **Apply** to save your changes.
![image](https://github.com/user-attachments/assets/f8ebe0d9-fb4d-495e-a32b-48870302b1a7)

# Method 3. Directly edit `Web.config`.

1. Open **File Explorer** and navigate to the RAWeb directory. The default installation directory is `C:\inetpub\RAWeb`.
2. Open `Web.config` in a text editor.
3. If there is no `appSettings` element inside the `configuration` element, add `<appSettings></appSettings>` inside of the `configuration` element.
4. Inside the `appSettings` element, add: `<add key="TerminalServerAliases" value="" />`
5. Edit the value attribute to specify the aliases. You can specify aliases with the format _ServerName1=Alias 1;ServerName2=Alias 2;_.
6. Save the file.
