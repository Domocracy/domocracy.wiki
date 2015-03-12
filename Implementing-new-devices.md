In order to support new devices, implementations must provide both android side and hub side support of the device. Below we describe the process of programming such support as well as some guidance to the underlying architecture.

## Android side
### Device
In android, there are two components that must be implemented for each new device: The device itself and at least one panel for it. A class extending Device is a representation of a physical (or virtual) device, and only one instance of such class exists for each unit of the real device (i.e. each light bulb or each media player). On the other side, Panels are the visual representation of a device in the application's interface. There can be many panels for each device (the device can be shown in more than one room or inside scenes), and a single type of device can create multiple types of panels (A media player may create both a Panel with the usual controls for volume and playbak or a shortcut panel to launch episodes of a tv show).

Regarding implementation, Device classes extend Device abstract class and must override the following methods:
`public DevicePanel createPanel(String _type, Context _context)`
This method is used as a factory to create panels that can control and monitor the device. It should use the string _type to deduce which type of panel must be created. _context is required by the constructor of all panels, so it should be passed on.

`public JSONObject action(JSONObject _stateInfo)`
This method receives information describing a state of the device -or a part of it- and must return the command that should be issued for the device to reach such state. It is usually invoked by panels or scenes.

You can also choose to override serialize method if the Device has information of its own that must be saved.
`protected JSONObject serialize()`
This method should always invoke super class' serialize and contribute to the resulting JSONObject. It must return such object, modified to include any specific data of the derived class.

### DevicePanel
For each type of panel the new device provides, one must derive the DevicePanel class. DevicePanel extends View, and thus must be constructed with a valid context (that shall be passed to the child class during construction). One may override stateChanged method if the panel needs to be notified of changes in the device.
`void stateChanged(JSONObject _state)`
_state can be either a partial or complete definition of device's state.
If the panel has information of its own, you should also override the queryCommand method.
`JSONObject queryCommand()`
This method returns a command in JSONObject format. This is the command you should issue to the device in order to exert the functionality of this pannel.

## Hub side

Technically, the only requisite to create a new type of device in the Hub is to derive Device class (and so overriding, if necessary, read and serialize methods). In most practical cases, however, one will most likely want to inherit from Actuator instead, and override the runCommand too.