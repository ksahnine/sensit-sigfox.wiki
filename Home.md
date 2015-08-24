# Remarques tests API Sens'it

## Périodicité des relevés de température

## Mode 
```
curl -X GET -H "Authorization: Bearer $token" https://api.sensit.io/v1/devices \
            | jq --raw-output ".data[$i].mode
```

