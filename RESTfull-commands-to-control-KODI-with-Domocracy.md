### Getting TV shows list
* Request:
    * Method: GET
    * body: 

     `{"cmd":"tvshows"}`

The server response with:
* Response:
    * body:

     `{"result":"fail"}`

* Response:
    * body:

       `{"result":"ok", `
       `"tvshows":[`
       `              {"tvshowid":JSON, "label":STRING},...{}`
       `          ]`
       `}`