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

Here are the steps:
