# Creating a build
You can create a new build by clicking Nieuw Job or New Job. You need to fill in the following:<br /> 
- Project Naam (Also copy for future use)<br />
- Click Git and then you need to use the following address in the Repositories field (Only https, SSH is blocked by school): <br />
https://github.com/gametechnology/psi-2013.git <br />
- Fill in "Branches to build" To select the branche you want to build<br />
- Then select Periodisch bouwen to make sure the project will be build around the times you set. <br />
For example: 35 8 * * * <br />
Every day at 8:35, more info, google on Cronjob Syntax<br />
- Press "Voeg een bouwstap toe" and select "Voer Windows batch commando uit"<br />
Then enter the following rule: 
C:\Windows\Microsoft.NET\Framework\v4.0.30319\MSBuild.exe "C:\Program Files (x86)\Jenkins\jobs\**!!!INSERT PROJECT NAME HERE!!!**\workspace\build\Stella Incognita.vcxproj" /property:Configuration=Debug<br />
You can also select if you want to build the Debug or the Release version. **We need to show the Release version to the teachers**


# Managing the server
You can see the following page [[Manage the Build Server]]