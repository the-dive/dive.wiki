## System Overview
```mermaid
graph BT
    ADB(fa:fa-database App Database)
    DDB(fa:fa-database Data Database)
    AS[App Server]
    DS[Data Server]
    C[Client] -->|1. upload file| AS
    AS -->|2. Create Dataset| ADB
    AS -->|3. Extract data| AS
    AS -->|4. Insert data| DDB
    C -->|5. Fetch data| DS
    C -->|6. Update data| DS
    DS --> DDB
linkStyle 0,1,2,3,4,5,6 stroke-width:1;
```