# APEX-H5

> [!IMPORTANT]
> **End-User Format License Notice:** The `APEX-H5` HDF5 file format and schema are licensed strictly for **internal end-user use** with authorized APEX software and cannot be used for commercial means unless explicitly authorized by APEX through formal written agreement ([Software License Agreement](../../../../Release%20Policies/software-license-agreement.md)).

### APEX-H5 Output

### Settings

* Store
    * Accessible path to write the APEX-H5 file
    * No default, **Must** be present or component will take no action
* Commit Time
    * Updates per second
    * Default, 1
* Enable Monitoring
    * Toggles monitoring for the APEX-H5 connection
    * Default, disabled
* Record at Start
    * Toggles recording at start
    * Default, enabled

***

### Phoenix API

***

#### Description

Writes processed data to APEX-H5 databases.

#### I/O

Receives numeric vector data and database connection parameters.

Produces database entries in APEX-H5.

#### JSON Setup Keys

Component specific global keys:

* storename
    * Description: The URI for the datastore to open
    * Type: string
* commit\_time
    * Description: The rate at which to commit data to the database
    * Type: number
    * Default: 1.0
* eventmode
    * Type: boolean
    * Description: Only write when event recording is active
    * Default: false
