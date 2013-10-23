# Overview
This page goes over how to connect to and control a BayouBot via Bluetooth using the core Java API. Before attempting this, the BayouBot should already be operational and ready to accept a connection.  The computer this code is run on should also have Bluetooth capabilities or a Bluetooth dongle. This page also assumes that the reader is somewhat familiar with Java.

# Establishing a Connection
Establishing a connection with the BayouBot is the most difficult aspect of using the BayouBot Java API. Generally, making contact with the BayouBot involves searching the area for Bluetooth devices using the BluetoothDeviceFinder class and then using the resulting information to establish a connection with the BayouBot.

## The BluetoothDeviceFinder
The BluetoothDeviceFinder class takes care of finding all Bluetooth device in the area and asking about what services they offer. Here is some example code on how to use it: 
```java
BluetoothDeviceFinder bdf = new BluetoothDeviceFinder();
bdf.registerListener(new BluetoothDeviceFinderListener() {
        @Override
        public void discoveryComplete(BluetoothDeviceFinderCallback bdfc) {
                //respond to task completion
        }
});
Thread finderThread = new Thread(bdf);
finderThread.start();
```
The BluetoothDeviceFinder was designed to asynchronously discover Bluetooth devices, as this task can take a while, and the above code reflects how to use the device finder in that fashion. The registerListener()  method allows for the calling code to register a callback, which in this code is accomplished via an anonymous inner class.  Once finderThread.start() is called, the device finder will run in its own thread and when it is finished its search, it will call the discoveryComplete() method in the registered listener.  The calling code is then able to respond to this event in whatever manner it chooses.

## Using the BluetoothDeviceFinderCallback to make a connection
Once we receive the discoveryComplete() callback, we can use the BluetoothDeviceFinderCallback object to learn about what remote devices the BluetoothDeviceFinder found. If we know the Bluetooth friendly name of the BayouBot, which is typically BayouBot, then we can attempt a connection with that device.  Here is an example:
```java
private static String getURL(BluetoothDeviceFinderCallback bdfc) {
        for (RemoteDevice rd : bdfc.getServices().keySet()) {
                try {
                        if (rd.getFriendlyName(false).equals("BayouBot")) {
                                return bdfc.getServices().get(rd).get(0).getConnectionURL(ServiceRecord.NOAUTHENTICATE_NOENCRYPT, false);
                        }
                } catch (IOException e) {e.printStackTrace();}
        }
}
```

# Creating the BayouBot Object

# Controlling the BayouBot