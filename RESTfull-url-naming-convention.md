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
     |            |--->devicesList
     |            |--->searchDevices
     |--->Public/
     |      |--->InfoHub
     |      |--->RegisterUser



Example:  `localhost/public/InfoHub/` or `localhost/user/Timmy/room/LivingRoom`

**Config urls**:
* `User_Name`:
      * ...

**Admin urls**:
* `User_Name`:
      * ...

**User**: Access to user's entities (Rooms, devices, etc.)
* room/`Room_Id`: Url to put and get information about rooms.
      * `GET`: 
      * `PUT`: 
* device/`device_Id`: Url to put and get information and states to an especific device.
      * `GET`: 
      * `PUT`: 
* devicesList: Url to get device Ids from the hub.
      * `GET`: server response with a json with an array list of devices id.
* searchDevices: Url to make hub search new devices.
      * `GET`: 

**Public**
* InfoHub: Url to get hub's infomation.
* RegisterUser: Url to register new users into the hub.
