# Remarques tests API Sens'it

## Périodicité des relevés de température

## Mode

- Activation du mode complet

![Mode complet](https://raw.githubusercontent.com/ksahnine/sensit-sigfox/master/img/mode_complet.png)

```
$ curl -s -X GET -H "Authorization: Bearer $token" https://api.sensit.io/v1/devices | jq ".data[0].mode"

3
```

