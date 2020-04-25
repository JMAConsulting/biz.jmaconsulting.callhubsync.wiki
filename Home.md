# CallHub Do not call list sync

This extension does a one way sync of all the do not call lists present in CallHub to CiviCRM.

## Instructions for installation

1. As part of your general CiviCRM installation, you should set a CiviCRM Extensions Directory at Administer >> System Settings >> Directories.
2. As part of your general CiviCRM installation, you should set an Extension Resource URL at Administer >> System Settings >> Resource URLs.
3. Navigate to Administer >> System Settings >> Manage Extensions.
4. Beside CallHub Do Not Call list Sync click Install.

## How to use

1. Log into your [CallHub Account](https://app.callhub.io/login/) 
2. Generate your CallHub API key by clicking on your profile on the top right hand corner and selecting Settings from the dropdown that appears.
3. Navigate to the API key tab and click on generate API key.
4. Save this API key to a safe place to be used later.
5. [WIP - Create user interface for saving the API key]
6. The extension should perform a daily task to update all contacts in CiviCRM with the do not call privacy option, based on if they are present in a do not call list on CallHub.