# Calimap을 위해서 필요한 API

* 기능 1. 알파벳을 전달하면 알파벳 문자열 그림 & 메타정보(centre, lat/long) 전달
  * METHOD: GET => /api/v1/alphabet/text=calicali
  * RETURN: JSON
```json   
    { 
	"text": "abc",
	"cali": [{
		"image": "http://.....png", 
		"geo": {
			"type": "Feature",
			"geometry": {
				"type": "Point",
				"coordinates": [125.6, 10.1]
			},
			"properties": {
				"name": "a"
			}
		},
		"zoom": 4
	}]
    }
```

* 기능 2. 오늘의 한마디
  * METHOD: GET => /api/v1/alphabet/today
  * RETURN: JSON 기능1과 동일