### Getting TV shows list
Request with method = GET:

	{"cmd":"tvshows"}

The server response if fails with body:

	{"result":"fail"}

The server response if done with body:

	{"result":"ok", 
	"tvshows":[
		{"tvshowid":JSON, "label":STRING},...{}
		]
	}

### Sending play of last episode request
Request with method = PUT:

	{"cmd":"lastepisode", "tvshowid":JSON}