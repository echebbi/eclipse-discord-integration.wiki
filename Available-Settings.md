Discord Rich Presence for Eclipse IDE comes with many settings allowing to customize the information shown in Discord.

## Global Preferences

Global Preferences are applied for any project located in Eclipse workspace. To access them:

1. Open Eclipse Preferences (`Window` > `Preferences`)
2. Open the `Discord Rich Presence` page

<div align="center">
  <img alt="Screenshot of the Discord Rich Presence page" src="https://github.com/KazeJiyu/fr.kazejiyu.io/blob/master/repos/eclipse-discord-integration/global-preferences.jpg"/>
  <sub><p>Discord Rich Presence <i>page in Eclipse Preferences</i></p></sub>
</div>

The checkboxes can be checked / unchecked in order to select the information shown in Discord. Click `Apply` to persist the changes and update Discord.

## Project-scope Preferences

Sometimes, one may want information about a personal project not to be displayed in Discord. To this end, each project can be parameterized with custom preferences. To access it:

1. Right-click on the project > `Properties`
2. Open the `Discord Rich Presence` page

<div align="center">
  <img alt="Screenshot of the Discord Rich Presence page" src="https://github.com/KazeJiyu/fr.kazejiyu.io/blob/master/repos/eclipse-discord-integration/project-preferences.jpg"/>
  <sub><p>Discord Rich Presence <i>page in project Properties</i></p></sub>
</div>

## Preferences scope

By default, Global Preferences are used. In order to specify project-specific preferences, `Use project settings` must be checked.

## Display

Sometimes, the name of the Eclipse project is not suitable to be shown in Discord. In such a situation, the `Name displayed for project` label can be filled in order to choose a custom name.

For instance, given a project called `fr.kazejiyu.discord.rpc.integration`, one can type `Discord Rich Presence for Eclipse IDE` so that Discord will show _Working on Discord Rich Presence for Eclipse IDE_ instead of _fr.kazejiyu.discord.rpc.integration_.

## Privacy

As in Global Preferences, the checkboxes can be checked / unchecked in order to select the project-relative information sent to Discord.