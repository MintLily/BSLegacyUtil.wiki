Welcome to the BSLegacyUtil wiki!

# Heads Up!!
You'll need to install the [.NET Core v5.0.10+ Runtime](https://dotnet.microsoft.com/download/dotnet/thank-you/runtime-5.0.10-windows-x64-installer) and [.NET Runtime v3.1.16+ Runtime](https://dotnet.microsoft.com/download/dotnet/thank-you/runtime-3.1.16-windows-x64-installer) libraries before using this utility.<br />
You can download that exe here: https://dotnet.microsoft.com/download/dotnet/thank-you/runtime-5.0.10-windows-x64-installer


# Introduction
Upon opening the application, you are greeted with 5 options. They are as follows:<br>
* [[1](#1-downloading-beat-saber)] Download a version of Beat Saber
* [[2](#2-installing-to-your-games-directory)] ~~Install to default Steam directory~~
* [[3](#3-modding-your-installed-beat-saber)] Mod current install
* [[4](#4-converting-the-songs)] Convert Songs
* [[5](#5-playing-the-game)] Launch Game from App

## [#1]: Downloading Beat Saber
Upon selecting this option will be greeted with a list of available versions you can downgrade to
![Option 1](https://mintlily.lgbt/img/upload/BSLegacyUtil_m7J1rufdV2.png)<br>
We then will ask you to log into your steam account _`We do not log or keep any sensitive information about you or your account`_<br>
Username is your account name _and **NOT** your display name_<br>
We do not censor the password, _Please never share your password with anyone._ _`We are not responsible if you share your password to anyone in the form of, screen sharing, screenshots, screen capture, etc.`_<br>
If your account is protected by Steam Guard, the app will ask you before proceeding with the download.<br>
![Option 1.1](https://mintlily.lgbt/img/upload/BSLegacyUtil_svmxkcc6IV.png)

## [#2] Installing to your game's Directory
~~Upon selecting this option or continuing from selecting your specified version, it will ask you if you'd like to install the game into your default or current Directory of where Beat Saber is installed~~<br>
**This was removed due to steam always auto-updating the game and causing frustrations within the community.**

## [#3] Modding your installed Beat Saber
Upon selecting this option, we will attempt to mod your game<br>
Game Versions > 0.13.2 we will mod it manually with IPA that comes with the installed package<br>
Game Versions <= 0.13.2 The provided [ModAssistant](https://github.com/Assistant/ModAssistant) application will open. Here you can select what plugins you would like installed<br>
Game Version 1.11.1 We have extra plugins [here on our website](https://bslegacy.com/plugins) that aren't provided with ModAssistant

## [#4] Converting the songs
If you have songs built for the newer format,  _i.e. version 1.0.0 and above_, Option 4 will *un*convert those songs so that you can play them for the older versions of Beat Saber<br>
![Option 4](https://mintlily.lgbt/img/upload/BSLegacyUtil_GKyIrLgDCZ.png)

## [#5] Launching the Game
You can launch the game from this Utility **without** the need to moving the game into your Steam Install.<br />
Simply press option **5**, the utility will ask you three questions:
* Run in Oculus Mode? (Run without SteamVR in Native Oculus)
* Run in verbose Mode? (BSIPA Debug Mode)
* Run with fpfc? (Desktop, non-VR control)
<br />
<img alt="Option 5" src="https://mintlily.lgbt/img/upload/BSLegacyUtil_PqPTxk1aNy.png" />
<br />
From the picture above, pressing enter after the FPFC question, the game will launch with your desired settings; All without the need of moving the install into your steam directory and it being auto-updated again.