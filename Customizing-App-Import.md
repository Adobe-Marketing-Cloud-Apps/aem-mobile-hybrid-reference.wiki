Any Cordova project can be zipped and imported into AEM as long as a few conventions are followed.

## Archive Format (ZIP)

* archive can contain any number of top level directories
  * eg. repo-name/branch/config.xml
* common Cordova/PhoneGap project structure must be followed
  * https://github.com/apache/cordova-cli#project-directory-structure
* archive can only contain one 'www' directory
  * the import process will determine where the app root is based on the location of the 'www' directory
* archive can only contain one 'config.xml'
  * the 'config.xml' can either be in the 'www' directory or in its parent directory
  * if a 'config.xml' is not found or it is not in one of the above locations an error will occur\
* archive cannot contain plugins or platforms directories
  * only import configuration and web content to AEM
*  use import operation OSGI config to exclude files in ZIP and to determine what contents should be copied to Assets vs. `/content/mobileapps`

## Import Operation Configuration
The upload operation used during an app import can be configured to suit specific requirements.
*Persistent Identity*: com.adobe.cq.mobile.platform.impl.operations.MobileAssetUploadOperation
### Exclusion Pattern
A regular expression to indicate what file patterns should be ignored during import.
* eg. ^(__MACOSX.*)|(.*\.DS_Store)$
### Asset Mime Types
A list of mime types that will be extracted to the app asset path instead of under the app instance.
* eg. ["image/jpg", "image/jpeg", "image/png"]

## Config Extensions
Some additional properties can optionally be added to the root config.xml element of a PhoneGap app to assist with the import process.
*XML Namespace*: xmlns:cq="http://www.day.com/jcr/cq/1.0"
### App Name
* the node name for the app's group
* attribute name: cq:appName
* default: app name or archive name
* eg. 

Template Path
cq:templatePath
the path to the app template that should be used during app creation
default: /libs/mobileapps/phonegap/templates/app-hybrid
Asset Path
cq:assetPath
root DAM location to extract assets
default: /content/dam/mobileapps
Asset Title
cq:assetTitle
title to give DAM assets folder
default: 
