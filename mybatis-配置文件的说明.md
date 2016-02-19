mybatis的配置文件一般包括全局设置、数据库连接信息、要执行的sql mapper文件等信息，
例如如下的<configuration>标签内的配置信息：

    <settings>
        <!-- Globally enables or disables any caches configured in any mapper under this configuration -->
        <setting name="cacheEnabled" value="true"/>
        <!-- Sets the number of seconds the driver will wait for a response from the database -->
        <setting name="defaultStatementTimeout" value="3000"/>
        <!-- Enables automatic mapping from classic database column names A_COLUMN to camel case classic Java property names aColumn -->
        <setting name="mapUnderscoreToCamelCase" value="true"/>
        <!-- Allows JDBC support for generated keys. A compatible driver is required.
        This setting forces generated keys to be used if set to true,
         as some drivers deny compatibility but still work -->
        <setting name="useGeneratedKeys" value="true"/>
    </settings>

    <environments default="development">
        <environment id="development">
            <transactionManager type="JDBC"/>
            <dataSource type="POOLED">
                <property name="driver" value="your driver type"/>
                <property name="url" value="db url"/>
                <property name="username" value="db userName"/>
                <property name="password" value="db password"/>
            </dataSource>
        </environment>
    </environments>

    <mappers>
        <mapper resource="sql mapper file"/>
    </mappers>