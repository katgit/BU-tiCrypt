**DRAFT**

# PI Quick Start Guide for TiCrypt

## Getting an Account and Project on TiCrypt

1. Request an account and project.  
   1. Submit project request form (ServiceNow?)  
   2. The rest of the steps \- TBD  
   3. Sys Admins will create “project” and “team”  
   4. Download tiCrypt Connect  
   5. PI will request for user account  
   6. Logon onto tiCrypt  
   7. **Edit:** add the steps for the [key file](https://github.com/katgit/BU-tiCrypt#5-save-your-key-file)   
2. Ask each researcher on your team to request TiCrypt accounts

## Adding your researchers to your project/teams

3. Add Users to “project” (provides access to data)  
   1. Go to “Management” page \-\> “Projects” → “Project Memberships”  
   2. Clicked “Add users to projects”  
   3. Fill out the form  
      1. Find and select users to add  
      2. Select the project  
      3. Select “Regular member”  \- will be the only in one the future  
      4. Select download restrictions  
      5. Set expiration date  
4. Add users to “team” group (provides access to resources)  
   1. “Management” page \-\> Teams \-\> Team Memberships  
   2. Click “Add users to teams”  
   3. Fill out form  
      1. Find users and select them  
      2. Select “Team” to be added.  
      3. **Note:** Added researchers may need to log out and log back in to see the changes.

## Setting up VM

TODO: Write a section on three models for manageing VMs.
1. PI creates and manages the VM
2. PIP selects a subadmin to manage the VMs
3. Researchers are responsible for creating their VMs.

### Create a VM

TODO: Make external VM Quick start guide and link to it.

1. Estimate how much storage you need (required for creating drives).  
2. Go to the **Virtual Machines** tab and click **New VM**.  
3. In the **Create new VM configuration** window, work through the steps with Next:  
   1. **Name and team** (required): enter a name (up to 80 characters; it cannot contain / \\ \| " : \* ? \< \> { }), select a team, and optionally add a description (up to 250 characters, Markdown supported).  
   2. **Project** (optional): select the project to tag the VM with.  
   3. **Co-owners** (optional): add users. They can restart the VM, and can shut it down once you have added them to the running VM.  
   4. **Hardware setup** (required): click a setup from the list. Use the filters (for example Cores or OS) to narrow it. Hardware setup options: TBD.  
   5. **Drives** (a home drive is required): drag a drive onto Home drive, or click it in “Drives that can be mounted”. Add more drives for project data the same way. Or click Create new drive: pick a name, a capacity (TBD: how much?), the EXT4 Linux format, check the team, and click Create.  
   6. **Advanced** (optional): MAC address or preferred host. Most users can skip this.  
   7. **Review**: check everything. Leave Launch a VM from this configuration immediately ticked to start the VM now, or untick it to only save.  
4. Click **Create**. If a “Share drives with the co-owners” dialog appears, review it and click **Share and save**.  
5. The VM starts and appears in the list under the Virtual Machines tab.   
6. **Note:**  A message may appear asking for you to format the drive.  If this is the first time mount the drive, it may ask for you to format the drive.

### Add users to the VM

Note: The user must first be part of your project before you can add them to the VM.

1. Go to the VM tab  
2. Click on the VM you want to add users to  
3. Click on “VM Settings and Details”  
4. Click on “Users” in new window  
5. Click on “Add Users”  
6. Fill out form  
   1. Search by User, Teams, or Groups (have not created groups in this workflow)   
   2. Profile \- only option is “Custom”  
   3. Select Role \- Click on roles to see permissions enabled.  Example “User” \= Researcher level access  
   4. Click “Add”  
   5. 

### Create Project Folders

1. Either use the terminal or remote desktop (if available)  
2. Create project folders and set appropriate access permissions. E.g.  
   1. SharedData  
   2. Software  
   3. Member \- For research working directories  
3. Each researcher can create their own working directory in the project drive.

### Create Access Directory \- To enable data transfer from vault to VM

1. Go to the VM tab view  
2. Select the VM  
3. Click VM Settings and Details  
4. Click on “Access Directories”  
5. Click on “Create Access Directory”  
   1. create a new folder in project drive (or select existing folder)  
   2. Select Owner \- Will have full permissions  
   3. Optional \- Create Group and Select Group to give Read only or Read/Write permissions to folder access directory.   
   4. **Note:** For each VM a group called “Everybody” is created and all users are added to it.  If you want everyone to have access to a directory, add the group and set the permissions.

### Managing a VM

1. Shutdown/Restart a VM  
   1. Go to the **Virtual Machines** tab and select the VM.  
   2. Click the three dots next to the VM and click **Power**.  
   3. In the “Shut down *vm-name*?” pop-up, choose:  
      1. **Restart**: a normal shutdown, then the VM starts again from its configuration (this makes you its owner).  
      2. **Normal Shutdown**: a safe, orderly shutdown.  
      3. **Hard Shutdown**: forces the VM off immediately and risks corrupting data on your drives. Use only if the VM is not responding. You must tick **I accept the risk**.  
   4. The request is submitted. Wait a few minutes for it to finish.

**Who can do this:** only the VM’s owner (the person who started it), co-owners of its configuration (once the owner has added them to the running VM, normally when the VM starts).  If Power is greyed out, hover over it to see the reason. One needs the **Shut down their VMs** permission; Restart needs **Start VMs from VM configurations**. If you lack it, ask your administrator.

**Tip:** anything not saved on a mounted drive is lost when a VM restarts.

## Running/installing software on the VM

- See Software Install Quick Start Guide

## Transferring Data/Files into TiCrypt

## Transferring Data/Files out of TiCrypt

## Deactivating a TiCrypt Project

