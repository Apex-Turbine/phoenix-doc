# DXDB Input
## Settings

- DXDB Path
	- Accessible path to the DXDB file (`.dxdb` or `.dxdb.index`)
	- No default, **Must** be present or component will take no action
- Start Time
    - Start date and time for the query
    - Default, disabled
- End Time
    - End date and time for the query
    - Default, disabled
- Only Events
    - Filtering for events only
    - Default, disabled
___
## Phoenix API
___
### Description

Reads data from DXDB databases and processes it.

### I/O

Receives database connection parameters and query configurations.

Produces numeric vector data from DXDB databases.

### JSON Setup Keys

Component specific global keys:

- uri
    - Description: The uri or filename of the DXDB file to open (`.dxdb` or `.dxdb.index`)
    - Type: string
- only_data_points
    - Description: Whether or not to load only events
    - Type: boolean
    - Default: false
- config
    - Description: Configuration for DXDB connections
    - Type: object
    - Properties:
        - threadmode
            - Description: Specifies the threading model to use for DXDB concurrent access
            - Type: string
            - Enum: [multi, single, serial]
            - Default: multi
        - mmap_maxsize
            - Description: Specifies the maximum size in bytes of the virtual memory space allowed to be used for access caching
            - Type: integer
            - Default: 1e9
        - mmap_size
            - Description: Specifies the size of the memory mapped space to be pre-allocated in bytes
            - Type: integer
            - Default: 500e6
