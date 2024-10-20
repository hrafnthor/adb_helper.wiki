# Introduction

This project aims to simplify frequently done tasks that involve the use of Android Debug Bridge (`adb`), in the hopes of making it's daily use more convenient.

While `adb` offers extensive amount of features, it is not the goal of this project to to cover all of them.

# Setup

<details open>
	<summary>Click here to collapse or expand section</summary><br />

Just clone this repository to a location on your computer:

```bash
git clone git@github.com:hrafnthor/adb_helper.git <LOCATION>
```

Give the main entrypoint script execution permissions:

```bash
chmod +x <LOCATION>/scripts/adb_helper.sh
```

Now you should be able to run it and see this prompt:

![Top level prompt of adb_helper](https://github.com/user-attachments/assets/e1d28274-91b5-480e-8373-cdd53fe9cfde)

If any of the required dependencies are not found, the script will prompt about it and terminate. See the [dependency section](#dependencies) for details.

I personally then add an alias to my environment, pointing to the script: 

```bash
alias adbh=<LOCATION>/scripts/adb_helper.sh
```
## Bash

This script requires at least Bash version 4.2 to run correctly. 

| Operating system | Action |
| ------- | -------|
| Linux | Bash should be up to date, but use your package manager to update if need be |
| MacOs | `brew install bash` |
| Windows | WSL should come with a new enough Bash |

## Dependencies

<details open>
	<summary>Click here to collapse or expand section</summary>
	<br />

The following command line tools and utilities are used in ADBH and it will prompt with a warning if they are not found on the path.

### adb

"Android Debug Bridge is a versatile command-line tool that lets you communicate with a device."

[docs](https://developer.android.com/tools/adb)

Installation instruction can be found in the docs linked above. 

### awk

"AWK is a command line tool for manipulating streams of textual data"

[docs](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/awk.html)

| Platform | Method |
|----------| --------|
| Linux | Comes standard installed, otherwise check distribution's package manager |
| MacOS | Comes standard installed, otherwise check package manager (e.g. [Homebrew](https://brew.sh/)) |
| Windows | Check a package manager (e.g. [Chocolatey](https://community.chocolatey.org))|

### fzf

"fzf is a general-purpose command-line fuzzy finder"

[source](https://github.com/junegunn/fzf)


| Platform | Method |
|----------| --------|
| Linux | Check distribution's package manager |
| MacOS | Check package manager (e.g. [Homebrew](https://brew.sh/)) |
| Windows | WSL plus  (e.g. [Chocolatey](https://community.chocolatey.org))|

### grep

"Command line utility for searching plaintext datasets with regular expressions"

[docs](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/grep.html)

| Platform | Method |
|----------| --------|
| Linux | Comes standard installed, otherwise check distribution's package manager |
| MacOS | Comes standard installed, otherwise check package manager (e.g. [Homebrew](https://brew.sh/)) |
| Windows | Check a package manager (e.g. [Chocolatey](https://community.chocolatey.org))|

### less

"Less is a free, open-source file pager"

[source](https://www.greenwoodsoftware.com/less/index.html)

Is used for paging through large quantities of command output. 

| Platform | Method |
|----------| --------|
| Linux | Comes standard installed, otherwise check distribution's package manager |
| MacOS | Comes standard installed, otherwise check package manager (e.g. [Homebrew](https://brew.sh/)) |
| Windows | WSL should contain it otherwise check a package manager (e.g. [Chocolatey](https://community.chocolatey.org))|

### sort

Standard cli sorting utility. 

| Platform | Method |
|----------| --------|
| Linux | Comes standard installed, otherwise check distribution's package manager |
| MacOS | Comes standard installed, otherwise check package manager (e.g. [Homebrew](https://brew.sh/)) |
| Windows | WSL should contain it otherwise check a package manager (e.g. [Chocolatey](https://community.chocolatey.org))|

### sed

"**S**tream **ed**itor is a utility for parsing and transforming streams of text"

[docs](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/sed.html)


| Platform | Method |
|----------| --------|
| Linux | Comes standard installed, otherwise check distribution's package manager |
| MacOS | Comes standard installed, otherwise check package manager (e.g. [Homebrew](https://brew.sh/)) |
| Windows | WSL should contain it otherwise check a package manager (e.g. [Chocolatey](https://community.chocolatey.org))|

### bc

_"An arbitrary precision arithmetic language"_

[docs](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/bc.html)

**This tool is only optionally needed**, when initiating interactive control options (see [control section](#control)).

| Platform | Method |
|----------| --------|
| Linux | Comes standard installed, otherwise check distribution's package manager |
| MacOS | Comes standard installed, otherwise check package manager (e.g. [Homebrew](https://brew.sh/)) |
| Windows | WSL should contain it otherwise check a package manager (e.g. [Chocolatey](https://community.chocolatey.org))|

### expect

_"Expect is a tool for automating interactive applications."_

[source](https://core.tcl-lang.org/expect/index)

**This tool is only optionally needed**, when initiating a interactive shell as a specific package (see [package section](#packages)).


| Platform | Method |
|----------| --------|
| Linux | Check distribution's package manager |
| MacOS | Check package manager (e.g. [Homebrew](https://brew.sh/)) |
| Windows | Check a package manager (e.g. [Chocolatey](https://community.chocolatey.org))|


### scrcpy

_"A tool for displaying a controlling Android devices."_

[source](https://github.com/Genymobile/scrcpy)

**This tool is only optionally needed**, and is only used when triggering the livestreaming.

Instructions to install `scrcpy` can be found in [their documentation](https://github.com/Genymobile/scrcpy?tab=readme-ov-file#get-the-app).

</details>


## Environment variables

<details open>
	<summary>Click here to collapse or expand section</summary>
	<br />

The helper will utilize the following environment variables if they are found:

| Variable | Description |
| ---------| ------------|
| ADBH_PATH | Specifies the local directory path where any media capture or APK downloads from devices will automatically be stored (user is not prompted for destination), and to which device mapping names are stored if `ADBH_MAPPING_PATH` is not set. |
| ADBH_MAPPING_PATH | Specifies the path (either file name or directory) to which the file containing device id and given name mappings will be stored. If this path is not defined, `ADBH_PATH` will be used. If `ADBH_PATH` is not defined, user will be prompted for location when naming devices. If it points to a directory that exists then a file named `adbh_serial_mapping` will be created at the path. |
| ADBH_EDITOR | If a specific preferred editor, other than the currently set `editor`, should be used when doing document modifications use this variable. |
| ADBH_DEBUG | If set (contents does not matter) then any commands sent to `adb` will be printed out as they are executed |
| ADBH_SOURCE_FLAG | Defines the source flags to use with `adb` (e.g. `-d`, `-s`. `-e`). It is not necessary to set this variable as `adb_helper` will prompt for device selection if none is found. If set to `-s` then `ADBH_SERIAL_NUMBER` will need to be set too. |
| ADBH_SERIAL_NUMBER | Defines the serial number of the device that should be used. Is only used if `ADBH_SOURCE_FLAG` is set to `-s`. It is not necessary to set this variable as `adb_helper` will prompt for device selection if none is found. |
 

</details>

</details>

# Usage

<details open>
	<summary>Click here to collapse or expand section</summary><br />

Documentation on different use case categories can be found below. Not every aspect or action is covered, only what is deemed worthy of highlighting.

## Devices

<details open>
	<summary>Click here to collapse or expand section</summary><br />

### Naming devices

<details open>
	<summary>Click here to collapse or expand section</summary><br />

To give permanent names to connected devices navigate to `'Devices' > 'Name sources'` and select each device that should be given a name:

![A gif showing the naming of devices in action](https://github.com/user-attachments/assets/dccc7c4c-0e0e-4832-b435-02b6188b75bb)

The mapping between the device's serial number and the given name will either be stored in a file placed under the set `ADBH_PATH` or directly in a file at `ADBH_MAPPING_PATH`, with the latter taking president. If neither are set, the utility will prompt for a storage destination.

Naming will only persist between runs as long as either environment variable is set and points to a mapping file.

</details>

### Locking a device selection

<details open>
	<summary>Click here to collapse or expand section</summary><br />

Before all actions, the utility will prompt for a device selection. This can become tedious when the focus is on one device for most actions during a set time period.

If only one device is going to be the focus for many actions, then locking the device selection can be done to avoid being prompted for device selection on each new action.

Navigate to `'Devices' > 'Source lock' > 'Lock source selection'` and select a device to lock to. To unlock the selection, select the `'Devices' > 'Source lock' > 'Unlock source selection'` option:

![A gif showing device selection and locking](https://github.com/user-attachments/assets/aed987f2-57e6-4366-bffe-abdf952977d2)

It is also possible to configure the source selection through environment variables. If the `ADBH_SOURCE_FLAG` variable is set then no prompting for device selection will be made. If `ADBH_SOURCE_FLAG` is set to '-s' then `ADBH_SERIAL_NUMBER` will need to be set as well, or the helper will exit with an error.

</details>

</details>

## Accessibility

<details open>
	<summary>Click here to collapse or expand section</summary><br />

Android has an extensive array of accessibility features, but turning them on manually through the settings can be tedious. Many, if not all, of the accessibility features can be configured via `adb` and this utility exposes them through the a simple menu selection:

![A gif showing the selection of accessibility features next to a live stream from device](https://github.com/user-attachments/assets/f9a20782-2daf-4277-82ae-e996cb0db7fe)

The capture above is made using [`scrcpy`](https://github.com/Genymobile/scrcpy), but it does not display correctly the color corrections and inversion.

To reset all set accessibility modes, select `'Accessibility' > 'Reset'` as shown in the capture above.

</details>

## Capture

<details open>
	<summary>Click here to collapse or expand section</summary><br />

The tool offers a few options for capturing content from a device; specifically taking screenshots, capturing a video and livestreaming (via [`scrcpy`](https://github.com/Genymobile/scrcpy))

### Screenshots

<details open>
	<summary>Click here to collapse or expand section</summary><br />

To take a screenshot of a device, just navigate and select `'Capture' > 'Select device' > 'Screenshot'`:

![A gif showing the helper taking a screenshot from a connected device](https://github.com/user-attachments/assets/0113e275-bf10-417b-960f-66b4922e042a)

For comparison, taking a screenshot with `adb` normally involves performing all of the following steps:

![A gif showing all of the different commands needed to take a screenshot directly through adb](https://github.com/user-attachments/assets/750d08e3-5b85-401e-936e-1cb204a498f5)


</details>

### Video

<details open>
	<summary>Click here to collapse or expand section</summary><br />

Similarly to taking a [screenshot](#screenshots) the helper has an option to capture a video from a connected device. The option is given during capture to turn touch visualization on, just during the capture it self.

Just navigate and select `'Capture' > 'Select device' > 'Video capture'`:

![A gif showing the helper capturing of a video from a connected device](https://github.com/user-attachments/assets/429c87f7-81c7-47f8-a7b2-5b14a66976ae)

</details>

### Live stream

<details open>
	<summary>Click here to collapse or expand section</summary><br />

For convenience sake there is an option to trigger a live stream from a connected device, but this relies entirely on  [scrcpy](https://github.com/Genymobile/scrcpy), a fantastic piece of software made by Genymotion.

If `scrcpy` is not installed, then the helper will prompt the user about it.

</details>

</details>

## Content Providers

<details open>
	<summary>Click here to collapse or expand section</summary><br />

The helper has utility actions for listing any content provider that a package declares as well as rudimentary checks for if they respond to external query. Navigate to `'Packages' > 'Content providers'` (or `'Content providers' > 'Package specific actions'`) to find these actions:

![A gif showing the helper listing and checking exposure of a package's content providers](https://github.com/user-attachments/assets/1fee98fb-e3e4-49c9-8a87-fbf2f3810664)

To query any content provider on the device, navigate to `'Content providers' > 'Query a content provider'`:

![A gif showing the listing and querying of the media content provider](https://github.com/user-attachments/assets/3adb16ac-115a-4842-985a-ec20de4b1a63)

</details>


## Control

<details open>
	<summary>Click here to collapse or expand section</summary><br />


</details>

## Demo

<details open>
	<summary>Click here to collapse or expand section</summary><br />

To set a device into demo mode, as well as select what icons should be visible, navigate to the `'Demo'` section:

![A gif showing the selection of demo mode actions](https://github.com/user-attachments/assets/5cc93930-dbe5-4589-ac69-d26bf502095e)

</details>

## Files

<details open>
	<summary>Click here to collapse or expand section</summary><br />

To pull files or directories, navigate to the `'Files'` section:

![A gif showing the helper pulling a file from a device](https://github.com/user-attachments/assets/d9a42344-285c-483e-843d-c26664b8cb64)

Similar actions for pulling directories, as well as pushing files and directories, can be found there as well.

</details>

## Packages

<details open>
	<summary>Click here to collapse or expand section</summary><br />

### Package Content Providers

See [global content provider section](#content-providers) for detail

### Package Urls

See [url section](#urls) for detail

### Development

<details open>
	<summary>Click here to collapse or expand section</summary><br />

When a package is in debug mode, `adb` can access the internal file storage attributed to the package, which can be real handy when wanting to make quick modifications to, or taking snapshots off, any shared preferences or databases that the application package is using.

#### Databases

<details open>
	<summary>Click here to collapse or expand section</summary><br />

Simply navigate and select `'Packages' > 'Select specific package' > 'Databases' > 'Pull Database'` to be presented with a selection of all databases that are present for the selected application:

![A gif showing the helper pulling a database file from an application](https://github.com/user-attachments/assets/4be1a77f-b786-44b6-97bc-5701299d6518)

The database file can then be modified and pushed back up after modifications have been made, using `'Packages' > 'Select specific package' > 'Databases' > 'Push Database'`

</details>


#### Shared Preferences

<details open>
	<summary>Click here to collapse or expand section</summary><br />


Simply navigate and select `'Packages' > 'Select specific package' > 'Shared Preferences' > 'Modify preferences` to be presented with a selection of all shared preferences that are present for the selected application. Select one to modify, make the modifications, and the change will be pushed back onto the device overwriting the previous version:

![A gif showing the helper pulling a shared preference file down from a device, making modifications, and pushing them back to the device.](https://github.com/user-attachments/assets/f9b60069-aa9a-4a9f-a743-f5ddaecdb577)

There is also an option for just pulling the shared preference file, without making modifications.

</details>

</details>

</details>

## Permissions

<details open>
	<summary>Click here to collapse or expand section</summary><br />

The helper has functionality for searching for all declared permissions on the device, as well as selecting a specific permission and modifying which application can have access to it (as long as the permission is a runtime permission).

Navigate and select `'Permissions' > 'List all permissions'` to do so:

![A gif showing the listing of permissions, as well as granting and revoking of them](https://github.com/user-attachments/assets/837a5ba1-dad6-4674-90bc-0ceae456e6ec)

This similar action can also be taken in the context of a specific package. See the [package section](#packages) for more detail.

</details>

## Urls

<details open>
	<summary>Click here to collapse or expand section</summary><br />

There are actions available for querying for applications that have verified urls, managing default url opening and more. 

![A gif of the helper querying for an owner of specific urls](https://github.com/user-attachments/assets/0eef3014-9681-4a5d-acab-fdb9cfc43581)

</details>

</details>