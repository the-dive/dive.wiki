## System Overview
```mermaid
graph BT
    ADB(fa:fa-database App Database)
    DDB(fa:fa-database Data Database)
    AS[App Server]
    DS[Data Server]
    PW[Python Worker]
    GW[Go Worker]
    C[Client] -->|1. upload file| AS
    AS -->|2. Create Dataset| ADB
    AS -->|3. Extract data| PW
    PW -->|4. Insert data| DDB
    C -->|5. Fetch data| DS
    C -->|6. Update data| AS
    AS -->|7. Modify data| GW
    DS -->|5.1 Read data| DDB
    GW -->|8. Update db data|DDB
linkStyle 0,1,2,3,4,5,6 stroke-width:1;
```

## Entities
- **Project, Geo, Organization, User, Role, Permission**: These are similar to those in DEEP and won't be used for first milestone.
- **Dataset**: Corresponds to the uploaded file and is associated with project. Holds info about raw data, its metadata and file upload/extraction status.
- **Data**: Subset of tables present in datasets within a project as well as some new tables formed by joining/unioning dataset tables. A table is imported to the data section for a project. *From the mockups*.
- **Table**: A dataset can have multiple tables, eg: Excel file can have multiple sheets or a json can have multiple table data, etc.
- **Snapshot**: Holds actual data and metadata after the extraction. Saved in different database than other entities. Associated with a table.
- **Column**: We'll probably have this table as well to store metadata and stats about columns. Associated with table.
- **Action**: We record every action of user on the table or column or maybe on project/org as well(in future). An action contains info about the table/column it'll modify, the version of snapshot, it's order or execution, previous action's hash(to discourage arbitrary actions pushing). Actions will have linear history. In future, if we decide to allow simultaneous actions, we'll also devise ways to make linear history. 

The basic ERD is shown below:
```mermaid
erDiagram
    BaseModel {
        datetime created_at
        int created_by
        datetime modified_at
        int modified_by
    }
    Project {}
    Organization {}
    User {}
    Role {}
    Permission{}

    Dataset {
      int id
      int project_id FK
      string name
      string file_url
      enum status "uploaded|extracted|pending"
      bool has_errored
      enum file_type "excel|csv|tsv|json"
      int file_size_bytes
      json metadata
   }
   Table {
    int id
    int dataset_id
    string name
    bool is_added_to_workspace
    json properties
    json metadata
   }
   Column {
    int id
    int table_id
    string name
    json propertie
    json metadata
    json stats
    json stats_calculation_status "pending|completed"
   }
   Snapshot {
    int id
    int table_id FK
    string version
    json rows
    json metadata
   }
   Action {
    int id
    int table_id FK
    int column_id FK "nullable"
    string snapshot_version "version instead of fk because snapshot is in another table"
    int order "The order of execution of the action"
    string name
    string hash
    string previous_action_hash
    enum type "TBD: something, but not sure at the moment"
    json properties "About the arguments and the number of arguments"
   }

   Project ||--|{ Dataset : "has"
   Dataset ||--|{ Table : "has"
   Table ||--|{ Column : "has"
   Column ||--|{ Action: "has"
   Table ||--|{ Action: "has"
   User }|--|{ Project : "belongs to"
   User ||--|{ Role: "has"
   Role ||--|{ Permission: "has"
```

## DIVE Usecase Flow
1. I upload two csvs: `users.csv` and `tasks.csv` under some default project(default project for the first milestone).
2. Upload API:
   - Create a `Dataset` and return its id(which will later be used for polling the upload/extraction stauts). Or use SSE connection to publish status to the client.
   - In background,
       - upload files to S3
       - send for extraction to python worker(PWorker)
   - **Pworker**
      - Extracts the file, reports success/error and updates the corresponding dataset along with the meta data.
      - Inserts the extracted data to snapshot table in another database.
3. List:
    - List datasets for a project: Fetch from App Database
    - List tables for each dataset: Fetch from App Database
4. View Details(all fetched from App Database):
    - List metadata for each dataset
    - List metadata for each table
    - List stats/metadata for each column
5. View Table Rows
    - Fetch from Data database.
    - Most probably doable from app server. Not sure if we need a different data server as we'll be fetching with pagination.
6. The tables in the sidepane are draggable to workspace(the main pane) where
   we modify the table properties and custimize/duplicate/remove/rename it. We can
   also drag multiple tables and create join/union relations among them. The
   dragged tables are only considered for data preparation phase.
7. Editing Table properties:
    - header levels: h1, h2, h3, etc.
    - time zone: for date time fields. Not for now
    - should trim white space? : boolean
    - treat these as NA: string, Not for now
8. Column stats
    - Number fields: min, max, mean, median, SD, NA counts
    - String: unique values, min len, max len, NA counts
9. Column modification Operations
    - Change column type: For example cast integers to string, or strings to numbers
    - Delete column
    - Split: For example, split by spaces
    - Extraction: for example, extract first word from the column values
    - Replace:
    - In-place or create new column for extraction and replacement
10. Rows Modification Operations
    - Sort rows
    - Filter rows: simple filters like exact match on certain column values
    - Delete rows
11. Create new tables from existing tables by:
    - Duplication of a table
    - Joining two tables: Inner join, Left Join
    - Unioning tables: Not for now
12. Every action of user is stored in database. Snapshots are created based on the actions in a batch. We will probably just keep the first, last and a couple of intermediate snapshots so that we can revert back to any point in time. For now, we create new snapshots for every N(TBD) actions accumulated.
13. Client fetches data in batch(paginated) and the actions are on the fly applied to the paginated data and sent to the client.
14. For conflict:
    - We apply Ostrich's algorithm. If User A modifies before user B then when user B is trying to modify, we identify the change already made by A and just simply notify "The data is already modified in server, please pull it and make changes afterwards. Your current change will be lost".

## Rows/Cols supported by other software
### Google Sheets
- 10 million cells
- 18278 columns
- 200 sheets per notebook
- max string length 50,000
- 40000 new rows at a time
- insert 26 cols at a time

### Tableau
- only 50 cols
- Billions of rows

## Rough Ideas about particular actions
### Join
`(tableA, tableB, joinOptions) -> new Table(type=join, tableA, tableB, joinOptions)` 

**Note**: *When to create a snapshot? or should create at all?*

### Union
`(tableA, tableB, unionOptions) -> new Table(type=join, tableA, tableB, unionOptions)` 

**Note**: *When to create a snapshot? or should create at all?*

### Server Sent Events(SSE) vs Web Sockets
- Most probably SSE will be suitable
