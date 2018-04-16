Hi My name is Pradeep Mathew. This is a quick cheat sheet on How to download and install GIT on your local pc.

1. Download Git for Windows
2. Install under D:\Git
Open Git bash
$git-config --list
$git config --global core.symlinks "false"
$git config --global core.autocrlf "false"
$git --version (to check version)
$git config -l
$git status
3. Create an empty folder with the name ".ssh" in C:\Users\<your s-number>\ if it does not exist (Might need to use "MKDIR" in the DOS prompt)
4. Open Git Bash and type in "ssh-keygen -t rsa" and hit enter
5. Git Bash will ask you the following: "Enter file in which to save they (/h/.ssh/id_rsa). Type in the following: "C:\Users\<your s-number>\.ssh\id_rsa" and hit enter
6. There is no passphrase so hit enter to carry on to the next step
7. A public key should be created.
8. Open the following directory C:\Users\<s-number>\.ssh\ and open the file id_rsa.pub in notepad. Copy all contents.
9. Open the link - http://chuck/login?next=http%3A%2F%2Fchuck%2Fprojects%2FDMS%2Frepos%2Fai_inbound_features%2Fbrowse and enter your Confluence Credentials.
10. Go to Manage Account and click on SSH Keys
11. Click on Add Key and paste they key (Ensure no additional space is appended to the end of string) from the id_rsa.pub file you earlier copied.
12. Click on Repositories>DMS / ai_inbound_features
13. Click on Clone and copy the SSH field value and pastein notepad for later use in Git Clone 
14. Go to Control Panel>System>Advanced system settings. In the Advanced tab, click on Environment Variables. 
In the System variables, click New and add new variable. 
Variable name: HOME and Variable value: C:\Users\<your s-number home folder>. 
Restart DOS Command Prompt if opened. NOTE: This is required for Git Clone to work properly below.
15. Open cmd and cd to the D:\tools\  (This is for the destination/check-out location of the repository)
16. Enter "git clone" and paste the SSH field value (From earlier step in Stash. e.g. ssh://git@chuck:7999/dms/ai_inbound_features.git) by right clicking and then hit enter. If all goes well, a ai_inbound_features folder will be created in the tools directory
