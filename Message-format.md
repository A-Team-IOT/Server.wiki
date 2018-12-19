Connection:
A connection event happens the first time a new device connects to the server with a new socket. The connecting device should send it's device id as data in the initial connection. This will allow the server to know that it's a device connection and not a webpage and act accordingly.

????????????????????????????????????
io.on(‘connection’, function(socket) {

	let isDevice = socket.isDevice;
});
????????????????????????????????????

Register:
Identify UI components.
socket.on(“register”, handler[event]);
//props can have any number of properties, as defined in the UI component.
{
"email": String, 
"password": String, 
"id": String, 
"components": [{ "component_type": String, 
"id": String, 
"props": {"key": String, “Key”: String} 
}]
}     

Event:
A change on the board was sent to the server for a defined value on a defined UI component.
socket.on(“event”, handler[event]);
//Only properties of this component that have changed should be sent. If there are no changes,
//this will not cause any harm to send, but will be wasteful.
{
"id": String, 
"componentId": String, 
“Props”: [{ "propName": String,
		 "propValue": String
]}
}

Event to device:
io.sockets.emit(deviceID, data);
client.on(deviceID, light); //From Board
//Data is sent on a listener on the deviceID, so that’s not needed. Component id will //likely be used to identify what functions to call, and data will be the single //associated piece of data. This could be expanded, but I can’t think of a use case //for receiving more than one piece of data for a single component.
{
"componentId": String, 
“data”: String
}
