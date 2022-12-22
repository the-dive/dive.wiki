## 1. File upload
### Request
```
mutation Mutation($data: CreateDatasetInputType!) {
                createDataset(data: $data) {
                    ok
                    errors
                    result {
                        id
                        name
                        status
                        tables {
                            id
                            name
                            status
                            isAddedToWorkspace
                        }
                    }
                }
            }
```
### Response
```
dataset {
    id: 1,
    status: pending/complete/errored,
    name,
    tables: [
        {
            id,
            name,
            status: pending/complete/errored,
            is_added_to_workspace: true/false
        }
    ]
}
```


## 2. Table Details
### Request
```
{
    table (id: ID!) {
        isAddedToWorkspace
        previewData
        status
    }

}
```

### Response
```
table {
    id: 1,
    status: pending/complete/errored,
    name,
    previewData,
    isAddedToWorkspace
}
```


## 3. Table update
Update properties, import

### Request
```
table {
    id,
    properties,
    added_to_workspace
}
```

### Response
```
tableDetail: {
    id,
    name,
    status,
    is_added_to_workspace,
    preview,
    properties,
}
```