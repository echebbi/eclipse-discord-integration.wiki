Once the plug-in is installed on Eclipse IDE (and after a restart), Discord Rich Presence should be immediately available.

Work as usual: open files, modify it, and see how Discord automatically updates itself in order to show to the world what your working on!

> **Note**: you may notice that Discord can take up to 15s before updating. Unfortunaly, this setting is server-side: Discord limits how fast the Rich Presence can be updated, and we have no way to change this.

## Deactivate Discord Rich Presence

Once the plug-in is installed, Discord Rich Presence is automatically started on Eclipse startup. As a result, Discord displays **Playing Eclipse IDE** as a status message as soon as Eclipse is opened. This behavior may not be desirable.

Currently, there is no option to prevent this once the plug-in is started. However, it is possible to deactivate it: this way, the plug-in won't be launched at Eclipse startup. To this end:

1. Open Eclipse Preferences (`Window` > `Preferences`)
2. Open the _Startup and Shutdown_ page (`General` > `Startup and Shutdown`)
3. Uncheck _Discord Rich Presence for Eclipse IDE_
4. Reboot Eclipse IDE

From that time on, Discord won't be notified anymore by Eclipse IDE. In order to re-activate Rich Presence, follow the steps above and check _Eclipse Discord Integration_ again.

<div align="center">
  <img alt="Screenshot of the Startup and Shutdown page" src="https://github.com/KazeJiyu/fr.kazejiyu.io/blob/master/repos/eclipse-discord-integration/startup-and-shutdown.jpg"/>
  <sub><p>Startup and Shutdown <i>page in Eclipse Preferences</i></p></sub>
</div>

