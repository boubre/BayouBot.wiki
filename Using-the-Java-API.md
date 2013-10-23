# Overview
This page goes over how to connect to and control a BayouBot via Bluetooth using the core Java API.  Before attempting this, the BayouBot should already be operational and ready to accept a connection.  The computer this code is run on should also have Bluetooth capabilities or a Bluetooth dongle.

# Establishing a Connection
The BluetoothDeviceFinder class takes care of finding all Bluetooth device in the area and asking about what services they offer. Here is some example code on how to use it: 
```java
BluetoothDeviceFinder bdf = new BluetoothDeviceFinder();
                bdf.registerListener(new BluetoothDeviceFinderListener() {
                        @Override
                        public void discoveryComplete(BluetoothDeviceFinderCallback bdfc) {
                                printResults(bdfc);
                                getURL(bdfc);
                                complete = true;
                        }
                });
                Thread finderThread = new Thread(bdf);
                finderThread.start();
                
                while (!complete) {
                        try {
                                Thread.sleep(100);
                        } catch (InterruptedException e) {
                                e.printStackTrace();
                        }
                }
                
                System.out.println("Lookup Completed!");
```

# Creating the BayouBot Object

# Controlling the BayouBot