## Requirements

- macOS 11 or newer is required.
- Bart Reardon's [swiftDialog](https://github.com/bartreardon/swiftDialog) is used to display the user dialogs when updates are required or are being installed. This is included in the package that is available in the Releases page, and is also downloaded directly by the script if not present on the device when the script runs.

## Build the Project into a .PKG

The provided package in the Releases page functions with reasonable defaults and can be deployed directly. Jamf Pro users can alter the defaults using a postinstall script, see below.

To build the package yourself including your own defaults, you can simply run the `./build.sh` script and specify a version number for the `.pkg`. The resulting `.pkg` will include the LaunchDaemons and target script as well as necessary preinstall/postinstall scripts. If you do not include a version number as a parameter then the current tag will be assigned as the default.

You can customise the settings of the script within `build.sh`. For instance, you can change the default time between script runs, and you can change the identifier of the preferences files.

```bash
git clone https://github.com/grahampugh/nice-updater.git
cd nice-updater
# (edit build.sh to suit your settings)
./build.sh
```

swiftDialog will be downloaded and incorporated into the package.

## Testing

If you [build](https://github.com/grahampugh/nice-updater#build-the-project-into-a-pkg) the .pkg or download one of the [releases](https://github.com/grahampugh/nice-updater/releases), after installation the Launch Daemon is automatically started.

Tail the log to see the current state:

```bash
tail -f /Library/Logs/Nice_Updater.log
```

You can do this several times to see the entire alerting/force-update workflow.

## Workflow and Options

The `nice_updater.sh` script is not intended to be executed by simply running the script. It is intended to be executed by passing a parameter into it indicating which function to run. If you do not specify a function, then the script just exits. As an example the primary LaunchDaemon executes the script in this fashion: `/bin/bash /Library/Scripts/nice_updater.sh main`. "Main" indicates the function that is being run.

Default settings are set in `build.sh`. This script overwrites the contents of the LaunchDaemons and Preferences file when run.

### Overriding parameters with a Jamf postinstall script

The settings can also be overridden using a Jamf script, for example as a postinstall script in the policy that installs the nice updater. A working postinstall script is provided in this repo named `jamf_postinstall_script_for_nice_updater.sh`. The overridable parameters are as follows:

| Parameter | Description                                                                                                                                   | Default |
| :-------: | :-------------------------------------------------------------------------------------------------------------------------------------------- | :-----: |
|     4     | Start interval - hour of the day, e.g. 13 = 1pm. If left blank, the policy would run every hour.                                              |   13    |
|     5     | Start interval - minute of the hour, e.g. 45 = 45 mins past the hour, e.g. 13:45                                                              |    0    |
|     6     | Alert timeout in seconds. The time that the alert should stay on the screen (should be less than the start interval)                          |  3590   |
|     7     | Max number of deferrals. Default is 11 so first message says "10 remaining alerts".                                                           |   11    |
|     8     | Number of days to wait after an empty software update run                                                                                     |    3    |
|     9     | Number of days to wait after a full software update is carried out                                                                            |   14    |
|    10     | Custom icon path - must exist on the device before the policy is run. Empty by default, so that the standard "Software updates" icon is used. |    -    |

The primary LaunchDaemon is therefore scheduled to be run at 13:00 every day, but overridable. What happens when it runs is determined by a few things:

### When a User is Not Logged In

- Updates are downloaded. Updates that do not require a restart are installed. Others cannot be applied while not logged in.

### When a User is Logged In

- Updates are downloaded, and if no restart is required the updates are installed immediately in the background.
- If a restart _is_ required the user will be alerted via a dialog message. The user can choose to cancel the alert, or install the restart-required updates now.
- If they click on Install Now, the Software Update pane is opened.
- If they subsequently close the Software Update pane without performing the upgrade, the user is alerted again, with one fewer chance to defer.
- The default number of alerts before a forced install of the restart-required updates is 10. This can be changed for your environment. When using this default value a single user gets alerted 10 times (once every day) and has the option to install at any of those points, if they do not, one day after the last alert the update will be applied and the Mac will restart. The user is will also receive a jamfHelper dialog when the updates are being applied letting them know their machine will restart soon.
- The alert logic tracks which users are alerted, so it will only forcibly install those restart-required updates if the same user is alerted 10 times (when using the default value).

### Delay Running After No Updates Available

You can specify the number of days to delay the process after an update check occurs where no updates were found (default is 3). This delay will ensure that we are not checking for updates all day long if there are no updates found in the morning. This is also a good way to stagger updates out over your entire fleet.

### Blocking Updates

If you want to block updates from running during a certain period, you can write a "updates_blocked" key with a boolean value of "true" to the main preference file (/Library/Preferences/com.github.grahampugh.nice_updater.plist).

```bash
defaults write /Library/Preferences/com.github.grahampugh.nice_updater.plist updates_blocked -bool true
```

To reverse this setting simply set the key value to false or delete the key.

## Alert Logic

A user is only alerted when updates are pending that require a restart. If a user is being alerted, they will receive a jamfHelper alert, which they can dismiss. By default a single user can be alerted 7 times. If the "Defer by 24 hours" button is pressed, one remaining alert is taken away. The final alert cannot be cancelled, and Software Update pane will open without any interaction. If the user presses "Install Now", the dialog closes and Software Update opens. If the user closes Software Update, the dialog will return after a few seconds.

The built-in alert logic tracks which users receive the alerts. In multi-user environments, this is very important because if you simply alert whichever user is logged in at that moment then count those alerts up, you might have a situation where a specific user is only alerted once or not at all before restart-required updates are force-installed.

### Alert Examples

The alert indicates that updates requiring a restart are pending. It will timeout after the specified time in the `AlertTimeout` preferences key. If it times out, the remaining alerts stays unchanged. If Cancel is pressed, one remaining alert is taken away. If the user presses Continue, the dialog closes and Software Update opens. If the user closes Software Update, the dialog will return after a few seconds with one deferral removed.

<img width="864" alt="Screenshot 2023-01-09 at 17 08 01" src="https://user-images.githubusercontent.com/5802725/211630360-21859a5d-d9a8-4fe3-b02f-8610d4be8f1a.png">

In the final alert that the user receives, the defer button is removed. This alert cannot be cancelled, and Software Update pane will open without any interaction. If Cancel is pressed, one remaining alert is taken away. If the user presses Continue, the dialog closes and Software Update opens. If the user closes Software Update, the dialog will return after a few seconds.

## Uninstaller

An uninstall script named `nice_updater_uninstall.sh` is provided here, which removes the preferences and scripts, and unloads and deletes the LaunchDaemons. This could be used in an Uninstaller policy in Jamf Pro.

## Jamf Extension Attribute

We provide a status file at `/Library/Scripts/nice_updater_status.log`. This repo contains a script `ea.sh` which reads the contents of this file, intended to be used as a Jamf Extension Attribute.
