DQ's executables are run with two types of files: 
  - [parameter files](#parameter-files), which comes as _Java properties_ (`key=value`) files, for controlling the program's behaviour.
  - [user-level input files](https://github.com/michaelbenedikt/pdq/wiki/Input-files), which describe a scenario that a user would like to run -- e.g. finding a plan for a query, running a plan. These typically come in _XML_. There are different input files for describing **schemas**, **queries**, **plans**
  - [data source/access metadata input files](https://github.com/michaelbenedikt/pdq/wiki/Datasource-files) . The  access meta-data describe lower-level details of how to access source data. They are are needed by the runtime module in order to execute plans. Statistical information on sources used in costing plans is stored
in a catalog file: this is used by the cost and planner modules. These files are configured once per source.

This part of the guide describes the data source and access metadata.

Schema files give high-level information about relations and access methods available on a relation.
This is sufficient for the PDQ planning module.
But they do not contain any information about how to perform an access at runtime. PDQ has separate specification files
that describe this, with different specifications supported for database-based relations, main-memory relations (data files that are read into memory) and for relations
accessed via web services. These files would typically be written only once per datasource. Assuming
datasource description files are available, PDQ users would not need to be aware of the details of these specifications.
For each access method m contained in a schema.xml file, there should be a file m.xml that contains the datasource details needed to invoke m.


###  Relational database concrete access method descriptions

A very simple datasource description describes a relation stored in a relational database.
The data source description has some basic connectivity information for the DB (see the key-value
pairs contained in \<dbproperties\> below); this is analogous to what
one finds in JDBC or ODBC. It also describes mappings between attributes in the real DB and
the attributes of the access method in the schema.xml file, allowing some renaming of attributes.
Here is an example:
 
```
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<Access access-type="DB_ACCESS_METHOD" name="m1" relation-name="customer">
    <attribute name="c_custkey" type="java.lang.Integer" input="false" mapsToRelationAttribute="c_custkey"/>
    <attribute name="c_name" type="java.lang.String" input="false" mapsToRelationAttribute="c_name"/>
    <attribute name="c_address" type="java.lang.String" input="false" mapsToRelationAttribute="c_address"/>
    <attribute name="c_nationkey" type="java.lang.Integer" input="false" mapsToRelationAttribute="c_nationkey"/>
    <attribute name="c_phone" type="java.lang.String" input="false" mapsToRelationAttribute="c_phone"/>
    <attribute name="c_acctbal" type="java.math.BigDecimal" input="false" mapsToRelationAttribute="c_acctbal"/>
    <attribute name="c_mktsegment" type="java.lang.String" input="false" mapsToRelationAttribute="c_mktsegment"/>
    <attribute name="c_comment" type="java.lang.String" input="false" mapsToRelationAttribute="c_comment"/>
    <dbProperties>
        <entry>
            <key xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xs="http://www.w3.org/2001/XMLSchema" xsi:type="xs:string">password</key>
            <value xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xs="http://www.w3.org/2001/XMLSchema" xsi:type="xs:string">root</value>
        </entry>
        <entry>
            <key xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xs="http://www.w3.org/2001/XMLSchema" xsi:type="xs:string">url</key>
            <value xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xs="http://www.w3.org/2001/XMLSchema" xsi:type="xs:string">jdbc:postgresql://localhost:5432/</value>
        </entry>
        <entry>
            <key xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xs="http://www.w3.org/2001/XMLSchema" xsi:type="xs:string">database</key>
            <value xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xs="http://www.w3.org/2001/XMLSchema" xsi:type="xs:string">tpch</value>
        </entry>
        <entry>
            <key xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xs="http://www.w3.org/2001/XMLSchema" xsi:type="xs:string">username</key>
            <value xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xs="http://www.w3.org/2001/XMLSchema" xsi:type="xs:string">postgres</value>
        </entry>
    </dbProperties>
</Access>
```

### Web service concrete access descriptions

For each access m implemented by a REST web service, we have two xml documents that describe how
m is implemented. An access specific information file m.xml tells the URL where m can be invoked
and how the input attributes and output attributes are encoded. A separate service-group file can
describe common properties shared by a group of services.
In the example below, an access method pdqWebappNationInput is described in a file pdqWbappNationInput.xml.
The file references service-group-1.xml, which contains common properties. It also references some encodings
which are defined in service-group-1.xml.

```
<service
		name="pdqWebappNationInput"
		protocol="REST"
		url="http://pdq-webapp.cs.ox.ac.uk:8080/webapp/servlets/servlet/NationInput" 
		media-type="application/xml"
		documentation=""
		result-delimiter="nation"
		service-group="service-group-1">

		<policy name="1000_items_per_page" />

		<access-method 						name="pdqWebappNationInput"  relation-name="Nation">
			<attribute name="n_nationkey"  input="true"	output="true" type="Integer"    	relation-attribute="n_nationkey" path="n_nationkey" attribute-encoding="n_nationkey"/>
			<attribute name="n_name"    			    output="true" type="String"    	relation-attribute="n_name" path="n_name"/>
			<attribute name="n_regionkey"    			output="true" type="Integer"    	relation-attribute="n_regionkey" path="n_regionkey"/>
			<attribute name="n_comment"    			    output="true" type="String"    	relation-attribute="n_comment" path="n_comment"/>
		</access-method>
</service>
```

**NEED TO FIGURE OUT WHAT THESE FILES MEAN**

```
<service-groups>
	<attribute-encoding name="apikey" type="url-param" value="AIzaSyDN1I2acLKglH3vjzVXeKbXDoSs_oNw6Jc"/>
	<attribute-encoding name="format" type="path-element" template="&#038;format=json"/>
	<attribute-encoding name="doubleslash" type="path-element" template="/{1}/{2}"/>
	<attribute-encoding name="n_nationkey" type="url-param"/>

	<usage-policy name="2000_request_per_day"
			type="uk.ac.ox.cs.pdq.datasources.services.policies.RequestAllowance"
			limit="2000" period="24h"/>
	<usage-policy name="10_request_per_second"
			type="uk.ac.ox.cs.pdq.datasources.services.policies.RequestAllowance"
			limit="10" period="1s"/>
	<usage-policy name="url_auth"
			type="uk.ac.ox.cs.pdq.datasources.services.policies.URLAuthentication"
			attribute-encoding="apikey"/>
</service-groups>
```
### Main memory access descriptions. 

An access can be implemented by reading in data from a data file. In this case the implementation description
just gives the name of the file and a mapping of attribute names.
In the example below, the access method m10 on relation nation is implemented by looking
up in a file located at ./data/nation_m10.csv : 
```
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<Access access-type="IN_MEMORY_ACCESS_METHOD" name="m10" relation-name="nation">
    <attribute name="n_nationkey" type="java.lang.Integer" input="false" mapsToRelationAttribute="n_nationkey"/>
    <attribute name="n_name" type="java.lang.String" input="false" mapsToRelationAttribute="n_name"/>
    <attribute name="n_comment" type="java.lang.String" input="false" mapsToRelationAttribute="n_comment"/>
    <attribute name="n_regionkey" type="java.lang.Integer" input="false" mapsToRelationAttribute="n_regionkey"/>
    <data-scv-file>./data/nation_m10.csv</data-scv-file>
</Access>
```

### Catalog files

Each relation may also have a catalog.properties file giving some statistical information used to cost plans.
For a relation that is stored in a database, PDQ can extract these files from reading the database manager's catalog
automatically. But for web services there must be rewritten by hand.

Here is an example catalog file for a web service:

```

RE:Profinfo				BI:m2		RT:5
RE:Udirectory				BI:m3		RT:5
RE:Profinfo		CA:0
RE:Udirectory		CA:0

```

It says that the scenario deals with 2 relations. 

**THIS EXAMPLE FROM REGRESSION MAKES NO SENSE.**
**ALSO, WHY DIDN"T WE JUST USE KEY-VALUE PAIRS?**
