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
Once we receive the discoveryComplete() callback, we can use the BluetoothDeviceFinderCallback object to learn about what remote devices the BluetoothDeviceFinder found. If we know the Bluetooth friendly name of the BayouBot, which is typically BayouBot, then we can attempt a connection with that device.  Here is an example of how to get the URL of a device named BayouBout:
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
Once we have the URL, we can make the connection:
```java
BayouBot bb = new BayouBot((StreamConnection)Connector.open(URL));
```
If no exceptions occur when trying to establish communications, we now have a working connection with the BayouBot!

# Controlling the BayouBot
See the JavaDoc of the BayouBot class and other wiki pages to  learn how to use the BayouBot object.

# Putting It All Together
The following code is an example of how to make a BayouBot object from a Bluetooth device named BayouBot and  tell it to turn on and LED.
```java
import java.io.IOException;

import javax.bluetooth.DiscoveryListener;
import javax.bluetooth.RemoteDevice;
import javax.bluetooth.ServiceRecord;
import javax.microedition.io.Connector;
import javax.microedition.io.StreamConnection;

import bayoubot.core.comms.BluetoothDeviceFinder;
import bayoubot.core.comms.BluetoothDeviceFinderCallback;
import bayoubot.core.comms.BluetoothDeviceFinderListener;

public class Test {
        private static boolean complete = false;
        private static String URL;
        
        public static void main(String[] args) throws IOException {
                //We need to find the device first...
                BluetoothDeviceFinder bdf = new BluetoothDeviceFinder();
                bdf.registerListener(new BluetoothDeviceFinderListener() {
                        @Override
                        public void discoveryComplete(BluetoothDeviceFinderCallback bdfc) {
                                printResults(bdfc); //A printout of what devices exist
                                getURL(bdfc); //The string we need to connect to the BayouBot
                                complete = true; //Let the main program continue
                        }
                });
                Thread finderThread = new Thread(bdf);
                finderThread.start();
                
                //Wait for the device finder to finish by polling the complete boolean.
                while (!complete) {
                        try {
                                Thread.sleep(100);
                        } catch (InterruptedException e) {
                                e.printStackTrace();
                        }
                }
                
                System.out.println("Lookup Completed!");
                System.out.println("Connecting to: " + URL);
                BayouBot bb = new BayouBot((StreamConnection)Connector.open(URL));
                System.out.println("Connected...");
                bb.setPinMode(Pin.PIN_2, PinMode.OUTPUT); //Set Pin 2 as output
                bb.setPinState(Pin.PIN_2, PinState.HIGH); //Turn on an LED, for example
                //Do more stuff with the BayouBot
                bb.close(); //We`re finished our program
        }
        
        public static void printResults(BluetoothDeviceFinderCallback bdfc) {
                System.out.println("Local Device:");
                System.out.println("\tAddress: " + bdfc.getLocalDevice().getBluetoothAddress());
                System.out.println("\tName: " + bdfc.getLocalDevice().getFriendlyName());
                System.out.println("Remote Devices:");
                for (RemoteDevice rd : bdfc.getDiscoveredDevices()) {
                        try {
                                System.out.println("\tAddress: " + rd.getBluetoothAddress());
                                System.out.println("\tName: " + rd.getFriendlyName(true));
                        } catch (IOException e) {
                                e.printStackTrace();
                        }
                        for(ServiceRecord sr : bdfc.getServices().get(rd)) {
                                System.out.println("\t\tServiceURL: " + 
                                                sr.getConnectionURL(ServiceRecord.NOAUTHENTICATE_NOENCRYPT, false));
                        }
                        System.out.println("--------------------");
                }
                switch (bdfc.getDiscoveryType()) {
                case DiscoveryListener.INQUIRY_COMPLETED:
                        System.out.println("Inquiry Completed.");
                        break;
                case DiscoveryListener.INQUIRY_TERMINATED:
                        System.out.println("Inquiry Terminated.");
                        break;
                case DiscoveryListener.INQUIRY_ERROR:
                        System.out.println("Inquiry Error");
                        break;
                        
                default:
                        System.out.println("Unknown Response Code.");
                        break;
                }
        }
        
        private static void getURL(BluetoothDeviceFinderCallback bdfc) {
                for (RemoteDevice rd : bdfc.getServices().keySet()) {
                        try {
                                if (rd.getFriendlyName(false).equals("BayouBot")) {
                                        URL = bdfc.getServices().get(rd).get(0).getConnectionURL(ServiceRecord.NOAUTHENTICATE_NOENCRYPT, false);
                                        break;
                                }
                        } catch (IOException e) {e.printStackTrace();}
                }
        }
}
```