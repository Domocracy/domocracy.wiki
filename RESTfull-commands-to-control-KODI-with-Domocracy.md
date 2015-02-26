### Getting TV shows list
Request:
    * Method: GET
    * body: 
	`{"cmd":"tvshows"}`

The server response if fails with body:

	`{"result":"fail"}`

The server response if done with body:

	{"result":"ok", 
	"tvshows":[
		{"tvshowid":JSON, "label":STRING},...{}
		]
	}