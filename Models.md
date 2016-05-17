# Creating Models #
All models should inherit from the BaseModel.

### Constants ###
- TABLE_NAME string - The name of the primary table for this model
- COLUMNS array - An array of column definitions for the primary table (see below)
- SUB_OBJECTS array - array of [table_name => column_definitions] for sub-objects
- CONCAT_SEPARATOR - used for exploding GROUP_CONCATs
- UNIQUE_CONSTRAINT_VIOLATION - used to check for duplicate entry on insert/update
- TABLE_CREATED - Message used when a table was created successfully

### Public Methods ###
- Validate(array vals[, array cols]) - Validates the given array of values against the root table definition, or the provided array of column definitions
- VerifyModelDefinition() - Checks for the existence of the root table, and sub objects. Also, alters these tables if they are not defined properly
- Insert(object obj[, string table]) - Inserts a root object, or given the name of a sub-object, inserts that instead
- Update(object obj[, string table]) - Updates the root object, or given the name of a sub-object, updates that instead
- Get([array opts, string table]) - Gets an object (root, or sub-object defined in table), it generates criteria from the opts array

### Internal Methods ###
- GenerateInsert(ParameterCollection &params, array vals[, string table, array cols]) - Generates an insert statement, using the given values for the root table or the given table definition
- GenerateUpdate(ParameterCollection &params, array vals[, string table, array cols]) - Generates an update statement, using the given values for the root table or the given table definition
- GenerateCriteria(ParameterCollection &params, array vals[, string table, array cols]) - Generates a where clause, using the given values for the root table or the given table definition
- GenerateCreateTable([, string table, array cols]) - Generates a create table statement for the root table or the given table definition

### Defining a column ###
A column is an array with a certain set of keys and values, keys should use the constants defined

- **COL_TYPE [required]** - one of COL_TYPE_BOOLEAN, COL_TYPE_DATETIME, COL_TYPE_DECIMAL, COL_TYPE_INTEGER, COL_TYPE_TEXT, COL_TYPE_STRING, COL_TYPE_FIXED_STRING 
- **DB_REQUIRED [required]** - bool, whether or not the column must be supplied for an insert
- *COL_LENGTH [optional]* - an integer representing the maximum length for the column
- *DB_VALIDATION [optional]* - A PCRE pattern to use to validate values in the models Validate function
- *DB_EXTRA [optional]* - array[DB_NULLABLE, DB_AUTO_INCREMENT, <default_string>] set to an array containing one or both of these flags to define the column as such. 
 > To use <default_string> provide a string such as:
 > 
 > - "default 0"
 > - "default('No Name')"
- *KEY_TYPE [optional]* - one of KEY_TYPE_PRIMARY, KEY_TYPE_UNIQUE, KEY_TYPE_FOREIGN
 > When KEY_TYPE is set to KEY_TYPE_FOREIGN then 2 additional keys will become required
 >
 > - **FOREIGN_TABLE** - The name of the table the foreign key points to
 > - **FOREIGN_COLUMN** - The name of the column the foreign key points to

```
#!php
<?php
        'username' => [
            COL_TYPE => COL_TYPE_STRING,
            KEY_TYPE => KEY_TYPE_UNIQUE,
            COL_LENGTH => 25,
            DB_REQUIRED => true,
            DB_VALIDATION => '/^[a-z0-9_-]{3,}$/i'
        ],
        'group_id' => [
            COL_TYPE => COL_TYPE_INTEGER,
            KEY_TYPE => KEY_TYPE_FOREIGN,
            DB_REQUIRED => true,
            FOREIGN_TABLE => 'group',
            FOREIGN_COLUMN => 'group_id'
        ],
```

### Example Select Code ###
```
#!php
<?php
    /**
     * @param $strModule
     * @param $strPerm
     * @return Retval
     */
    public function getPermission($strModule, $strPerm)
    {
        $oRet = new Retval();
        $oParams = new ParameterCollection();
        $oParams->Add(new Parameter('module_name', $strModule, DB_PARAM_STR));
        $oParams->Add(new Parameter('name', $strPerm, DB_PARAM_STR));
        $strSql = 'SELECT permission_id, module_name, name, flag, created
                     FROM permission
                     WHERE module_name = :module_name
                       AND name = :name';
        try
        {
            $oPerm = $this->DB
                ->Prepare($strSql)
                ->BindParams($oParams)
                ->Execute()
                ->Get();
            $oPerm->permission_id = (int) $oPerm->permission_id;
            $oPerm->flag = (int) $oPerm->flag;
            $oRet->Set($oPerm);
        } catch (DataException $e) {
            $oRet->AddError('Unable to query database', $e);
        }
        return $oRet;
    }
```

### Defining default data ###
The VersionController supports loading data after all tables have been defined. Where data files are held is configuration in ('application', 'paths' ,'data_files') which should be an array of folder paths holding data files. So we define a file to add our path(s) in app/config/application.json
```
#!json
{
  "paths": {
    "data_files": ["app/model/data"]
  }
}
```
The controller will then grep the defined folder(s) for any *.json files which hold an array of objects. Each object defines information needed to insert data into a specific table.

- target - string The name of the table this data should be inserted into
- timestamps - array(string) The name(s) of any column(s) which should have their value set to NOW
- identifiers - array(string) The name(s) of any column(s) which should be used to verify if this data exists in the target table
- data - array(objects) Each object here will represent a row to be inserted into the database. It should include properties for all required columns

The example below will add a read_all permission for the user module in the permission table
```
#!json
[{
  "target": "permission",
  "timestamps": ["created"],
  "identifiers": ["module_name", "name"],
  "data": [
    {
      "module_name": "user",
      "name": "read_all",
      "flag": 1
    }
  ]
}]
```
