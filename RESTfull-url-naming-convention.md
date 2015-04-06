The following diagram shows how to compose URLs

    IP/
     |--->Config/
     |      |--->`User_Id`
     |--->Admin/
     |      |--->`User_Id`
     |--->user/
     |      |--->`User_Id`/
     |            |--->room/
     |                     |--->`Room_Id`
     |            |--->device/
     |                     |--->`Device_Id`
     |            |--->deviceList
     |--->Public/
     |      |--->InfoHub
     |      |--->RegisterUser



Example:  `localhost/public/InfoHub/` or `localhost/user/Timmy/room/LivingRoom`


* Config urls:
      * `User_Name`:
            * asdasd
* Admin urls:
      * `User_Name`:
            * asdasd
* User: Access to user's entities (Rooms, devices, etc.)
      * room:
            * `Room_Id`:
                  * asdasd

