# Purpose
Script is prepared to automatically build and deploy Dynamics NAV app developed in AL language. Script allows to (in order of processing):
* Pull latest version from Git repository
* Uninstall and Unpublish App in Dynamics NAV
* Change version of Application in App.json
* Publish and Install Application in Dynamics NAV
* Push app.json file with newest version to Git repository

# Script Setup

This section described necessary setup for running the script.

## NAV Setup

### `$ServerInstance` 
Setup is mandatory. Describes the Dynamics NAV Server Instance. It is a must to be able to uninstall, install, publish and unpublish the app.
<br /><br /> For example: <br /> <br />
`$ServerInstance = 'DynamicsNAV110'`

### `$AppName`
Setup is mandatory. Describes the application name. It is a must to be able to uninstall, install, publish and unpublish the app. It should be the same as in app.json file in AL project
<br /><br /> For example: <br /> <br />
`$AppName = 'ALProject1'`

## Folders Setup

### `$ProjectName`
Setup is mandatory. Describes name of project which is used in Visual Studio Code (folder which contains the files). This parameter is used to prepare the Application file to publish it in Dynamics NAV
<br /><br /> For example: <br /> <br />
`$ProjectName = 'ALProject1'`

### `$FolderForRepository`
Setup is mandatory. Defines folder where is placed the project (without project name). If project is pull from git repository this folder must exist but should be empty  
<br /><br /> For example: <br /> <br />
`$FolderForRepository = 'C:\MyALProjects\'`  
<br />or<br /><br /> 
`$FolderForRepository = 'C:\FolderWherePullFromGit\'` 

### `$OutputPathForApp`
Setup is mandatory. Defines where the application file should be built and stored. It can be the same value as `$FolderForRepository` setup 
<br /><br /> For example: <br /> <br />
`$OutputPathForApp = 'C:\MyALProjects\'`  
<br />or<br /><br /> 
`$OutputPathForApp = 'C:\FolderWherePullFromGit\'` 

## Git Setup

### `$GitRepositoryPath`
Setup is not mandatory. It is needed only if pull from git repository is switch on.  Describes the url where the git repository is stored<br /><br /> For example: <br /> <br />
`$GitRepositoryPath = 'https://github.com/mynavblog/PowerShell-for-NAV'`

### `$BranchName`
Setup is not mandatory. It is needed only if pull from git repository is switch on.  Describes the branch which need to be pulled<br /><br /> For example: <br /> <br />
`$BranchName = 'master'`

### `$CommitDescription`
Setup is not mandatory. It is needed only if pull from git repository is switch on and change application version is switch on.  Define description which will be added to Commit after app.json file will be changed and updated on repository. To the value will be added version value<br /><br /> For example: <br /> <br />
`$CommitDescription = 'Version change to '`

# Script Options

Script options allows to switch on and switch off parts of the script. Options can run separately if needed (if not specify below)

### `$UnpublishAppBefore`

### `$PublishApp `

