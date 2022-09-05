

# Path Structure
Path can be a very complex but in order to have the flexibility to be able to exchange/convert and work with any workflow, it can be divided into sections:

> <span style="color:#ae5d1a">{**Root**}</span>/<span style="color:#2757c8">{**AssetType**}</span>/<span style="color:#3f7627">{**AssetContainer**}</span><span style="color:#351d72">{**AssetName**}</span>/<span style="color:#920008">{**AssetSpace**}</span>/<span style="color:#bb8f23">{**Asset**}</span>

eg.

> <span style="color:#ae5d1a">**D:/Projects/OneRoom**</span>/<span style="color:#2757c8">**Character**</span>/<span style="color:#3f7627">**Enemies/Zombies**</span>/<span style="color:#351d72">**Office_boy**</span>/<span style="color:#920008">**Rig**</span>/<span style="color:#bb8f23">**Office_boy_007.ma**</span>

> <span style="color:#ae5d1a">**D:/Projects/OneRoom**</span>/<span style="color:#2757c8">**Environments**</span>/<span style="color:#3f7627">**Props**</span>/<span style="color:#351d72">**Pistol_Ammo**</span>/<span style="color:#920008">**Model**</span>/<span style="color:#bb8f23">**Pistol_Ammo_003.ma**</span>


## Root
Root is the directory of the project; by removing it, it converts from an absolute path to a relative path. And it can be simply used to organise/reorder/move the whole entire project.

## AssetType
Not To overwhelm a folder with a list of assets; **AssetType** is to categorise and organise the assets.

> **Note:** the main purpose of this is to organise the assets and reduce the processing time.

## AssetName
Hold the name of the **Asset**.

## AssetContainer
Contains **AssetName** with/without a list of hierarchies that have no purpose other than organising a group of assets.

> **Note:** there is no limit to steps of the hierarchy.

## AssetSpace
It holds the workspace of a specific application.

## Asset
Files of that application.

# HandFree Project Metadata (.hfp)

```json
{
    "Work_directory": "",
    "Publish_directory": "",
    "Project": "",
    "AssetTypes": {},
    "Version": ""
}
```

**Work_directory:** Path of local WorkDirectory.  
**Publish_directory:** Path of PublishDirectory.  
**Project:** Name of the project.  
**AssetTypes:** Dictionary of AssetTypes with their own AssetSpaces and Workspaces.  
```json
{
    "AssetSpace": "",
    "Workspace": "",
}
```
**Version:** version of the project metadata

e.g.

```json
{
    "Work_directory":"D:/Projects/OneRoom",
    "Publish_directory":"E:/Publish/OneRoom",
    "Project":"OneRoom",
    "AssetTypes": {
        "Characters": [
            {
                "AssetSpace": "Model",
                "Workspace": "Maya"
            },
            {
                "AssetSpace": "Rig",
                "Workspace": "Maya"
            }
        ],
        "Environment": [
            {
                "AssetSpace": "Model",
                "Workspace": "Maya"
            }
        ]
    },
    "Version":"1.0"
}
```

# HandFree Publish Metadata (.hfpub)

```json
{
    "AssetType": "", 
    "AssetName": "", 
    "AssetContainer": "", 
    "AssetSpace": "", 
    "Version": 0, 
    "Logs": {}, 
    "HandFree Version": ""
}
```
**AssetType**, **AssetName**, **AssetContainer**, and **AssetSpace** are similar as explained in Path section.  
**Version:** It holds the total versions including variants  
**Logs:** It holds all the variants and their publish history  
```json
{
    "User": "", 
    "Description": "", 
    "Record": "", 
    "WorkFiles": [], 
    "PublishFiles": [], 
    "Variant": "", 
    "Version": 0, 
    "Application": ""
}
```
**User:** Name of the user  
**Description:** Description of publish  
**Record:** Date and Time of publish  
**WorkFiles:** List of workfiles  
**PublishFiles:** List of publishfiles  
**Variant:** Name of the variant  
**Version:** Version of Variant  
**Application:** Name of application  
**HandFree Version:** Version of publish metadata

e.g.

```json
{
    "AssetType": "Characters", 
    "Version": 0, 
    "Logs": {
        "Office_boy": [
            {
                "Description": "Final rig setup.", 
                "Record": "2022-03-31 17:34:05.992000", 
                "PublishFiles": ["Office_boy_001.ma"], 
                "Variant": "Office_boy", 
                "WorkFiles": ["Office_boy_007.ma"], 
                "Version": 1, 
                "User": "Bernard", 
                "Application": "Maya 2020"
            }
        ]
    }, 
    "AssetName": "Office_boy", 
    "AssetContainer": "Enemies/Zombies", 
    "AssetSpace": "Rig", 
    "HandFree Version": "2.0"
}
```