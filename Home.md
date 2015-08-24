# Remarques tests API Sens'it

Tests réalisé à l'aide des utilitaires suivants :

- [cURL](http://curl.haxx.se/)
- [jq](https://stedolan.github.io/jq/)

## 1. Périodicité des relevés de température

- Périodicité de 24 h par défaut :

![Périodicité temp](https://raw.githubusercontent.com/ksahnine/sensit-sigfox/master/img/config_temp.png)

- Consultation des derniers relevés de température : 

```
curl -s -X GET -H "Authorization: Bearer $token" https://api.sensit.io/v1/devices/2289/sensors/7979 | jq
```

Résultat : 
```
{
  "results": 1,
  "data": {
    "history": [
      {
        "data": "26.5:27.0",
        "date_period": "2015-08-24T15:02Z",
        "date": "2015-08-24T16:02Z"
      },
      {
        "data": "26.5",
        "date": "2015-08-24T16:02Z"
      },
      {
        "data": "26.5:27.5",
        "date_period": "2015-08-24T14:02Z",
        "date": "2015-08-24T15:02Z"
      },
      {
        "data": "26.5",
        "date": "2015-08-24T15:02Z"
      },
      {
        "data": "27.0",
        "date": "2015-08-24T14:02Z"
      },
      {
        "data": "27.0:27.5",
        "date_period": "2015-08-24T13:02Z",
        "date": "2015-08-24T14:02Z"
      }
    ],
[....]
  }
}
```
**Observation** : j'ai l'impression que le relevé s'effectue toutes les heures.

## 2. Mode complet

- Activation du mode complet :

![Mode complet](https://raw.githubusercontent.com/ksahnine/sensit-sigfox/master/img/mode_complet.png)

- Consultation du mode via le service `/v1/devices` :
```
$ curl -s -X GET -H "Authorization: Bearer $token" https://api.sensit.io/v1/devices | jq ".data[0].mode"

3
```

- D'après la doc de l'API, mode `3` ~  *sound mode*. 

```
curl -s -X GET -H "Authorization: Bearer $token" https://api.sensit.io/v1/devices/2289/sensors/7979 | jq
```

**Question** : L'API ne devrait elle pas retourner `4` (*complete mode*) ?

## 3. Capteur de son
En interrogeant l'API (le device étant en mode complet) on constate que 3 capteurs sont actifs :
```
curl -s -X GET -H "Authorization: Bearer $token" https://api.sensit.io/v1/devices/2289 | jq ".data.sensors[].sensor_type"

"temperature"
"motion"
"button"
```
**Question** : le capteur de son est il actif ?
