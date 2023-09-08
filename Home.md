Welcome to the proxy-for-snowflake-connection wiki!
When you have fill information in the snowflake python connector as below:
`ctx = snowflake.connector.connect(
    role='ROLE_NAME',
    user='USER_NAME',
    password=os.environ.get('SNOW_PASSWORD'),
    account='ACCOUNT_LINK',
    warehouse='WAREHOUSE_NAME',
    database='DB_NAME',
    schema='SCHEMA_NAME'
    )`

This should work well except no proxy implemented in the Internet connection. When a proxy connection is not found, the error message would be like: IP address ###.##.##.## is not allowed to access Snowflake. Contact your account administrator. Then there is a simple way to turn on the proxy server in Windows OS without changing the code above.

Here are the steps you would see in Settings:

### 1. 
![1](https://github.com/JuilienH/proxy-for-snowflake-connection/assets/22305109/6dba1021-47cb-45cd-bce6-6abfff2db567)
### 2. 
![2](https://github.com/JuilienH/proxy-for-snowflake-connection/assets/22305109/fd6b8790-c0d4-49cd-a683-55e2c4fe01bc)
### 3. 
![3](https://github.com/JuilienH/proxy-for-snowflake-connection/assets/22305109/9e5f9cf7-3baa-4cc2-b959-1f14055616d6)

You would still need to proxy server address and port from the administrator for the last step and save it after you turn it on.

