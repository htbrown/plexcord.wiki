This page shows you all there is to know about configuring Plexcord.

## Sample Configuration

You should have already copied the included file called `config.example.js` to a new file called `config.js`. The sample configuration looks like this:
```js
module.exports = {
    port: 64,
    clientIds: [],
    user: "username",
    discord: {
        clientId: "810213130453778473",
        icon: "plex"
    }
}
```

## Configuring

This section shows you the different options available in the configuration file and what goes where.

| Config        | Description           | Example  |
| ------------- | --------------------- | -------- |
| port          | The port for Plex to send the webhook to. | `64` |
| clientIds     | The UUIDs of clients Plexcord should react to. If left empty, Plexcord will react to all clients.|   `["9h231p8ft53k634eontf4utmxwl", "9as92hdl4sdr2ksnd3jfdn"]` |
| user          | The user that Plexcord should display activity for.|`htbrown`|
| discord.clientId | The client ID of the Discord application shown in the rich presence. | `810213130453778473` |
| discord.icon  | The name of the large icon shown, specified from the resources on the Discord developers page. | `plex` |

## Discord

### Default

If you would like to use the original Plexcord Discord application, feel free to use the client ID and icon already in your configuration file.

You have two options for the icon, though:
- `plex` shows the regular Plex logo;
- `plexamp` shows the Plexamp logo.

### Custom

You are able to use your own custom Discord application with Plexcord. You must take a couple of things into account when doing so:
- if you would like play/pause functionality to work correctly, make sure you have two icons: one called `play` and one called `pause`.

To do this, [create a Discord application](https://discord.com/developers) and use the details from there. You can use custom images for the large image by changing the `discord.icon` setting in your configuration.
