## Environment variables
Examples for mandatory and defaults for optional variables in single quote marks.

### Mandatory
* **HARVESTING_API_URL**
Endpoint to use in full length: 
'http://dummy.fi/oai/request'

* **HARVESTING_API_METADATA**
Metadata prefix for OAI: 'kk' (https://www.openarchives.org/OAI/openarchivesprotocol.html#ListRecords)

* **HARVESTING_API_FILTER**
Filtering XPath (https://www.w3schools.com/xml/xpath_syntax.asp) rule to exclude all <record> xml-nodes in <ListRecords> that do not have metadata field matching rule: '@qualifier="issued" and @value>"2018"' or '@qualifier="available"'
 (https://www.npmjs.com/package/filterxml)

* **HARVESTING_API_FILTER_NAMESPACE**
Namespace used in filtering: 'http://kk/1.0' (https://www.npmjs.com/package/filterxml)

### Optional
* **POLL_INTERVAL** Polling interval in ms: '1800000' = 30minutes
* **POLL_CHANGE_TIMESTAMP_FILE** File that timestamp is saved: '.poll-change-timestamp.json'
* **HEALTH_CHECK_PORT** Used to start utility health check service: ''