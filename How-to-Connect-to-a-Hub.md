RemoteBrick has **exactly two ways** to get a `Hub` object.  
The only difference is **how and when** you receive the `Hub` instance.

| Way                          | Code example                                      | Blocking?          | Where you get the Hub object                  | Typical use case                              |
|------------------------------|---------------------------------------------------|--------------------|-----------------------------------------------|-----------------------------------------------|
| **Direct / Synchronous**     | `Hub hub = Hub.connect(mac)`                      | Yes (waits)        | Directly as return value                      | 99 % of all programs, demos, school projects  |
| **Indirect / Asynchronous**  | `Hub.connect(mac)` + `Hub.addListener(...)`       | Yes (can wait)  | Inside the listener callback (`newHubConnected`) | GUI apps, tools, clean async code, multi-hub  |

### 1. Direct Connection – the normal and easiest way

```java
public class DirectDemo {
    public static void main(String[] args) throws Exception {

        String mac = "AA:BB:CC:DD:EE:FF";        // ← your hub

        Hub hub = Hub.connect(mac);             // ← blocks until connected or timeout

        if (hub == null) {
            System.out.println("Connection failed");
            return;
        }

        System.out.println("Connected – Battery: " + hub.getBatteryPercentage() + "%");

        hub.getControl.display().text("Hello Java!").send();
        hub.getControl.playTone(800, 300).send();

        // … do whatever you want …

        hub.disconnect();                             // or use try-with-resources
    }
}
```

With try-with-resources:
```java
try (var hub = Hub.connect("A8:E2:C1:9C:91:02")) {
    if (hub == null) throw new RuntimeException("No hub");
    hub.display().text("Ready!").send();
    // your robot code
} // automatically closed
```

### 2. Indirect / Asynchronous Connection – non-blocking
You still call Hub.connect(mac), but if a listener is registered, the Hub is delivered later in the callback.
``` java
public static void main(String[] args) throws InterruptedException {

        // Register listener once (global for the whole application)
        Hub.addListener(new Hub.BrickListener() {

            @Override
            public void newHubConnected(Hub hub) {
                System.out.println("Hub ready: " + hub.getMacAddress());

                hub.getControl().display().text("Async OK").sendAsync();
                hub.getControl().display().animation(Animation.HEARTBEAT, true).sendAsync();

                // From now on you can use the hub exactly like in the direct way
                Motor m = (Motor) hub.getDevice(Port.A);
                if (m != null) m.getControl().runForDegrees(90, 360).send();
            }

            @Override
            public void hubDisconnected(Hub hub) {
                System.out.println("Hub disconnected: " + hub.getMacAddress());
            }
        });

        //  Connection runs in background (Another Thread)
        System.out.println("Starting connection (non-blocking)…");
        new Thread(() -> Hub.connect("AA:BB:CC:DD:EE:FF")).start();

    }
```
