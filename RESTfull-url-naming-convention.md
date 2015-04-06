The following diagram shows how to compose URLs

    IP/
     |--->Config/
     |      |--->User_Name
     |--->Admin/
     |      |--->User_Name
     |--->user/
     |      |--->User_Id/
     |            |--->room/
     |                     |--->Room_Id
     |            |--->device/
     |                     |--->Device_Id
     |            |--->deviceList
     |--->Public/
     |      |--->InfoHub
     |      |--->RegisterUser



Example:  `localhost/public/InfoHub/` or `localhost/user/Timmy/room/LivingRoom`


* Config urls:
      * `User_Name`:
            * ...