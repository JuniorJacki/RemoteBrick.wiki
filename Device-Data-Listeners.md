Remotebrick has 2 different Data Listeners to listen for Device Data Changes
 
| Type                          | Code example                                      |Typical use case                              |
|------------------------------|---------------------------------------------------|-----------------------------------------------|
| **Simple**     | `DataSubscriber.registerSimpleListener(...)`                      | If you want to implement event-driven logic based on the values of one device input  |
| **Complex**  | `DataSubscriber.registerComplexListener(...)`          |  If you want to implement event-driven logic based on the values of a device input and corresponding other device inputs  |

### Example

```java
public class DirectDemo {
    public static void main(String[] args) throws Exception {

        String mac = "AA:BB:CC:DD:EE:FF";        // ← your hub

        Hub hub = Hub.connect(mac);             // ← blocks until connected or timeout

        if (hub == null) {
            System.out.println("Connection failed");
            return;
        }

        Motor f = (Motor) hub.getDevice(Port.F);
        UltrasonicSensor s = (UltrasonicSensor) hub.getDevice(Port.D);

        DataSubscriber.registerComplexListener(f, Motor.MotorDataType.RelativePosition,s, UltrasonicSensor.UltrasonicSensorDataType.Distance,(motorRelativePos, distanceMeasured) -> System.out.println(motorRelativePos + " - " + distanceMeasured),0);
        DataSubscriber.registerSimpleListener(s, UltrasonicSensor.UltrasonicSensorDataType.Distance,System.out::println,0);
                
        try {
            Thread.sleep(50000);
        } catch (InterruptedException e) {
             throw new RuntimeException(e);
        }

        // … do whatever you want …

        hub.disconnect();                             // or use try-with-resources
    }
}
```

Due to the complex listener, every change in the relative position of the motor connected to port F would result in the distance measured by the ultrasonic sensor at port D being retrieved as Value Pair with the Relative Motor Position. In this example, this data gets printed in the following form: System.out.println(motorRelativePos + “ - ” + distanceMeasured).

The simple listener will also output the distance measurement from the ultrasonic sensor each time it changes.
