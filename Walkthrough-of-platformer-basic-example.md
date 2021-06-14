This is going to be a quick run down on how the [platformer-basic](https://github.com/f0rbit/gm-server/tree/main/example/platformer-basic) example works.

- [Initialisation](#initialisation)
- [Server](#server)
  - [Packets](#packets)
- [Client](#client)
***
### Initialisation
The process for this may vary, but for the example we're using version `1.0.3`, and we're going to be using gradle as our build manager. So I've started a blank gradle project, and my build.gradle looks like this
```gradle
plugins {
    id 'java'
}

group 'dev.forbit'
version '1.0-SNAPSHOT'

repositories {
    mavenCentral()
    maven {
        url "https://jitpack.io"
    }
}

dependencies {
    implementation 'com.github.f0rbit:gm-server:1.0.3'
}
```
_for the purposes of keeping this page shorter, I removed all the JUnit testing stuff since it's never used, however it is in the repo._

### Server
After building the project to and making sure the dependency is found, it's time to start making the implementation. To start off with, I'm going to create my own instance of `ServerInstance`
```java
package dev.forbit.platform;

import dev.forbit.server.Client;
import dev.forbit.server.ServerInstance;

import java.util.Map;
import java.util.logging.Level;

public class Server extends ServerInstance {

    public Server(Level logLevel, Map<String, String> variables) {
        super(logLevel, variables);
    }

    @Override public void onConnect(Client client) {

    }

    @Override public void onDisconnect(Client client) {

    }
}
```
This is pretty simple Java stuff here, we're creating a `Server` object which inherits all the methods from `ServerInstance`, except for onConnect and onDisconnect, which are just events fired. These can be ignored completely. And the constructor takes two parameters, `logLevel` and `variables`. `logLevel` is simply the lowest level of logging we want to see. Set this to `Level.INFO` unless you want to see every packet being recieved and sent for debugging.

Then, in order to actually have a runnable project, we of course need a `main(String[] args)` function, so I've implemented that in a class called `Main`
```java
package dev.forbit.platform;

import java.util.HashMap;
import java.util.logging.Level;

public class Main {
    public static void main(String[] args) {
        HashMap<String, String> variables = new HashMap<>();
        variables.put("TCP_PORT", "40938");
        variables.put("UDP_PORT", "40939");
        variables.put("QUERY_PORT", "40940");
        variables.put("ADDRESS", "localhost");

        Server server = new Server(Level.ALL, variables);
        server.getLogger().info("Server started!");
    }
}
```
Here we're creating an instance of `Server` which we made earlier, and setting the `variables` objects. Usually this would be passed through with System.getenv(), but since it's a demonstration I figured might as well hard-code it. The port numbers are all random, it doesn't matter what these are as long as no other service is running on them.
#### Packets
Now we'll create the last thing we need on the server side, the `LocationPacket`
```java
package dev.forbit.platform.packets;

import dev.forbit.platform.Server;
import dev.forbit.server.Client;
import dev.forbit.server.logging.NotImplementedException;
import dev.forbit.server.packets.Packet;
import dev.forbit.server.utility.GMLInputBuffer;
import dev.forbit.server.utility.GMLOutputBuffer;

public class LocationPacket extends Packet {
    Location location;
    Client client;

    @Override public void fillBuffer(GMLOutputBuffer buffer) throws NotImplementedException {
        buffer.writeString(client.getId().toString());
        buffer.writeF64(location.getX());
        buffer.writeF64(location.getY());
    }

    @Override public void load(GMLInputBuffer buffer) throws NotImplementedException {
        location = new Location(buffer.readF64(), buffer.readF64());
    }

    @Override public void receive(Client client) throws NotImplementedException {
        // broadcast message to all client (except the one who sent the packet)
        this.client = client;
        for (Client c : getDataServer().getInstance().getClients()) {
            if (c.equals(client)) continue;
            getDataServer().send(c, this);
        }
    }
}
```
Okay there's a bit more to unpack here. So the `Packet` class requires each Packet to have 3 functions, `recieve(Client)`, `load(GMLInputBuffer)`, and `fillBuffer(GMLOutputBuffer)`. The `recieve(Client)` function is called when a Packet is sent to the server and the Packet has been loaded. It gets called milliseconds after the `load(GMLInputBuffer)` method gets called. The `load` function is where all the information from the buffer should be read and passed into variables inside the packet. Then you can reference these variables inside the `recieve` function, as the packet is the same object. The `fillBuffer` function is called when the packet is being sent to a client, whenever you call `DataServer.send()`.

This code also contains reference to a `Location` class, which simply holds x and y coordinates 
```java
package dev.forbit.platform.packets;

import lombok.Getter;
import lombok.Setter;

public class Location {

    @Getter @Setter double x;
    @Getter @Setter double y;

    public Location(double x, double y) {
        setX(x);
        setY(y);
    }
}
```
This class uses lombok's Getters and Setters so we'll need to add those into our `build.gradle`. All that requires is declaring these dependencies
```gradle
compileOnly 'org.projectlombok:lombok:1.18.20'
annotationProcessor 'org.projectlombok:lombok:1.18.20'

testCompileOnly 'org.projectlombok:lombok:1.18.20'
testAnnotationProcessor 'org.projectlombok:lombok:1.18.20'
```
Althought the bottom two aren't necessary as there are no test cases as stated earlier.

Finally, in order to actually run the program we made, we need to create an executable jar. Since we're using methods from a dependency, we need to `shade` those in. We do this with the `shadow` plugin. To apply this we append the following sections in our `build.gradle` file.
```gradle
plugins {
    ..
    id 'com.github.johnrengelman.shadow' version '7.0.0'
}
```
```gradle
dependencies {
    shadow gradleApi()
    shadow localGroovy()
    ..
}
```
And finally we now need to specify where our main-class is located, and we'll also create a task that does the `build` and `shadowJar` task together for simplicity's sake.

These are added to the end of the `build.gradle` file.
```gradle
jar {
    manifest {
        attributes (
            'Main-Class': 'dev.forbit.platform.Main'
        )
    }
}
task install {
    dependsOn build
    dependsOn shadowJar
}
```
That should be everything done for the Server. Now we just need to implement our client.

### Client
Now to start off with, I've copied everything from the `client-template` project and just cleaned it up a bit.

First we need to point the client to our servers, by setting a couple macros inside the `networking` script
```gml
#macro TCP_PORT 40938 // port that the TCP server is ran on
#macro UDP_PORT 40939 // port that the UDP server is ran on
#macro ADDRESS "localhost" // address of both servers.
```
Then, inside the `handle_packet()` function right underneath the `macro` section, we'll add this case to the switch statement
```gml
case "dev.forbit.platform.packets.LocationPacket": {
    var client_id = buffer_read(buffer, buffer_string);
    var client_x = buffer_read(buffer, buffer_f64);
    var client_y = buffer_read(buffer, buffer_f64);
    var instance = get_network_client(client_id);

    if (instance == noone) {
        show_debug_message("ERROR");
        return;
    }
    instance.x = client_x;
    instance.y = client_y;			
}
```
The most important part of this is making sure the case matches our package and class name on the server, the `dev.forbit.platform.packets.LocationPacket` **must** match the server's className, or else everything will break.

Okay so here we're basically just reading all the data from the buffer that we wrote too inside our server. And then we're getting an instance of an `obj_other_player` based on the client_id, which is their `uuid` on the server. This function is detailed below
```gml
function get_network_client(uuid) {
    var inst = noone;
    with (obj_other_player) {
        if (network_id == uuid) {
            inst = id;	
        }
    }
    if (inst == noone) {
        inst = create_network_client(uuid, 0, 0);
    }
    return inst;
}

function create_network_client(uuid, client_x, client_y) {
    var inst = instance_create_layer(client_x, client_y, "Instances", obj_other_player);
    inst.network_id = uuid;
    return inst;
}
```
This loops through every active instance of `obj_other_player`, and tries to find one with a matching `uuid`. If it can't it then creates a new instance and sets its `network_id` to `uuid`. The next time we call this function, it should return the matching instance.

Finally, we have the `obj_player` object, which has two events. 

Create Event
```gml
hspd = 0;
vspd = 0;

function onFloor() {
    return place_meeting(x,y+1,obj_floor);
}

function move() {
    if (place_meeting(x+hspd,y,obj_floor)) {
        while (!place_meeting(x+sign(hspd),y,obj_floor)) x += sign(hspd);
        hspd = 0;
    }
    x += hspd;

    if (place_meeting(x,y+vspd,obj_floor)) {
        while (!place_meeting(x,y+sign(vspd),obj_floor)) y += sign(vspd);	
        vspd = 0;
    }
    y += vspd;
}

function fall() {
    if (!onFloor()) {
        vspd += 1;
    } else {
        vspd = 0;	
    }
}
```
This event just has some basic platformer movement functions so that the code in our `step` event doesn't get too large.

Step Event
```gml
var move_x = keyboard_check(ord("D"))-keyboard_check(ord("A"));
var move_jump = keyboard_check_pressed(vk_space) || keyboard_check_pressed(ord("W"));

if (move_jump && onFloor()) vspd = -15;
hspd = move_x*4;


var origin_x = x;
var origin_y = y;

move();
fall();

if (origin_x != x || origin_y != y) {
    // move
    send_move_packet();
}
```
The only thing of interest here is the `send_move_packet()` function. This is what transmits our location to the server. We don't want to send this every single step or else it will overload the server, we only want to send it if we've moved during this frame, which is the reason for the `origin_x != x || origin_y != y`.

This function I've placed at the bottom of the networking script file, but it'd probably be better to go in it's own file along with all the other send packets.
```gml
function send_move_packet() {
    var buffer = buffer_create(256, buffer_fixed, 1);
    buffer_write(buffer, buffer_string, "dev.forbit.platform.packets.LocationPacket");
    buffer_write(buffer, buffer_f64, x);
    buffer_write(buffer, buffer_f64, y);
    network_send_raw(global.udp_socket, buffer, buffer_tell(buffer));
}
```
The highlight here is making sure that the first thing in the buffer is the `header`. The `header` refers to the package and class name of the packet on the server, and **must** match identically. Then we're simply writing everything that we expect to be loading on the server side, our x and y position. Then we're sending it using the `global.udp_socket`, since it's not crucial that the server recieves this, we don't really care if it gets lost, therefore we'll take speed over security in this case. There is also `global.tcp_socket` that should be used for important messages.

And that concludes the rundown. If you have any question feel free to Contact Me, there are links on my [website](https://forbit.dev/contact)


