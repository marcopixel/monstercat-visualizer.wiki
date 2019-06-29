**Spotify is no longer directly supported by Rainmeter** because of an internal change of the desktop application which no longer allows to get metadata directly from the application anymore. This guide will help you to regain that functionality on the desktop client with the help of two tools ([WebNowPlaying](https://github.com/tjhrulz/WebNowPlaying) & [spicetify-cli](https://github.com/khanhas/spicetify-cli)) created by fellow Rainmeter members [@tjhrulz](https://github.com/tjhrulz) and [@khanhas](https://github.com/khanhas). 

## Requirements
* Spotify Desktop (not the Windows Store version)
* Rainmeter skin with WebNowPlaying support
* Basic reading skills

## Installation

Open **Powershell** from the start menu or by pressing <kbd>WIN</kbd>+<kbd>R</kbd> and then entering `powershell`.

Enter the following command:

```bash
Invoke-WebRequest "https://raw.githubusercontent.com/khanhas/spicetify-cli/master/install.ps1" | Invoke-Expression
```

INFO: You might get an error regarding "Internet Explorer Engine", simply launch IE once and then you can download it.

This will install **[spicetify-cli](https://github.com/khanhas/spicetify-cli)** on your machine which we need to get access to Spotify. With this program you can also modify the design of Spotify, add new features and more but for our purposes, we will just enable the **[WebNowPlaying](https://github.com/tjhrulz/WebNowPlaying)** extension and disable all customizations.

Now you have to enter 

```bash
spicetify
```

to initialize the application and then enter

```bash
spicetify config extensions webnowplaying.js
```

to enable the **WebNowPlaying** extension in the config. This will add the required Javascript code to the Spotify application which essentially acts as a **bridge between Spotify and Rainmeter** and allows us to communicate with the app.

If you don't want the design customizations ([example screenshot](https://camo.githubusercontent.com/558d705a70e390b8b465c3f97d6276cf36e16efa/68747470733a2f2f692e696d6775722e636f6d2f3765694b64316b2e706e67)), you can disable them with this command:

```bash
spicetify config inject_css 0 replace_colors 0
```

To finish the installation, enter the following command to backup the **Spotify** application data and apply the changes made by **spicetify-cli**:

```bash
spicetify backup apply
```

After applying, **Spotify** should restart and it should work instantly.