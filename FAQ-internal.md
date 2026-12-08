# BU tiCrypt — Internal Admin FAQ

Frequently asked questions for BU Research Computing Services staff and system administrators managing the BU tiCrypt deployment.

---

## Table of Contents

- [General](#general)
- [User Account Management](#user-account-management)
- [Connecting to POC Deployment](#connecting-to-poc-deployment)
- [Using the VM](#using-the-vm)
- [Creating Drives](#creating-drives)
- [Slurm Jobs](#slurm-jobs)
- [BU Deployment Specifics & Limitations](#bu-deployment-specifics--limitations)
- [Policy](#policy)
- [RCS Support](#rcs-support)
- [Apps Team](#apps-team)


---

## General

**Q: I am a PI that has research that requires a ticrypt environment.  How do I get started?**

To Be Answered

---

**Q: My PI has a ticrypt project created.  How do I get an account on TiCrypt and be added to my PI's project?**

To Be Answered

---

**Q: What training do I need to take in order to get an account on ticrypt?**

To Be Answered

---

**Q: What is the scope of what tiCrypt is trying to secure?**

To Be Answered

---

**Q: What is the difference between a project, a team, and a group?**

These three terms control different things, and they are independent of one another — being a member of a team does not imply membership in a project, and vice versa.

| Term | Controls | Definition |
|---|---|---|
| **Project** | Access to data | A tagging mechanism with system-enforced separation. When a resource (file, drive, VM, or inbox) is tagged with a project, only active members of that project can access it. |
| **Team** | Resource limits | Every VM, drive, and storage quota belongs to a team. Your team's quota determines how many cores, how much memory, and how much drive storage you can use. |
| **Group** | Sharing between users | A collaborative collection of users who share access to resources. Unlike teams, which govern quotas, groups let you share files and drives with a defined set of collaborators. |

tiCrypt vendor documentation:

- [User Guide Overview](https://www.ticrypt.com/docs/user-guide/user-overview/)
- [Projects](https://www.ticrypt.com/docs/user-guide/vault/projects)
- [Groups](https://www.ticrypt.com/docs/user-guide/vault/groups)
- [Team Resource Usage](https://www.ticrypt.com/docs/user-guide/account/team-resource-usage)
- [VM Roles and Permissions](https://www.ticrypt.com/docs/concepts/vm-roles-and-permissions)

> **BU-specific definitions:** To Be Answered — the table above is tiCrypt's general product documentation. If the BU deployment uses these terms more narrowly (for example, a fixed mapping between an RCS project and a tiCrypt team, or local naming conventions), document that here.

---

**Q: I can't open a file in the Vault, or I see "No file key available".  What do I do?**

To open a file you need your own key for it, and only someone who holds the file's key can give you one.  Being a member of the project or the group is not enough.  Ask the file's owner to share it with you directly (Vault > My Files > select the file > **Manage Share** > **Share with a user or group**).

Other common causes:

- **The file is in a group folder:** a file uploaded to a group folder shows up for the group only once it is shared with the group.
- **Project requirements:** for a project-tagged file you must be an active project member and meet the project's certification requirements.  Ask a project manager or admin to add or certify you.
- **Sharing fails with "Session not authorized to interact with project":** the person you are sharing with is not in the file's project, or is not certified for it.  Ask the project manager.
- **Shares expire.**  New shares last 30 days by default unless the owner turns the expiration off.  If access stopped, ask the owner to share it again.

See [Share a File](https://ticrypt.com/docs/user-guide/vault/files/share) and [View a File](https://ticrypt.com/docs/user-guide/vault/files/view).

> **TO CONFIRM WITH THE SYSADMIN:** BU's default share expiration, since the vendor says an administrator can change it from 30 days.

---

**Q: How do I find a file in the Vault?**

Use the search box at the top of the Vault page, next to the Vault title.  Click it and type part of the file's name; the matches appear in the file list as you type.

- **Names only.**  The search matches file and folder names, not what is inside the files.
- **Several words** find names that contain all of them, in any order.
- **Where it looks.**  Every Vault section and group folder you can open (My Files, Inboxes, Shared With Me, Trash and your groups' folders), or only the places you choose with the **Location** filter.  It does not search a VM's files or My Computer, and the box is hidden while those are shown.
- **Filters.**  **Type** (for example PDFs or Spreadsheets), **Location** and **Project** narrow the matches.
- **Results behave like the folder they are in.**  Double-click a match to open it.  You cannot open anything you could not already open by browsing, and a match from a project you are not active in is refused.
- Each location shows at most its first 50 matches when you type words; type more of the name to narrow them down.

If the search box does not appear, you may be missing a permission (see below).  See [Vault Search](https://ticrypt.com/docs/user-guide/vault/search).

> **TO CONFIRM WITH THE SYSADMIN:** That the researcher profile has the permission **View their directories and their groups' directories**; without it, the search box is not shown.

> **NEEDS TO BE TESTED:** That the search box appears for a researcher account at BU and finds files in My Files and in a group folder.

---

## User Account Management

**Q: When I log into tiCrypt, a notice appeared indicating permissions have changed on my account. What does this mean?**

That is the **Since you last logged in** summary shown at sign-in.  It lists failed sign-in attempts and changes to your role, permissions, projects and certifications.  If a permissions change was not expected, ask your project administrator or RCS support.  See [Sign-In Notices](https://ticrypt.com/docs/user-guide/account/sign-in-notices).

---

**Q: When I logged into tiCrypt, a message appeared indicating I had a failed login attempt. What should I do?**

That is the **Since you last logged in** summary shown at sign-in; it lists failed sign-in attempts.  If you did not make them, change your password, since it means someone tried to sign in as you.  See [Sign-In Notices](https://ticrypt.com/docs/user-guide/account/sign-in-notices).  *(To confirm with the sysadmin: who users should contact.)*

---

**Q: Why was I logged out or locked out of tiCrypt?**

tiCrypt ends or locks your session in these cases:

- **Inactivity.** The session locks after a period without activity and logs you out if it stays locked.  Typing, scrolling and pointer movement count as activity.  See [Session Lock](https://ticrypt.com/docs/user-guide/account/session-lock).
- **A change to your account.**  When an administrator changes your role or permissions, your open sessions end and you sign in again with the new rights.  Leaving a project removes that project from your open session.
- **Deactivation.**  Deactivating an account ends every session at once (web app, transfers, your VMs, inbox uploads), and open tabs log out and show the reason.  By default, accounts with no sign-in for 90 days are deactivated.  See [Offboarding in tiCrypt](https://ticrypt.com/articles/user-offboarding).

To continue, sign in again and load your key file.  If you are told your account is deactivated, contact your administrator.

> **TO CONFIRM WITH THE SYSADMIN:** BU's session timeout, sign-in notices, and whether BU uses the 90-day inactivity deactivation.

---

**Q: What if I forgot my password?**

You cannot reset it yourself, because changing a password needs the current one.  Contact your administrator, who starts a key recovery through key escrow: the escrow users together recover your key, and you receive a new key file and a temporary password over a secure channel.  Load the new key file, log in with the temporary password, then set a new password under **Change Password**.  This only works if your account was enrolled in key escrow.  Without it, a forgotten password means the account and its data are unrecoverable.  See [If You Forgot Your Password](https://ticrypt.com/docs/user-guide/account/change-password#if-you-forgot-your-password).

> **TO CONFIRM WITH THE SYSADMIN:** Does BU use key escrow, and is every researcher enrolled?  What is the recovery process at BU?

---

**Q: How do I change my password?**

Open the user menu (top left), choose **Change Password**, enter your current password, then enter and confirm the new one and click **Apply**.  A **new key file** is generated and downloads right away, and the old key file stops working, even if you reuse the same password.  Delete every copy of the old key file and keep the new one in a secure place.  Use the new key file from your next login.  See [Change Password](https://ticrypt.com/docs/user-guide/account/change-password).

> **NEEDS TO BE TESTED:** That the new key file downloads immediately when you click Apply at BU.

---

**Q: I lost my private key file, what do I do?**

If you still have your password and another copy of the key file, load that copy.  If you lost both your password and your key file, your data cannot be recovered unless your account was enrolled in key escrow; in that case contact your administrator to start a key recovery.  Keep backups of the key file in more than one secure location.  See [Private Keys](https://ticrypt.com/docs/user-guide/account/private-keys).

> **TO CONFIRM WITH THE SYSADMIN:** BU's escrow status and recovery process (see the previous question).

---

**Q: How do I determine my current role for a project? Which projects (data access) and teams (resources) am I a member of?**

Open the user menu and choose **My Profile**, then **Associations**.  The **Teams** section lists your team memberships and the **Projects** section lists your project memberships.  See [Profile](https://ticrypt.com/docs/user-guide/account/profile#associations).  Your permissions come from the role an administrator gave you plus your team and project memberships.

*(To Be Answered: where your role in a project is displayed.)*

> For what these terms mean, see [What is the difference between a project, a team, and a group?](#general) in the General section.

---

**Q: Where should users store their private key JSON file?**

**macOS:** To Be Answered

**Windows:** To Be Answered

**Linux:** To Be Answered

---

**Q: Can I use the same private key JSON file to log in from a different computer or operating system? (e.g., started on a Linux machine and now need to log in from a Windows laptop)**

Yes.  In the Connect Application, select your deployment card and click **Download key**, save the `<login-id>_<date>.key.json` file, then on the other computer click **Load Key** and select it.  Connect can hold more than one key at once.  Keep the copy in a secure place and do not email it or share it.  See [Private Keys](https://ticrypt.com/docs/user-guide/account/private-keys).

> **NEEDS TO BE TESTED:** Confirm at BU that a key file downloaded on one operating system (for example Linux) can be loaded and used to log in on another (for example Windows).

---

## Connecting to POC Deployment

**Q: When I open the tiCrypt application, it says "Loading...." but appears frozen. What is wrong?**

The tiCrypt application may not be able to connect to the servers. Make sure you are on the BU network or using VPN before opening the application. After connecting to the VPN, if you are using a Windows machine, you may need to terminate the tiCrypt application using the Task Manager and restart the application before it detects the VPN connection.

---

## Using the VM

**Q: How do I get added to a VM?**

The VM's owner (or a manager) adds you: **VM Settings and Details > Users > Add users**, then chooses your role (Co-owner, Manager or User).  You must also be an active member of the VM's project, otherwise you see "No active membership in this VM's project" and cannot connect.  The person adding you needs the **Share VMs with other users** permission.  See [VM Users](https://ticrypt.com/docs/user-guide/virtual-machines/vm-users#add-users-to-a-virtual-machine).

> Be sure to reload the ticrypt application for it to take affect

**Q: How do I access the Remote Desktop?**

Starting Remote Desktop via web application (127.0.0.1:8080) is not supported.  Use the TiCrypt Desktop application.

**macOS:**

**What you'll need:** Windows App installed on your Mac

1. Log in to tiCrypt and access your VM
2. Click **Start Remote Desktop** — this will:
   - Open an **Instructions for VM** dialog containing your login credentials and a **Download RDP File** button
   - Launch the Windows App application
3. In the **Instructions for VM** dialog, click **Download RDP File** and save it to your computer
4. In Windows App:
   - Go to **Connections > Import from RDP File**, navigate to the saved `.rdp` file, and click **Import**
   - The VM will appear under **Saved Devices** — click the ellipsis (**...**) to connect
5. When prompted for a password, return to the **Instructions for VM** dialog, click **Copy Password**, and paste it into the password field
6. When asked to confirm the connection, click **Continue**
7. The remote desktop will open

> Note: Remote Desktop opens a Linux desktop. The password is automatically saved in your clipboard, so if you're prompted for a password again, just paste it with **Cmd+V** (macOS) or **Ctrl+V** (Windows).

> When finished, disconnect from the VM via the Windows App Connection Center, then delete the `.rdp` file from your computer

**Linux:** To Be Answered

**Windows:** There is an open issue investigating problems with the native RDP tool — see [GitHub Issue #3](https://github.com/katgit/BU-tiCrypt/issues/3) for updates.
- Yun's instructions for [Windows Remote Desktop setup](https://docs.google.com/document/d/1akM_C1k1RuConJPDTSzf_32xFlid1zk0/edit?usp=drive_link&ouid=112727426210481795582&rtpof=true&sd=true).

---

**Q: How do I copy and paste in the terminal connected to a VM?**

**macOS & Linux:** Highlight the text in the terminal you want to copy, then use the File menu to select Copy. Use the File menu to Paste.

**Windows:** The top menu does not exist in the terminal, so the above solution does not work.

> **Note:** Copying data out of a tiCrypt VM is restricted at BU for compliance (NIST 800-171).  The terminal's copy/paste keyboard shortcuts show a "clipboard is disabled for your account" message, and BU cannot enable them.  To move files in or out, use the methods in the [File Transfer Guide](doc/tiCrypt_FileTransfer_Guide/README.md).

---

**Q: Can one access data in the "vault" from the terminal on the VM? Or does one need to use the tiCrypt transfer tool?**

There is no automatic sync between the Vault and a running VM; you move files with an explicit transfer ([File Operations](https://ticrypt.com/docs/user-guide/virtual-machines/vm-file-operations)), which needs the VM permission for the direction (Vault to VM, VM to Vault) and the matching Vault permission.  For Vault to VM transfers, an **access directory** must exist on the VM's drive first (VM Settings and Details > Access Directories > Create Access Directory).  See the [File Transfer Guide](doc/tiCrypt_FileTransfer_Guide/README.md).

---

**Q: Where should the project files be stored on the VM?**

Store them on a mounted drive under `/drives/`, ideally a separate project data drive and not only the home drive.  Anything outside `/drives/` is discarded when the VM stops.  See [Where drives appear inside the VM](https://ticrypt.com/docs/user-guide/virtual-machines/create-and-manage-drives#where-drives-appear-inside-the-vm).

---

**Q: Should VMs be used as compute nodes?**

No — treat the VM as a **login node**, not a compute node.

- **If the VM's resources (CPU, memory) permit it,** it is appropriate to run a command or workflow interactively on the VM.
- **If a workflow needs more resources (CPU, memory) than the VM provides,** submit a Slurm job from the VM instead.

---

**Q: Should I shutdown my VM when it is not in use?**

Shutting down a VM returns its cores and memory to your team's allocation ([Shut Down a Virtual Machine](https://ticrypt.com/docs/user-guide/virtual-machines/connect-and-access#shut-down-a-virtual-machine)).  Save your work to a mounted drive first, because anything outside `/drives/` is lost.  *(To confirm with the sysadmin: whether BU expects users to shut down idle VMs.)*

---

**Q: Can I mount a HOME drive onto multiple VMs?**

- No.  The HOME drive can only be mounted on one VM at a time.  If you want to mount the HOME drive on another VM, you need to shutdown the current VM that has the HOME drive mounted.  Then in the new VM attach the HOME drive and then start the new VM.

---

**Q: The VM was restarted and I lost the scripts/software I installed.  What happened?**

- Anything not saved onto the mounted drives will be lost when the VM restarts.  A fresh VM image is loaded when the VM is powered on or restarted.
- Save your work under `/drives/` (for example `/drives/drive1` for the home drive).  Anything outside `/drives/` is discarded when the VM stops.  This also applies to Slurm jobs: write results under `/drives/`, because worker VMs are destroyed when the job ends.

---

**Q: When I delete a VM, will this also delete the drives mounted on this VM?**

- No.  The drives have to be deleted as a separate action using the Drives management tab.  Since they are not deleted, one can mount the drives on a new VM.

---

**Q: I added a user to the VM, or I changed their permissions, but when the user connects to the VM the change is not reflected.  What do I do?**

- Open the VM, then **VM Settings and Details > Users**, and click **Sync user permissions** (top right).  This reconciles the VM's user list with tiCrypt: it adds users who are missing and corrects users whose role does not match.  See [Sync User Access in a Virtual Machine](https://ticrypt.com/docs/user-guide/virtual-machines/vm-users#sync-user-access-in-a-virtual-machine).
- The button only appears for VM managers (Manager or higher) who have the **Share VMs with other users** permission.  If you do not see it, ask a VM owner or your administrator.  If a row in the Users table is highlighted yellow or red, **Re-authorize user(s)** also repairs it.
- Do not use **Sync user permissions** in the VM's ⋮ menu for this.  It only refreshes access directory permissions on the drives (see [Advanced Operations](https://ticrypt.com/docs/user-guide/virtual-machines/vm-advanced#sync-users-permissions-in-a-virtual-machine)).
- Adding someone as a co-owner in the VM configuration syncs them to a running VM automatically.
- The user may also need to open a fresh terminal to have the changes take affect.

---

**Q: How do I shut down or restart a VM?**

- Go to the **Virtual Machines** tab and select the VM.  Click the menu (three dots) next to the VM, then **Power**.
- In the pop-up, choose **Restart** (a normal shutdown, then the VM starts again from its configuration and you become its owner), **Normal Shutdown** (a safe, orderly shutdown), or **Hard Shutdown** (forces the VM off at once and risks corrupting data on your drives; use only if the VM is not responding, and tick **I accept the risk**).
- Wait a few minutes for the task to finish.  Anything not saved on a mounted drive is lost when a VM restarts.
- See [Restart a Virtual Machine](https://ticrypt.com/docs/user-guide/virtual-machines/connect-and-access#restart-a-virtual-machine) and [Shut Down a Virtual Machine](https://ticrypt.com/docs/user-guide/virtual-machines/connect-and-access#shut-down-a-virtual-machine).

---

**Q: Why is Power (or Restart) greyed out on my VM?**

- Hover over the greyed-out option to see the reason.  Power is available only to the VM's owner (the person who started it), co-owners of its configuration, and Sub-admins and above.  Other managers and regular users of the VM cannot shut it down.
- A co-owner's Power stays greyed out until the VM's owner has added them to the running VM, which normally happens when the VM starts.  Ask the owner to add you, or to shut the VM down.
- Restart is greyed out if you are not the owner or a co-owner, if the VM was not started from a VM configuration, or if you lack the **Start VMs from VM configurations** permission.
- Everyone also needs the **Shut down their VMs** permission.  If the tooltip says "you lack permission to shut down VMs", ask your administrator.
- If a VM shows **No Connection**, shut it down from its VM configuration (**Power** or **Stop VM**).
- See [Who can shut down a running VM](https://ticrypt.com/docs/user-guide/virtual-machines/connect-and-access#shut-down-a-virtual-machine) and [VM Roles and Permissions](https://ticrypt.com/docs/concepts/vm-roles-and-permissions).

---

**Q: How can I confirm that my VM is configured to use SLURM?**

To Be Answered

---

## Creating Drives

---

**Q: How do I find a mounted drive on the VM?  What are the mounted file paths?**

Drives are mounted under `/drives/`.  The first drive attached to the VM is the home drive, at `/drives/drive1`.  Every drive also has a link named after the drive, so a drive called `lab-data` is at `/drives/lab-data`.  Either path works in scripts; use the name in anything you write down or share.  Numbers are not reassigned when a drive is detached.  See [Where drives appear inside the VM](https://ticrypt.com/docs/user-guide/virtual-machines/create-and-manage-drives#where-drives-appear-inside-the-vm).

---

**Q: Is there a limit on how many drives I can create?**

The vendor documentation does not state a maximum number of drives.  Each drive's capacity counts against your team's storage quota, and the Create button stays inactive when the quota is used up.  The team quota counts the files of the whole team, so a teammate's data can use up space you expected to have.  See [Create a New Drive](https://ticrypt.com/docs/user-guide/virtual-machines/create-and-manage-drives#create-a-new-drive).  *(To confirm with the sysadmin: any BU limit on drive count or size.)*

---

**Q: Can I access the contents of the drives without using a VM?**

In order to see the contents of a drive, the drive needs to be mounted on the VM.  Once it is mounted, you can view the files using the "File Explorer" option in the VM menu, a terminal connected to the VM, or a remote desktop session.

---

**Q: Why am I asked to format and encrypt a drive?**

A new drive has no encryption key until it is formatted.  The first time you attach or mount it, tiCrypt asks you to confirm **Format**.  Formatting erases the drive.  If the drive was attached to a VM before, you must type its name exactly to confirm, so cancel if you are not sure it is empty.

- You need the **Share drives** permission, otherwise tiCrypt refuses before changing anything.
- If the key cannot be saved after formatting, tiCrypt unmounts the drive again and the task tells you why.  Store nothing on the drive until you mount and format it again.
- If someone else already uses the drive, ask them to share it with you instead of formatting it.
- See [Format and encrypt a drive on first use](https://ticrypt.com/docs/user-guide/virtual-machines/create-and-manage-drives#format-and-encrypt-a-drive-on-first-use).

---

**Q: How do I detach a drive from a running VM, and mount it again?**

Open **Virtual Machines**, select the VM, then **VM Settings and Details > Drives**.

- **Detach:** select the drive (its Type must be **Mounted**), click **Open full menu**, choose **Detach drive(s)**, and click **Yes**.  The drive is unmounted from the running VM but stays in the VM configuration, so it comes back when the VM restarts.  The **Home** drive cannot be detached.
- **Detach and remove:** choose **Detach and remove** instead to also take the drive out of the VM configuration, so it does not return on restart.
- **Remount:** select the drive (Type **Unmounted** or **Unattached**) and click **Remount drive(s)**.

Detaching needs the VM's **Drives** permission and the **Detach drives from VMs** permission, and the option appears for managers and above.  See [Create and Manage Drives](https://ticrypt.com/docs/user-guide/virtual-machines/create-and-manage-drives).

> **NEEDS TO BE TESTED:** The steps on a BU VM, and whether a researcher can detach drives (this needs the sysadmin-granted permission).

---

**Q: Can I share a drive with a colleague, and can I take it back?**

Yes, but sharing gives the other person the drive's encryption key.  Treat it as a disclosure decision rather than a switch you can undo.  Unsharing stops them from mounting the drive in future, but it cannot undo what they have already read.

**To share:** open **Virtual Machines > Drives**, select the drive, open its menu and choose **Share**.  Choose **Read-only** (the default) or **Full access**, click **Share with a user**, pick the users and click **Share with**.

- **Read-only** lets them attach the drive read-only.  **Full access** lets them attach it read-write and share it with others.
- The drive must have been attached to a VM at least once before it can be shared.
- You need the **Share drives** and **Get drive keys** permissions.  If the drive is tagged with a project, you must be active in that project.
- Making someone a VM co-owner also gives them access to the VM's drives.  To let a colleague use a VM without reading everything on it, give them a lower role, such as User.

**To take it back:** in the **Share** window click **Delete** next to the user, or use **Unshare from everyone else** in the drive's menu.  If the user co-owns a VM configuration that uses the drive, tiCrypt asks first, because they will lose the drive in those VMs.  See [Share Drives](https://ticrypt.com/docs/user-guide/virtual-machines/share-drives).

> **TO CONFIRM WITH THE SYSADMIN:** Who grants the **Share drives** and **Get drive keys** permissions to researchers at BU.

---

**Q: I need more space in my drive.  Can I increase the storage capacity of a drive?**

The storage capacity of the drive is specified when creating the drive.  It cannot be changed after the drive is created.

---


## Troubleshooting

**Q: My VM will not start, or a message about drives appears when I click Start VM.  What does it mean?**

When you click **Start VM**, tiCrypt checks things in order and stops at the first failure:

- **Private key:** your key must be unlocked, and tiCrypt may ask for your password.
- **Quota:** your team's quota has too few cores, memory or devices left ("You need N cores but only have M available").  A VM also will not start if it would go over a device quota, such as a limit on GPUs ("Total devices" or a tag like "Any: gpu").
- **Project:** "Your membership is not active in this VM configuration's project."  Ask a project manager or admin to add you or renew your membership.
- **Repeat press:** wait 3 seconds between presses of the start button.
- **State or home drive:** the configuration must be stopped and have a home drive.

If the problem is with a drive, a **drive problems** prompt lists the affected drives.  **Cancel** is the default and **Ignore and Launch** starts the VM anyway.  The common messages:

- **Drive is not ready:** wait and try again.
- **Drive is not shared with you:** ask the drive's owner to share it with you.
- **Drive cannot be attached in read-write or read-only mode:** another VM has the drive attached.  Shut that VM down or detach the drive.
- **You no longer have access to this drive or drive deleted:** remove the drive from the configuration.
- **Drive is shared with you in read-only mode:** you need read-write access to a drive the configuration attaches read-write.

If the VM fails while starting, the task shows "Failed at" with a reason, such as the home drive being attached elsewhere or not shared with you, or exceeding your team's core or memory limit.  See [Connect and Access](https://ticrypt.com/docs/user-guide/virtual-machines/connect-and-access) for the full list.

> **TO CONFIRM WITH THE SYSADMIN:** BU's team quota values, and who to contact for a quota increase.

---

**Q: I transferred a folder from the Vault to a VM and the transfer finished, but the task shows warnings like "Skipping ...: the VM project (...) is not the same as or a descendant of the file project (...)".  What does it mean?**

The files are tagged with a project, and the VM is in a different project.  tiCrypt only copies a project-tagged file to a VM whose project is the same as, or a descendant of, the file's project.  Each file that fails this check is skipped, with one warning per file.

For example, transferring the folder `mghpcc20260529b` (tagged **rcs-ys1**) to the VM `ys-testvm1` (project **rcs-app1**) ended like this:

- The task in the **Tasks** panel shows the transfer name, for example "Transferring from Vault to ys-testvm1", the folder name and **2 warning(s)**.
- Opening the task shows the banner **Finished with 2 warnings (listed below)**, followed by the versions (frontend, backend, Connect).
- The log lists one line per skipped file, with a timestamp:

```
Skipping /mghpcc20260529b/1154.jpg (663.8 KB): the VM project (rcs-app1) is not the same as or a descendant of the file project (rcs-ys1)
Skipping /mghpcc20260529b/1162.jpg (949.3 KB): the VM project (rcs-app1) is not the same as or a descendant of the file project (rcs-ys1)
```

The task ends as **finished with warnings**, not as failed, so a transfer that copied nothing can look like a success.  The skipped files are **not** copied.  The destination folder is still created: in this example `mghpcc20260529b` appeared on the VM's drive, but it is empty (the transfer window shows "Empty Directory").  This leftover empty folder is unexpected, because nothing from a rejected transfer should be left on the drive; treat it as a known issue and delete the empty folder if it is in the way.  Use **Filter logs** to find the lines, or **Download full logs** to save them.

![Transfer task finished with 2 warnings: each skipped file is listed with the project mismatch message](images/transfer-project-mismatch-warnings.png)

![The destination folder on the VM is empty after the transfer](images/transfer-project-mismatch-empty-folder.png)

**What to check:**

- **The file's project.**  In the Vault, the **Project** column shows the tag on each file or folder.
- **The VM's project.**  The project tag is shown next to the VM's name in **Virtual Machines**.
- **Which side is wrong.**  If the data belongs to another project, transfer it to a VM in that project.  Do not retag the data just to make a transfer work, because the tag is what keeps the data inside its project.  If the tag itself is wrong, ask the project manager or an admin to correct it.

> **OBSERVED ON:** ys-testvm1 with tiCrypt versions F 2.19.4 / B 3.16.5 / C 4.1.3 (8 December 2026).  *(To confirm: who can change a file's project tag at BU; whether BU uses descendant projects.)*
> **TO CONFIRM WITH THE SYSADMIN:** BU's team quota values, any device (GPU) quotas, and who to contact for a quota increase.

---

**Q: The tiCrypt application is running but the VM connection isn't working. I see the VM listed with a red status indicator.**

When attempting to connect, the connection stalls indefinitely and does not complete. Restart the local machine, reopen the tiCrypt application and try to connect to the VM.

---

## Slurm Jobs

**Q: What compute resources are available on TiCrypt?  Are GPUs available?**

To Be Answered

**Q: The vendor documentation says there is no `module load`. Can I use `module load` on the BU VMs?**

Yes.  The vendor's [Slurm Jobs](https://ticrypt.com/docs/user-guide/virtual-machines/slurm-jobs) page says tiCrypt VM images have no module system, but BU images support modules.  The software modules are provided on a read-only shared drive that is attached to every VM.  Run `module avail` to see which modules are available and `module load <name>` to load one, as in our [R example](./examples/R/test_r_module.sh).

---

**Q: My Slurm job is not submitting. How do I troubleshoot this issue? (Common Slurm issues)**

To Be Answered

> **How to build this answer:** Collect real submission failures seen on tiCrypt — the actual error message plus the directive or condition that caused it — and write tiCrypt-specific guidance from those examples, rather than reproducing generic Slurm troubleshooting advice.

Reference material already in this repo:

- [SGE / Slurm Job Submission Directives](./doc/slurm/sge-slurm-job-directives.md) — includes a `tiCrypt support` column. Several resource directives are marked **No** (`--mem-per-cpu`, `--cpus-per-task`, `--nodes`/`--ntasks-per-node`), and array jobs are noted as only completing their first task on the POC VM.
- [SGE / Slurm Job Environment Variables](./doc/slurm/sge-slurm-env-variables.md)

---

## BU Deployment Specifics & Limitations

**Q: Can users connect the File Transfer Hub to external cloud storage (S3, Google Drive, etc.)?**

No, the transfer tools are currently disabled.

---

## Policy

**Q: Are there restrictions on what machine I can use to access tiCrypt? For example, should I only use a BU-owned machine, or is a personal laptop OK?**

To Be Answered

---

**Q: What software is allowed to be installed on the VMs? Are Singularity or Docker containers allowed?**

To Be Answered

---

## RCS Support

**Q: If a researcher needs help troubleshooting a workflow on tiCrypt, can the RCS team request screenshots of the issue or error messages via ServiceNow or email?**

Yes — screenshots of issues and error messages can be requested via ServiceNow or email. However, be careful not to expose sensitive data; avoid requesting screenshots that show open data files. *(Answered by Katia Bulekova, 2026-05-12)*

---

**Q: Is a Zoom call with screenshare allowed for troubleshooting?**

Yes. *(Answered by Katia Bulekova, 2026-05-12)*

---

**Q: Can the RCS team "beuser" (impersonate) a researcher's account to assist with troubleshooting?**

No. Only members of a project have full access to that project's data and VM. Everyone else — including the Appsteam and members of other projects — are considered "outsiders" and will not have access. Each project has its own VM accessible only to its members. *(Answered by Katia Bulekova, 2026-05-12)*

---

## Apps Team

**Q: How can I determine what version of key components of ticrypt are installed on our system?**

**VM Controller:** open the VM, then **VM Settings and Details > Overview**.  The header shows the **VMC version** (only for a running VM, and it can differ between VM images).  See [VM Advanced](https://ticrypt.com/docs/user-guide/virtual-machines/vm-advanced).

The Connect Application will have the version numbers for **Front End**, **Back End**, and **Connect Application** as defined in the [TiCrypt Doc](https://ticrypt.com/docs/user-guide/account/connect-application/#check-which-versions-you-are-running).  On the login page, the same line shows **f** (front end), **b** (back end) and **c** (Connect).  Hover over **b** to see the back-end address.  Quote all three when reporting a problem.


**Q: How does software installed on the staging VM become available on other users' VMs?**

**Module deployment topology on tiCrypt:**

- **Staging VM** (`aa-scc-testvm1`, set up by a tiCrypt administrator) is where the RCS team installs/updates modules — changes are visible immediately there.
- **User VMs** (e.g. a tiCrypt project PI's) only get a copy of the module tree, and it **lags behind staging** — they are not live-synced.
- **Propagation is manual:** pushing a module update from staging to a user's VM requires asking a **tiCrypt administrator** to do it.
- **Why:** software on staging will eventually need to pass a **security vetting process** before being pushed to user VMs. Who runs that process and what it covers is still undecided.
