# Overview
In order to configure OUGR, the user must be logged in as an admin user. Once logged in as an admin, a configuration link is available in the nav. From the configuration menu, admin users have the ability to create, edit, and delete standard users, data logging devices, and parameters (along with the parameter's data).

[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/ougr_admin_home.png]]

## Configuration Page
The configuration page can be accessed through the nav bar (as an admin user). This page displays tables of configured users, data logging devices, and parameters along with each table item's id, public_id, name, description, etc. The configuration page also enables bulk data uploading through a formatted csv file.

[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/ougr_conf.png]]

## Create/ Edit/ Delete Users
### Create User
To create a user, select "+new user" in the last row of the users table. Usernames and passwords must be longer than 7 characters and contain numbers. (Note: Only standard users can be created through the frontend interface for security reasons)

[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/ougr_create_user.png]]

### Edit User
The username and password of a standard user can be changed in the edit user page. To edit a standard user, select "edit" in the first column and the row of the desired user. 

[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/ougr_edit_user.png]]

### Delete User
Users may be deleted by selecting "delete" in the first column and row of the desired user. Because deleting users is a permanent action, admin users must type the exact username in an input field and check a verification box.

[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/ougr_delete_user.png]]

After users are created, edited, or deleted, admins will be redirected back to the configuration page where they will see a flashed message about their action in the top right of the screen.

## Create/ Edit/ Delete Devices
### Create Device
A "device" in OUGR is defined as "any physical unit that collects data". To create a device, select "+new device" in the last row of the devices table. The device name should be short and specific (ex. purpleair or kestrel), the device description should contain a brief summary of the data collected by the device, and the device collection method should describe how data is retrieved from the device (ex. HTTP request, data mule, etc.).

[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/ougr_create_device.png]]

### Edit Device
A device's name, description, and collection method can be edited from the edit device page.

[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/ougr_edit_device.png]]

### Delete Device
Deleting a device functions the same as deleting a standard user. (Note: deleting a device will also delete all parameters associated with the device along with all data associated with the device's parameters)

[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/ougr_delete_device.png]]

## Create/ Edit/ Delete Parameters
### Create Parameter
A parameter is any logical metric recorded by a data logging device (ex. temperature, humidity, pressure). To create a parameter select "+new parameter" in the last row of the parameters tables. The parameter will ask for a name, description, and parent device. For the description, it's best to include the units the parameter is measured in.

[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/ougr_create_parameter.png]]

### Edit Parameter
To edit parameter, select "edit" in the first column and row of the desired parameter. This process is the same as editing a user or a device.

### Delete Parameter
Deleting a parameter functions identically to deleting a user or device. (Note: deleting a parameter will also delete all data associated with the parameter)

[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/ougr_delete_parameter.png]]

## Upload Bulk Historical Data
To upload historical (or timestamped) data, click the "Upload Data" button in the configuration page. Data can only be processed, however, if it is uploaded as a csv file in the following format:
```
<parameter public_id> <10 digit timestamp (is seconds)> <value (numerical)>
```

[[https://github.com/billybuehl792/Ohio-University-Green-Roof-Data-Tools/blob/master/images/ougr_upload_data.png]]