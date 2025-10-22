### Get started making your PowerShell script run as a Windows Service

### You will need:

1. A copy of VSCode, up to date and running on a Windows computer
2. Download a copy of the PSAAS zip [File](https://github.com/enigma-tek/PowerShellAsAService/blob/main/PSAAS.zip)

### Setup:
3. Create 2 folders - One to unzip the PSAAS files into and one to put the build output into. (E.g. "C:\PSProject" + "C:\PSProjOutput")
4. Open VSCode. Install the C# Dev Kit (this will also install C# and .NET Install Tool)
<img width="417" height="441" alt="image" src="https://github.com/user-attachments/assets/ecc3eac8-29b8-4197-abbb-e96071e88217" />

IF the .NET Install Tool WAS NOT installed with the C# Dev Kit - then install is separately.
 
<img width="402" height="177" alt="image" src="https://github.com/user-attachments/assets/5373cd06-c793-4b7e-a1b9-d52ca32a2205" />


5. Unzip the PSAAS.zip file. You should now have a folder called PSAAS.
   - Copy the all of the contents of the PSAAS folder into your project folder (in this example "C:\PSProject")
   - You should now have the following folder structure:
 
     - PSAAS.zip
     - PSAAS\                          (This folder can be deleted once you've copied the contents)
        - PowerShellService            (copy this to PSProject)
        - PSDotNet.sln                 (copy this to PSProject)
     - PSProject\
        - PowerShellService            (copied from PSAAS\)
        - PSDotNet.sln                 (copied from PSAAS\)
     - PSProjOutput\                   (folder will be empty for now)

6. In VSCode - Open the "C:\PSProject\PowerShellService" folder.
7. Open the Program.cs file -
* Change line 10 to reflect the name you want for your service
8. Save that file (CTRL+S)
9. Open the Worker.cs file
* Change Line 34 to reflect the directory that your script is located
* Change line 35 to the full path to your script. (DO NOT change OR REMOVE any of the slash's, or formatting)
* Change line 66 to the name of your script (must match the name in line 35)
* Change line 72 to the name of your script (must match the name in line 35)
10. Save that file (CTRL+S)
11. If the terminal window is not open, open a new one.
12. In the terminal, run: dotnet publish -c Release -r win-x64 --self-contained true -o "C:\PSProjOutput"

You should get green succeeded, possibly a yellow warning. If the warning doesnt pertain, leave it.

Go to the folder that you created and find the output from the complied project.

From here it needs to go wherever you are running the script (E.g. Zip the folder and move it to a server)

In the above example, unzip it into a folder on the server that is running the script. In this example we have a folder under "C:\Program Files\MyApp\"
Create a folder there called service (example) and then unzip all the files into that folder.

Next, open a PS terminal as an admin

run: sc.exe create MyAppServiceName binPath= "C:\Program Files\MyApp\service\YourServiceName.exe" displayname= "MyAppService" start= auto

Once complete

run: sc description MyAppServiceName "Put a description of your app and or its service here."

You can now start/stop the service to start/stop your script




