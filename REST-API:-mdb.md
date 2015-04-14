### List Parameters `/mdb/parameters`
Retrieve all parameter aliases under any namespace:
```
curl -XGET http://localhost:8090/simulator/api/mdb/parameters?pretty
```
```json
{
  "ids" : [ {
    "name": "SIMULATOR_ccsds-apid",
    "namespace": "MDB:OPS Name"
  }, {
    "name": "ccsds-apid",
    "namespace": "/SIMULATOR"
  } ]
}
```

Retrieve all parameter aliases for specific namespaces:
```
curl -XGET http://localhost:8090/simulator/api/mdb/parameters?pretty -d '{
  "namespaces": ["MDB:OPS Name"]
}'
```
```json
{
  "ids" : [ {
    "name": "SIMULATOR_ccsds-apid",
    "namespace": "MDB:OPS Name"
  } ]
}
```

### Dump the Mission Database `/mdb/dump`
Return the entire dump of the mission database. This is a very bad method which we would like to make more RESTful and explorable in the future, but for now it returns a java-serialized dump of `org.yamcs.xtce.XtceDb` for the specified yamcs instance. You'll need a dependency on yamcs-xtce to interpret this dump.
```
curl -XGET http://localhost:8090/simulator/api/mdb/dump?pretty
```
```json
{
  "rawMdb": "<blob encoded as Base64>"
}
```
