### Retrieve multiple parameters `/parameter/_get`
```
curl -XGET http://localhost:8090/simulator/api/parameter/_get?pretty -d '
  {
    "list": [
      {"name":"/YSS/SIMULATOR/Longitude"},
      {"name":"/YSS/SIMULATOR/Latitude"},
      {"name":"/YSS/SIMULATOR/Altitude"}]
     ,"timeout":2000}
  }'
```

POST /parameter/_set

GET /parameter/parameter_fqname

POST /parameter/parameter_fqname 