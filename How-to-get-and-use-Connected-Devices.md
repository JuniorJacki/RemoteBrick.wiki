RemoteBrick has two ways to get a Connected Device 

| Way                          | Code example                                      | Device Data Updates?                       | Typical use case                              |
|------------------------------|---------------------------------------------------|--------------------|-----------------------------------------------|
| **Hub method**     | `hub.getDevice(Port)`                      | Yes                          | If you only need to Control the Device  |
| **Constructor**  | `new ConnectedDevice(Hub,Port)`       | No   | When you need Device Data  |

### 1. Hub method – the normal and recommended Way

```java
public class HubMethodDemo {
    public static void main(String[] args) throws Exception {

        String mac = "AA:BB:CC:DD:EE:FF";        // ← your hub

        Hub hub = Hub.connect(mac);            
        if (hub == null) {
            System.out.println("Connection failed");
            return;
        }

        ConnectedDevice device = hub.getDevice(Port.A);
        if (device != null) {
            if (device instanceof Motor motor) {
                System.out.println("Motor Power: " + motor.getPower());
            }

            if (device instanceof ColorSensor colorSensor) {
                System.out.println("Color: " + colorSensor.getColor());
            }

            if (device instanceof UltrasonicSensor ultrasonicSensor) {
                System.out.println("Distance: " + ultrasonicSensor.getDistance());
            }
        }

        // … do whatever you want …

        hub.disconnect();                             // or use try-with-resources
    }
}
```

### 2. Constructor – Specific use case to control the Device (Errors are common if Devices are not connected)

```java
public class OnlyControlDemo {
    public static void main(String[] args) throws Exception {

        String mac = "AA:BB:CC:DD:EE:FF";        // ← your hub

        Hub hub = Hub.connect(mac);            
        if (hub == null) {
            System.out.println("Connection failed");
            return;
        }

        // Motor Connected To Port A (Otherwise this code could throw Errors)
        Motor motor = new Motor(hub,Port.A)
        motor.getControl().setPosition(0).send();

        // ColorSensor Connected To Port B (Otherwise this could throw Errors)
        ColorSensor colorSensor = new ColorSensor(hub,Port.B)
        colorSensor.getControl().setPosition(0).send();

        // … do whatever you want …

        hub.disconnect();                             // or use try-with-resources
    }
}
```