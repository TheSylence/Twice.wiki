# I couldn't choose an install folder. Where are the files?
Twice uses [Squirrel.Windows](https://github.com/Squirrel/Squirrel.Windows) for installing and updating the app. This has some advantages:
- You don't need to have administrator rights to install the app
- You will always have the latest available update installed

The downside however is the location where Twice will be installed cannot be changed. (Well technically it can but it involves working with hard links and should not be necessary for most users)

## Application files
The application itself is stored in *%localappdata%\Twice*. If you want to reinstall, simply delete this folder (your settings are stored in a different location)

## Configuration files
Your configuration is stored in *%appdata%\Twice*. When you delete these files you restore the default settings and all connected accounts have to be reconnected.

### Is my data safe?
The *accounts.json* contains information about every connected account. These information include:
- Name of the account
- Url of the profile image
- Id of the account
- Access tokens for twitter

The access tokens are encrypted using the [Windows Data Protection API](https://en.wikipedia.org/wiki/Data_Protection_API). This means the data can only be decrypted with your Windows User Account. (Not even the developers can extract these data).
So yes, your data is safe.