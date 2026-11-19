 <h1>Ubuntu Home Server</h1>

<h2>Description</h2>
For this project, 
<br />

<h2>Languages and Utilities Used</h2>

- <b>PowerShell</b> 
- <b>VMware Workstation</b>

<h2>Environments Used </h2>

- <b>Windows 11 (Client workstation)</b> 
- <b>Windows Server 2025 (Domain Controller)</b>

<h2>Objectives</h2>

- <b>Deploy Windows Server and Windows 11 virtual machines</b>
- <b>Configure static IPV4 networking</b>
- <b>Install Active Directory Domain Services</b>
- <b>Promote Windows Server to a Domain Controller</b>
- <b>Create a new Active Directory forest and domain</b>
- <b>Create Organizational Units</b>
- <b>Create and manage Active Directory Users</b>
- <b>Assign administrative privileges using Active Directory groups</b>
- <b>Use PowerShell to automate bulk user creation</b>
- <b>Join a Windows 11 workstation to the domain</b>
- <b>Verify the client computer appeared in Active Directory</b>
- <b>Authenticate to the Windows 11 client using an Active Directory domain account</b>

<h2>Project walk-through:</h2>

<ins>_Step 1 Create the Virtual Machines:_</ins>
Using VMware Workstation, I created two virtual machines using the ISO files for each Windows 11 and Windows Server 2025. Both virtual machines were placed on the same virtual network so they could communicate with each other.

<ins>_Step 2 Configuring the Windows Server:_</ins>
After completing the boot up process for the Windows Server 2025 I renamed the computer to "DC" and assigned it a static IP address. Using a static IP ensures that the Domain Controller always has the same network address.

