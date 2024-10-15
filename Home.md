# Introduction

This project aims to simplify frequent tasks involving Android Debug Bridge (`adb`), making daily use more convenient for users.

While `adb` offers extensive features, this project doesn't intend to cover all of them.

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

If any of the required dependencies are not found, the script will prompt about it and terminate. See the [dependency section](#dependencies) for details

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

### bc - OPTIONAL

_"An arbitrary precision arithmetic language"_

[docs](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/bc.html)

This tool is only optionally needed, when initiating interactive control options (see [control section](#control)).

| Platform | Method |
|----------| --------|
| Linux | Comes standard installed, otherwise check distribution's package manager |
| MacOS | Comes standard installed, otherwise check package manager (e.g. [Homebrew](https://brew.sh/)) |
| Windows | WSL should contain it otherwise check a package manager (e.g. [Chocolatey](https://community.chocolatey.org))|

### expect - OPTIONAL

_"Expect is a tool for automating interactive applications."_

[source](https://core.tcl-lang.org/expect/index)

This tool is only optionally needed, when initiating a interactive shell as a specific package (see [package section](#packages)).


| Platform | Method |
|----------| --------|
| Linux | Check distribution's package manager |
| MacOS | Check package manager (e.g. [Homebrew](https://brew.sh/)) |
| Windows | Check a package manager (e.g. [Chocolatey](https://community.chocolatey.org))|


### scrcpy - OPTIONAL

_"A tool for displaying a controlling Android devices."_

[source](https://github.com/Genymobile/scrcpy)

This tool is only optionally needed, and is only used when triggering the livestreaming.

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

## Devices

<details open>
	<summary>Click here to collapse or expand section</summary><br />

### Naming devices

To give permanent names to connected devices navigate to `'Devices' > 'Name sources'` and select each device that should be given a name:

![A gif showing the naming of devices in action](https://github.com/user-attachments/assets/dccc7c4c-0e0e-4832-b435-02b6188b75bb)

The mapping between the device's serial number and the given name will either be stored in a file placed under the set `ADBH_PATH` or directly in a file at `ADBH_MAPPING_PATH`, with the latter taking president. If neither are set, the utility will prompt for a storage destination.

Naming will only persist between runs as long as either environment variable is set and points to a mapping file.

### Locking a device selection

Before all actions, the utility will prompt for a device selection. This can become tedious when the focus is on one device for most actions during a set time period.

If only one device is going to be the focus for many actions, then locking the device selection can be done to avoid being prompted for device selection on each new action.

Navigate to `'Devices' > 'Source lock' > 'Lock source selection'` and select a device to lock to. To unlock the selection, select the `'Devices' > 'Source lock' > 'Unlock source selection'` option:

![A gif showing device selection and locking](https://github.com/user-attachments/assets/aed987f2-57e6-4366-bffe-abdf952977d2)

It is also possible to configure the source selection through environment variables. If the `ADBH_SOURCE_FLAG` variable is set then no prompting for device selection will be made. If `ADBH_SOURCE_FLAG` is set to '-s' then `ADBH_SERIAL_NUMBER` will need to be set as well, or the helper will exit with an error.

</details>

## Accessibility

## Capture

## Control

## Demo



## Files

## Packages

## Permissions

## Urls

</details>