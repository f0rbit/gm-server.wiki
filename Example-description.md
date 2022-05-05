# Basic Raw Server Documentation
This is an article describing the example project found in [examples](../blob/master/examples/basic-raw-server).

## Navigation
- [Server](#server)
    - [Initialisation](#server-initialisation)
    - [Packets](#server-packets)
    - [Logic](#server-logic)
- Client
    - Initialisation
    - Packets
    - Logic
***
## Server

For the example, this uses the version `1.1`, there may be a newer version available, but the code may differ.

### Server Initialisation
Firstly, start a new gradle project and then edit the build.gradle to include
```gradle
// build.gradle

repositories {
    ...
    maven { url 'https://jitpack.io' }
    ...
}

dependencies {
    ...
    implementation 'dev.forbit:gm-server:1.1'
    ...
}
```
This will import the `gm-server` library for use within your application. You may need to `shade` the library inside your application if you want to run it on another system.

This project does also use `lombok`, however the version shouldn't matter for this example.
```gradle
// build.gradle

dependencies {
    ...
    compileOnly 'org.projectlombok:lombok:1.18.24'
    annotationProcessor 'org.projectlombok:lombok:1.18.24'

    testCompileOnly 'org.projectlombok:lombok:1.18.24'
    testAnnotationProcessor 'org.projectlombok:lombok:1.18.24'
    ...
}
```

Now, going inside the java files, we want to start by creating a `Server` class that extends `RawServer`, which is the protocol we will implement. The other option is `GSONServer`, but this is slightly more complex to describe what is happening on the client side.
```java
// Server.java

public class Server extends RawServer {

    public Server(ServerProperties proerties) {
        super(properties);
    }

    @Override public void onConnect() {
        // ... connect logic
    }

    @Override public void onDisconnect() {
        // ... disconnect logic
    }

    ...
```
This is pretty boilerplate code, with no logic implemented yet. Now that we have our `Server` class, we need a simple main function to call it.
```java
// EntryPoint.java

public class EntryPoint {

    public static void main(String[] args) {
        Utilities.addLogOutputFile(Level.ALL, "./build/output.log");
        ServerProperties properties = new ServerProperties("localhost", 21238, 22238);
        Server server = new Server(properties);
        server.init();
        Utilities.getLogger().info("Started up server in main thread!");
    }
}
```
This main function does several different things. Firstly, it creates a log file with `Utilities.addLogOutputFile()`, all logging should be done through `Utilities.getLogger()`, and this will both print to the console and to the log file.
Then we create a `ServerProperties` instance with the address we want to host on and two ports, one for `TCP` and the other for `UDP`. These port numbers were chosen at random and can be anything you want.
Finally, `server.init()` is called and this starts the server threads and begins the connection servers.
### Server Packets
The server implements two custom packets, [`DisconnectPacket`](../blob/master/examples/basic-raw-server/server/src/main/java/dev/forbit/networking/packets/DisconnectPacket) and [`LocationPacket`](../blob/master/examples/basic-raw-server/server/src/main/java/dev/forbit/networking/packets/LocationPacket)

#### `Location Packet`
The `LocationPacket` is sent by the client whenever they move their character. As it is a frequently sent packet, and the information isn't necessary, it is sent via UDP. Essentially, whenever a `LocationPacket` is received, the server updates this location, and then broadcasts this clients updated location to all other connected clients.
```java
// LocationPacket.java

public class LocationPacket extends RawPacket {
    @Setter int x;
    @Setter int y;
    @Setter UUID ID;

    @Override public void fillBuffer(GMLOutputBuffer buffer) {
        buffer.writeS32(x);
        buffer.writeS32(y);
        buffer.writeString(ID.toString()); // write the clients UUID
    }

    @Override public void loadBuffer(GMLInputBuffer buffer) {
        x = buffer.readS32();
        y = buffer.readS32();
    }

    ...
```
This code shouldn't need too much explanation, aside from perhaps the writing of the `UUID` in the packet. The `UUID` is sent to each client, so that the clients can keep track of multiple clients. This will become clearer in the client logic section, where essentially a new object is created for each unique `UUID` received via the `LocationPacket`s.
```java
// LocationPacket.java

    ...

    @Override public void receive(Client client) {
        Server server = (Server) this.getServer().getServer();
        server.getLocations().put(client, new Location(x, y));
        // broadcast location to all other clients
        server.broadcastLocation(client);
    }
}
```
The line `Server server = (Server) this.getServer().getServer()` looks overly complex and confusing, and admittedly it is, but what's happening is `this.getServer()` returns the `ConnectionServer` which the packet was received on, either a `TCPServer` or `UDPServer`. And then the `ConnectionServer#getServer()` method returns the abstract `Server` object, and then finally this is cast to the custom `Server` class that we created earlier.

#### `Disconnect Packet`
The `DisconnectPacket` is sent **by** the server to all other connected clients when another client disconnects. This distinction is important, as it should never be sent from the client to the server. This won't break anything, it just won't have the expected behaviour.
```java
// DisconnectPacket.java

public class DisconnectPacket extends RawPacket {
    @Getter @Setter UUID ID;

    @Override public void fillBuffer(GMLOutputBuffer buffer) {
        buffer.writeString(ID.toString());
    }

    @Override public void loadBuffer(GMLInputBuffer buffer) {
        // we should never receive a disconnect buffer
    }

    @Override public void receive(Client client) {
        // we should never receive this packet
    }
}
```
The code in this packet is extremely straight foward. We simply load up the `UUID` of the disconnected client and write it to our clients.

### Server Logic

Before we dive deep into the logic on the server side, we need to create a `Location` data class. 

```java
// Location.java

public @Data class Location {
    int x;
    int y;

    public Location(int x, int y) {
        setX(x);
        setY(y);
    }
}
```
Inside the `Server` class, we're first going to start by creating a `Map` that keeps track of all our client's locations.
```java
// Server.java

    ...
    @Getter private final Map<Client, Location> locations = new HashMap<>();
    ...
```
Now we need to firstly create two methods, one for sending the location of a client to another client, and then one to broadcast the location of one client to all other clients.
```java
// Server.java
    
    ...
    private void sendLocation(Client client, Client c) {
        if (client.equals(c)) { return; }
        var packet = new LocationPacket();
        var location = getLocations().get(c);
        packet.setX(location.getX());
        packet.setY(location.getY());
        packet.setID(c.getUUID());
        this.sendPacketUDP(client, packet);
    }

    public void broadcastLocation(Client c) {
        getClients().forEach(client -> sendLocation(client, c));
    }
    ...
```
The `sendLocation` method sends the location of `c` to `client`. The `broadcastLocation` method sends all connected clients to location of client `c`.

Lastly, we now need to change the `onConnect` and `onDisconnect` behaviour.
```java
    ...
    @Override public void onConnect(Client client) {
        // send all the other connected clients locations to this client
        locations.keySet().forEach(c -> sendLocation(client, c));
    }

    @Override public void onDisconnect(Client client) {
        locations.remove(client);
        var packet = new DisconnectPacket();
        packet.setID(client.getUUID());

        getClients().forEach(c -> sendPacketTCP(c, packet));
    }
    ...
```
When a new client connects, we want to send them the locations of all previously connected clients, which is what happens in `onConnect`. And then on the disconnect of a client, we tell all the other clients that this client has disconnected.

This is it for the Server.