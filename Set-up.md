This is a simple guide on how to set up Plexcord. Before we get started, there are a couple of things you need to make sure you have ready.

## Prerequisites

Make sure you have the following:
- [Nodejs](https://nodejs.org) installed and working on your computer (I'd recommend the latest version);
- [Git](https://git-scm.com) installed and working on your computer;
- access to a terminal/command prompt;
- a Discord account, and a Discord desktop app installed;
- a [Discord app client](https://discord.com/developers) if you wish to use your own;
- an active [Plex Pass](https://plex.tv) subscription.

## Cloning the Repository

Now we need to clone the repository using the Git command line. If you're more comfortable downloading a ZIP file or using another Git client, go ahead. This is the guide for using the command line.

1. Create a folder for the Plexcord files. This can be anywhere, but it might be ideal to keep it somewhere easily accessible.
2. Open a command prompt or terminal window pointed to the folder you just created.
3. Run the following command:
```
git clone https://github.com/htbrown/plexcord.git .
```
This will clone the contents of this repository into the folder the command prompt or terminal has been pointed towards.

## Configuration

Following that we need to configure Plexcord.

1. Start by copying the file called `config.example.js` and naming the copy `config.js`.
2. Open up the copied file in your chosen text editor (I'd recommend something like [VS Code](https://code.visualstudio.com), but Notepad also works).
3. Modify the file to your needs, referring to the Configuration page for help.

## Plex Set Up

Once again, because this program relies on Plex webhooks, it requires Plex Pass.

Head over to your [Plex webhooks settings page](https://app.plex.tv/desktop#!/settings/webhooks) and create a new webhook.
The address depends on your Plex Media Server set up:
- if your PMS is running on the same network as the machine running Plexcord, you can use `http://local-ip-here:64/webhook` as your URL, depending on what you have set for the port;
- if your PMS is running on a separate network, you will need to port forward the port set in the config (usually 64) and use `http://public-ip-here:64/webhook` as your URL, depending on what you have set for the port.

If you need to find your public IP address, you can do by googling `what's my IP`.

If you need to find your local IP address, you can either look on your router's dashboard or, if you're on Windows, open a command prompt, type in `ipconfig` and look for your IPv4 address.

## Nodejs Set Up

Now, back on the terminal/command prompt pointed at the folder containing Plexcord's files, run the following command:
```
npm i
```
This will install all the dependencies listed in package.json.

## Final Things

You're now ready to run Plexcord! In your terminal/command prompt pointed at the folder containing Plexcord's files, run the following command to start the rich presence:
```
node .
```
***You can use [PM2](https://pm2.keymetrics.io/) to keep Plexcord running and open it at start up.***