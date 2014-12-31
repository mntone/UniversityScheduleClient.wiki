# GET universities

Returns the array of universities.


## Resource URL

http://kyuko.catchball.co/api/1/universities.json


## Resource Information
<dl>
  <dt>Response format</dt>
  <dd>JSON</dd>
  <dt>Require authentication?</dt>
  <dd>Yes</dd>
</dl>


## Parameters
|Field         |R/O           |Description|
|--------------|--------------|-----------|
|api_key       |required      |client identifier API key|


## Example Request
`curl http://kyuko.catchball.co/api/1/universities.json?api_key=testing123`


## Example Result
```json
{
    "items": [
        {
            "campuses": [
                {
                    "coordinates": {
                        "latitude": 35.669127, 
                        "longitude": 139.580771
                    }, 
                    "id": 1, 
                    "names": {
                        "en_us": "Sengawa", 
                        "local": "仙川", 
                        "locale": "ja-JP"
                    }, 
                    "screen_name": "shirayuri_sengawa"
                }
            ], 
            "has_cancel": true, 
            "has_extra": false, 
            "id": 0, 
            "names": {
                "en_us": "Shirayuri College", 
                "local": "白百合女子大学", 
                "locale": "ja-JP"
            }, 
            "screen_name": "shirayuri"
        }, 
        {
            "campuses": [
                {
                    "coordinates": {
                        "latitude": 35.656045, 
                        "longitude": 139.544066
                    }, 
                    "id": 2, 
                    "names": {
                        "en_us": "Chofu", 
                        "local": "調布", 
                        "locale": "ja-JP"
                    }, 
                    "screen_name": "uec_chofu"
                }
            ], 
            "has_cancel": true, 
            "has_extra": false, 
            "id": 6, 
            "names": {
                "en_us": "University of Electro-Communications", 
                "local": "電気通信大学", 
                "locale": "ja-JP"
            }, 
            "screen_name": "uec"
        }, 
        {
            "campuses": [
                {
                    "coordinates": {
                        "latitude": 35.640656, 
                        "longitude": 139.632012
                    }, 
                    "id": 3, 
                    "names": {
                        "en_us": "Setagaya", 
                        "local": "世田谷", 
                        "locale": "ja-JP"
                    }, 
                    "screen_name": "nodai_setagaya"
                }, 
                {
                    "coordinates": {
                        "latitude": 35.431911, 
                        "longitude": 139.346761
                    }, 
                    "id": 4, 
                    "names": {
                        "en_us": "Atsugi", 
                        "local": "厚木", 
                        "locale": "ja-JP"
                    }, 
                    "screen_name": "nodai_atsugi"
                }, 
                {
                    "coordinates": {
                        "latitude": 43.967673, 
                        "longitude": 144.232864
                    }, 
                    "id": 5, 
                    "names": {
                        "en_us": "Okhotsk", 
                        "local": "オホーツク", 
                        "locale": "ja-JP"
                    }, 
                    "screen_name": "nodai_okhotsk"
                }
            ], 
            "has_cancel": true, 
            "has_extra": false, 
            "id": 7, 
            "names": {
                "en_us": "Tokyo University of Agriculture", 
                "local": "東京農業大学", 
                "locale": "ja-JP"
            }, 
            "screen_name": "nodai"
        }
    ], 
    "last_update": "2014-12-27T03:37:00Z", 
    "message": null
}
```