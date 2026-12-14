# Overview

Program to manage 3D printer Orca Slicer based slicer software settings. 

## Background and Motivation

Orca Slicer based slicers (i.e. Orca and manufacturer specific derivatives) use settings profiles that are constructed through a chain of inheritance through multiple ancestor levels of system profiles A user can create custom profiles for materials and processes. However, often there are settings that a user may want to update across profiles for consistency. Managing these typically requires creating custom profiles for each material or process variation which can be tedious and difficult to manage. Viewing the settings of different profiles is cumbersome. The user has to toggle between the individual profile views. There are utilities that can be used to view differences between files (such as Beyond Compare or other diff viewers), but those expect the differences to live in the files being compare as well as for the files to be organized similarly (i.e. items alphabetized) so the comparison engines can reliably compare them line by line. With inherited slicer profiles, settings are scattered across files, so a strictly file-to-file comparison quickly breaks down since settings may be applied across a multi-file hierarchy.

## Goal
A program that presents the profiles for filaments and processes available in Orca based slicing software. Selecting a profile shows its settings and the source of the setting such as the immediate profile file itself or the file from its ancestor chain from which the setting is inherited.

A user can change a setting value and select whether the setting will be applied to the leaf node profile file or to a system profile file in its inheritance hierarchy. When choosing an ancestor location, the program informs the user which other profiles this would effect (i.e. other profiles that inherit settings from the change target) such that the user is aware of related impacts.

For settings applied to system profiles, the user override setting is saved to a user configuration file. This serves as a backup of the user setting override so it can be recovered later if a software update to the slicer clobbers the overridden value when system profiles are updated. Changes made to custom user profiles are NOT saved to the user configuration data since they are inherently already custom overrides.

## Target Audience and Platforms
The program will work with derivatives/variants of the main Orca Slicer from manufacturers such as Bambu Labs, Prusa, Elegoo, Snapmaker, Anycubic, Creality, and others.

The program will be written using frameworks and languages that are compatible across Windows, Linux, and Mac OS.

Support on mobile platforms is not required.

# Design

## Software Stack

The program  will be built using dotnet, C#, and Avalonia.

## Application name

The application will be named "Pela Slicer Profile Manager"

## Data Guidelines

### User Configuration Data

#### Storage
User configuration data will be stored in a JSON file named "user-configuration.json" in a user application data folder called "Pela-Slicer-Profile-Manager" in the standard user data location provided by the dotnet `Environment.SpecialFolder.ApplicationData` value.

#### Persisted Data

The program will persist user data to the appropriate user program data storage location based on the operating system it is running on.
The data will be stored in JSON format.
This will be referred to in the spec as the "user configuration data".

Data to save will include:
- last slicer location: this is the folder location the user selected for the installed slicer
- previous slicers: similar to "last slicer location", but a list so the user can easily switch back to another slicer
- last slicer profile: the filename of the slicer profile last loaded
- system settings changed: this stores the following:
  - system profile file name
  - profile setting key
  - profile setting original value
  - profile setting user override value

When loading user data, if the files is corrupt or malformed, copy the file appending "-backup-<datetime stamp>" to the name, and create a new empty configuration file.

Duplicate entries for "system settings changed" will be ignored with the last entry taking precedence. When the data is saved to the file, duplicates will be removed.

When a "previous locations" entry is selected and found to be missing from disk, the user should be given a warning message and the entry removed from the user data.

### Installed Slicer Discovery

Orca based slicer profile files are installed into the user's application data directory on Windows, and equivalent locations on Mac OS and Linux. This can be found with the dotnet `Environment.SpecialFolder.ApplicationData` value.

The application data directory tree should be scanned looking for directories with the following child directories:
- printers
- system
- user

A directory containing those child directories is most likely a slicer data location.

### Data Classification and Relationship

Slicer settings profile files are JSON files. They define material (i.e. filament) as well as print process settings. A profile file contains a "type" attribute with a value that defines its type, either "filament" or "process". Other JSON files can be ignored.

User custom profiles live under a directory with "user" in its parent path. Their JSON contains a "from" attribute with the value "User". They do not contain a "type" attribute. Their type can be identified by a parent path directory being either "filament" or "process".

Profiles containing the key "instantiation" with value "true" are user selectable profiles. Those with a "false" for that key are abstract profiles that are only inherited. 

Profiles may include an "inherits" property. This refers to another profile from which it inherits settings. The value of the property is the name (without extension) of the file. That file does not have to live in the same directory.

Directories starting with "user_backup" should be ignored.

### Profile Setting Resolution

Profiles can inherit settings from other profiles.
The value closest to the end/leaf of the inheritance chain takes precedence.

## Layout 
The program presents a layout of 2 side by side panes and a menu bar along the top.

### Pane Content

#### Left Pane: Profiles
The left pane will contain 2 vertically stacked list views of the profiles that are selectable by a user in the slicer:
- filament profiles
- process profiles

#### Right Pane: Settings
When a profile from either left pane list is selected, the right pane displays these vertically stacked elements:
- profile sources hierarchy
- settings table
- profile button bar

The "profile sources hierarchy" is a tree view of the full hierarchy of the selected settings profile file. The leaf node is the profile file itself, each parent node is the file from which the profile inherits settings going up to the root most file structured in the order of inheritance. The program will track whether the profile loaded is a system profile (from the slicer install directory) or a custom user profile.
The tree should fill as much vertical space as is needed to display it in it's entirety.

The profile button bar will display at the bottom of the pane. It will contain buttons that display based some criteria:
- "Copy User Profile": Displays if the selected profile is a user profile.
- "Save as New User Profile": Displays if the selected profile is a system profile.

The "settings table" is a table view of the settings found in a single profile. 
The table should fill the remaining vertical space on the right pane without impeding on the hierarchy tree view.

The settings table will display the following columns:
- the setting key (read-only)
- the setting value (read-only): the value will be the resolved value based on the Profile Setting Resolution guideline.
- the source of the setting based on the Profile Setting Resolution guideline
- "Change" button
- "Remove Override" button: display only if the setting value is resolved from an inherited profile as determined by the Profile Setting Resolution guideline and has an entry in user configuration data for the profile filename and key.

When possible, the setting key displayed will be linked to the web url for the corresponding setting in the Orca slicer help wiki much like the settings titles do in the slicer software itself. Clicking on the linked setting key loads a web browser navigated to the relevant URL.

### Top Menu

The menu across the top will contain the following menus and options:

Top menu bar item: "Slicer"
Submenu item: Select slicer...

Top menu bar item: "My Settings"
Submenu item: View my setting overrides

## General Program Behaviors

### First time data load
When loaded for the first time with no saved configuration, the program prompts the user to select a location for an installed slicer using the "Select slicer" behavior.
It will create the empty user configuration data file.

### "Select Slicer" behavior
The program presents a slicer selection dialog. The initial view should be a list of slicers that the program has detected are installed. The program should look for the standard install directories using the "Installed Slicer Discovery" guidelines. The dialog should list discovered slicers and their discovered data directory location as well as a final "Locate slicer" option that loads the standard os folder location selection dialog. The user will use this to select the folder of an installed slicer program if the auto detection could not locate the one they are looking for.

Upon folder selection, use the same logic defined under "Installed Slicer Discovery" to test that the selected folder is a slicer. 
If it isn't, message the user and reopen the folder selection dialog. The user should be able to cancel out of that dialog with no further action performed.
If the folder passes the slicer test, the slicer folder location is persisted to the user configuration data and the "Slicer Load" behavior is performed.

### Return visit data load
When loaded with saved configuration, the program will automatically pre-load the previously loaded slicer and slicer profile. If the saved location is not found, present a warning message dialog. On dismissal ("OK" button), present the "Select slicer..." dialog. If the slicer profile isn't in either slicer profile list, leave the settings UI elements blank, and present the user a warning message "The previous loaded profile is no longer available.". The user will need to select a profile.

### Slicer Load
When a slicer is selected from either the program auto pre-load or after the user selects a different slicer, the program will load all user selectable filament and process profiles, including user custom profiles and standard system profiles, listing them in the appropriate list views in the left pane.

### Profile Load
When an item of either profile type is selected, the profile is loaded from its file, recursively loading any inherited profiles to build a list of all of the profile settings. The profile hierarchy tree element is populated with all of the hierarchy nodes of the profile. The settings table is populated with all of the settings in alphabetical order and the appropriate data about which file each setting comes from and its value. 

### Drift Detection
After loading all settings ("Profile Load"), the program will load the "system settings changed" from the user configuration data. If there are user settings that do not match their file+key combination with current computed profile settings, this indicates a system setting has been removed. Present a dialog with all of the missing matches.

For user settings that match computed profile settings by file+key, compare the setting value between the loaded profile and user override. If they are not equal, this indicates a profile setting has been updated and now differs from the user's original override. When this is detected, display a warning indicator such as a yellow triangle sign emoji to the left of the setting name. This icon will be clickable. If any changes are found, present a single dialog message stating "Your saved setting changes have altered from the system profiles. Please review profile settings."

## Menu Item Behaviors

### "Select slicer..." behavior
Selecting the "Select slicer..." menu option launches the "Select Slicer" program behavior.

### "View my setting overrides" behavior
The "View my setting overrides" menu option opens a dialog view with the following display elements stacked vertically:
- a read-only text element with the storage location of the user settings file
- a table formatted view of the settings that the user has overridden
- a button labeled "View Settings JSON" at the bottom 

The table will list the user's overridden settings from the user configuration JSON with the following columns:
- setting key
- setting value
- file name of the profile

When the "View Settings JSON" button is pressed, the program prompts the OS to load the JSON file using the OS default program for JSON files. The external editor can modify the JSON file.

## User Action Behaviors

### Profile Selection
When the user clicks on a profile from either profile type list, the "Profile Load" behavior is performed for the selection profile.

### Setting change warning action
When the user clicks an individual setting warning icon, present a dialog with the following:
- system profile file path
- current system profile setting
- original profile settings from user configuration data
- user override setting from user configuration data
- radio button list of actions
- confirm and cancel buttons

The confirm button is disabled by default.

The actions to list will be:
- update user override value to inherited profile setting 
- remove user override value

When an action is selected, activate the confirm button.

When the confirm button is clicked, perform the selected action:
The "update" action will:
- update the user configuration data "original value" field for the appropriate file+key to the value in the current system profile file
- update the applicable system profile file setting to the current user override value

The "remove" action will:
- remove the user override item from the user configuration data, reverting the finale profile setting to the normal inheritance order.

Both actions will clean the warning indicator on the appropriate setting entry in the settings table.

The "Cancel" button just closes the dialog.

### Change Setting 
When the "Change" button on a settings table entry is clicked, a change dialog is presented containing:
- read-only text value for the selected setting key
- A text box containing the current value.
- The file hierarchy tree similar to the one at the top of the right pane. The tree should include a radio button selection for each node of the tree, defaulting to the current source of the value.
- A list of any profiles that share the ancestor currently selected in the file hierarchy tree where the setting to be changed would impact the affective setting value. This is labeled as "Affected Profiles".
- Button: "Update Value"
- Button: "Cancel"

When "Update Value" button is clicked:
- add an entry to the user configuration data "system settings changed" list with the necessary values. 
- update the setting value for the specified key in the profile file chosen in the hierarchy tree
- refresh the table entry to reflect the updated value and value source

The "Cancel" button just closes the dialog.

#### Affected Profile Logic

Given the following profile hierarchy:

- A
  - B
    - C
    - D
  - E
    - F
    - G

A change to a setting on profile B would affect only profiles C and D.
A change to a setting on profile E would affect only profiles F and G.
A change to a setting on profile A would affect profiles B, C, D, E, F, and G.
Override exclusion: any profile that explicitly defines the key being set should be excluded from the affected list since that value would supersede the inherited value.
Inheriting profiles with no entry for the key being set will be included since they inherit the key's value.

### Remove Setting
When the "Remove" button on a setting table entry is clicked, a confirmation dialog is presented containing:
- source file of setting
- setting key
- setting value
- A list of any profiles that share the ancestor where the setting comes from. This is labeled as "Affected Profiles".
- "Confirm" button
- "Cancel"

When "Confirm" is clicked
- the settings profile file is updated with the "original value" from the user configuration data for the setting
- the user configuration data entry for that key and file is removed

### Copy User Profile

When the "Copy User Profile" button on the settings pane is clicked when an existing user profile is selected, the program will present a dialog with the following:
- text box to enter a new profile name, prefilling the name with the selected profile and adding " - Copy" to it
- "Save" button
- "Cancel" button

The "Save" button will copy the selected user profile in the appropriate profile type folder under the user data area using the new provided name. If a profile already exists with the file name, present an error to the user and keep the dialog open so the user can change the name.

The cancel button just closes the dialog.

### Save as New User Profile

When the "Save as New User Profile" button on the settings pane is clicked when an existing system profile is selected, the program will present a dialog with the following:
- text box to enter a new profile name, prefilling the name with the selected profile and adding " - Copy" to it
- "Save" button
- "Cancel" button

The "Save" button will create a new user profile file in the appropriate profile type folder under the user data area using the provided name. The profile inheritance property will be set to the originally selected system profile. If a profile already exists with the file name, present an error to the user and keep the dialog open so the user can change the name.

The cancel button just closes the dialog.

## General Program Behaviors

## File read and save handling

If the program is unable to read the slicer directory or any files it needs to read, present a sensible error message indicating the issue.

If the program is unable to write a settings profile file, present a sensible error message indicating the issue.

When a settings profile is selected to view, the program should monitor the file system and detect a change to the profile's file. If a change is detected, the program should prompt the user that the profile has changed outside the program, and ask for a confirmation to reload it.

The program should monitor the directory for the selected slicer, detect any new profiles created, and prompt the user: "A new profile has been detected, click OK to refresh the profile list."

The program will monitor the user configuration file for file system changes. If a change is detected, the program will reload the current profile settings view and the drift detection check in order to determine if the background file change has introduced a drift from the user override value and an existing profile setting.

