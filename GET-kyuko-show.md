Returns cancellations information.


## Resource URL

http://kyuko.catchball.co/api/1/kyuko/show.json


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
|hash          |required      |class identifier|


## Example Request
`curl -i http://kyuko.catchball.co/api/1/kyuko/show.json?api_key=testing123&hash=71FA64B8E0DABC863C90007116437783`


## Example Result
```json
    {
        "item": {
            "campus_name": null, 
            "code": null, 
            "date": "2015-01-06", 
            "department": "【大学院】IS-MS", 
            "grade": null, 
            "hash": "A494D8FABA58FAB544CA8998517D3873", 
            "lecturer": "橋山", 
            "note": "IS-S「メディアシステム学」", 
            "period": {
                "from": 2, 
                "to": 2
            }, 
            "source": "http://kyoumu.office.uec.ac.jp/kyuukou/kyuukou2.html", 
            "subject": "情報メディア論２"
        }, 
        "last_update": "0001-01-01T00:00:00.0000000", 
        "message": null, 
        "university": {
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
            "message": null, 
            "names": {
                "en_us": "University of Electro-Communications", 
                "local": "電気通信大学", 
                "locale": "ja-JP"
            }, 
            "screen_name": "uec"
        }

}
```