## Local Setup

Open the solution project in your IDE of choice and install the
dependencies and resolve the project using 
`dotnet restore SubathonManager.sln`

When you build and run locally through your IDE, 
you should be running `SubathonManager.UI` as the main project.

## Design

The design is documented in this [drawio diagram](docs/SubathonManager%20Design.drawio). Right-click the link and select "save lined content as" to download.

You can view renders of the diagram [here](Design).

It contains the overall flow, flow per service, db organization, enums, config, and websocket data.

If you make any new changes that require updates to the design, detail them in your pull requests such that we can update it in the source.

## Issues and Feature Requests

Please submit a github issue if you have a bug or feature request. 

For bugs, if requested, you may be asked to attached a logfile as well,
which you can get from opening the data folder from the settings page, 
and going to the logs directory.

Please check if an issue or feature request exists similar to yours before submitting!

## Pull Requests

For all pull requests, they must tie to an issue or enhancement before they will be reviewed.

For fixes or new features, please describe in detail use cases or situations your changes will affect and, if possible, provide screenshots or recordings of said change.

Maintainers will review all PR's prior to merging.

## New Widget Presets

If you are submitting a new preset to include, please make sure your PR *only* includes net-new files in the presets folder.

Ideally, if you make your own preset widget(s), that you would like to share freely, you can have them in your own repo and link to this project.

We would like to have a diverse set of presets in the base project, 
but also want to avoid bloating it for users. Eventually,
we may create a list of overlays linked within the wiki here. 
So submit an issue or discussion for these! We'd love to see them.

## External Services

We support external services that are not native to be integrated into the Subathon Manager.

Specifically, external commands, ExternalDonation's, and ExternalSub's.

### External Commands

`POST /api/data/control`

```json
{
    "user": "name", // string, optional. Defaults to "External"
    "command": "CommandName", // string, must match a SubathonCommandType Enum Name. Required.
    "message": "", // string, command parameters or empty - required.
    "type": "Command" // required
}
```

The commands will be processed through the CommandService, so formatting for `message` parameters will be the exact same as if it were from a Twitch or Youtube Chat command. See [Usage - Commands](Usage#chat-commands) for details.

### ExternalDonation

`POST /api/data/control`
```json
{
    "user": "name", // string, optional. Defaults to "External"
    "currency": "USD", // string. any valid 3 char currency code. Required.
    "amount": "12.34", // float as string. Required.
    "type": "ExternalDonation", // required
    "id": "5fa57900-a69d-4944-9ff1-64c25801fb62" // guid. optional - if you want to persist a unique guid from your service.
}

```

External donations are accepted and will follow the configuration value for seconds/points per dollar unit of default currency after conversion. Exception to configuration value will be certain overrides, such as KoFiDonation.

`user` of "SYSTEM" will treat it as a Simulated event source instead of External.

### ExternalSub

`POST /api/data/control`
```json
{
    "user": "name", // string, optional. Defaults to "External"
    "amount": 1, // int, optional. Default 1. This is number of "subs". Like if it were a mass gift of subs.
    "value": "Tier 1", // string, optional. Will be used for logging and informational display reasons. If empty, will be "External".
    "seconds": 60, // int. Required. Can be 0. How many seconds should this event add?
    "points": 1, // int. Required, Can be 0. How many points should this event add?
    "type": "ExternalSub", // required
    "id": "5fa57900-a69d-4944-9ff1-64c25801fb62" // guid. optional - if you want to persist a unique guid from your service.
}
```

External subscriptions or memberships are accepted. They will require (unless exception, such as KoFiSub override) seconds to add and points to add to be supplied, as no in-app configuration exists. It will be affected by active multipliers.

`user` of "SYSTEM" will treat it as a Simulated event source instead of External.