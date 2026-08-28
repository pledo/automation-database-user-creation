## Database user creation 

#### Description:

- Cli format, with paremters (with default values)
- Tests and validations:
    - Connection tests: admin/user creator initial connection test
    - new user connection test
    - new user ro/rw validation, with temp table creation and deletion.

- Problems:
    - Tables's owner, only the owner can provide future permissions.
    - 3 passwords should be passed: admin, table's owner, and new user.
    - big cli parameter line, maybe provide an yaml config file, requiring only the config file location parameter.
    - multiple sql template options, for now the first release will create only ro user.
        - PRove an optoin to define a specific sql template.
    

ToDo:
    - First version should create a RO user using config file with the parameter.
        - Parameters's list:
            - database's hostname
            - database's port
            - database's database
            - admin user's name and password (user and grant permissions)
            - new user's name and password
            - Table's owner user's name and password.
            - output file's location and name
            - template to be used.
        - Tests:
            - admin's user connection validation.
            - admin should create a temp table
            - new's user connection and permission's validation
        - Create a default ro template, 
        - output default location and name= sql/databaseName-ro-user-name-readonly sufix.sql
        -