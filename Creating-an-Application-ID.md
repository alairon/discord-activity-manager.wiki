This page is a walkthrough on using the Discord Developer Portal to create and manage application IDs.

Head on over to the [Discord Developer Portal](https://discord.com/developers) and sign in if prompted.

## Main Portal
![MainPortal](docs/MainPortal.png)
When you first enter the [Developer Portal](https://discord.com/developers), you will be directed to the Applications Page, as indicated on the top-left side of the page.

The page will show any applications that you have created on the bottom section, and can be selected if that is the game you want to use. However, if you need to create a new application, click on the "New Application" button on the top right of the page.

## Applicable Settings
![applicableSettings](docs/applicableSettings.png)
After navigating to the desired application, we are only concerned with the "[General Information](#general-information)" and "[Rich Presence](#rich-presence)" sections, as indicated on the image. 

### General Information
![GeneralSettings](docs/GeneralSettings.png)
This is the section that contains the core information that Discord uses for an activity.

There are three fields that you should keep note of:

#### **Application ID**
The unique core numeric identifier that Discord uses to know what game to broadcast. You will need this value in order to do anything with the Activity Manager

#### **Name**
This is the name of the game that gets displayed to other users when you broadcast an activity. The name cannot be manipulated within the Activity Manager and must be modified from the Developer Portal. For example, if you need to have multiple localized names for games, you will need to create two separate applications: one for each localized name

#### **App Icon**
The default icon that will be shown to users when there isn't any Rich Presence data available. 

In the Activity Manager, this icon will be used when using the "simple" editor, or when the user does not fill out any of the rich presence fields from the "Rich Presence" editor. 

In our example application shown above, other users will see the "A" icon. 

![Activity with an "A" app icon](docs/AppIcon.png)

Note that not having an icon configured will cause Discord to show a generic question block for the icon (seen below)

![Missing Icon](docs/NoIcon.png)

### Rich Presence
The Rich Presence section allows users to include additional information and images that other users can use to enhance their activity status. 

![RPC1](docs/RPC1.png)
The Invite section is **not** used by the Activity Manager and we will ignore this section. In our example, other users will never see the "B" icon as shown in this image.

![RPC2](docs/RPC2.png)
The Rich Presence Assets are the icons that users will see when Rich Presence is used. These icons are all lowercase, but the spelling must be correct when configuring this in the Activity Manager in order for an icon to be shown. In the example application, there are two image keys that we can use: `c` and `d`.

![Correct Config](docs/RPCImageKey.png)
![Results](docs/RPCImageKey2.png)

If an incorrect or invalid key is provided while using rich presence, anyone that views the user's profile flyout not see any icon, even if one is set in App Icon from the General Information page.

![Incorrect Config](docs/IncorrectKey1.png)
![Incorrect Result](docs/IncorrectKey2.png)
