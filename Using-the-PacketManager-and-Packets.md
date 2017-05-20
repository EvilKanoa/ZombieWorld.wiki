# Packets in ZWG
To ease the pain of communication between the game server and the client, a robust and concise packet library has been developed. This library consists of two main components including the Packet class and the PacketManager.

## Packet
The Packet class is how you will create your own packets to exchange information. To create a packet you simply subclass the Packet class, add the fields for the data you want transferred, and then add any necessary logic. The design of packets is still quite flexible.

When creating a new packet and extending the original Packet class, you will only have one required method: `byte getId()` which is required for identifying your packet. In the future, a concrete list of all IDs will be developed so for now just chose an unused ID and move along.

The most important and vital aspect of packets is transferring data, to do that you simply add any `public` field to your packet and annotate it. Let's say we had a simple `PlayerMovedPacket`.

    public class PlayerMovedPacket extends Packet {
    
        public byte getId() {
            return 0x01;
        }
    
    }

Now we want to add the new x, y, and z position that the player has moved to. (In the real world, there would probably be a lot more information. But, for now, we will simply keep this a hypothetical example.)

    public int xPos;
    public int yPos;
    public int zPos;

After we have this data within the class itself, we just need to add a little extra so the packet library is aware that you want these fields to be set over the network. We use the `@PacketData` annotation to do this. `@PacketData` has an optional field `length` that must be set to the correct length if you're sending an array.

    @PacketData
    public int xPos;
    @PacketData
    public int yPos;
    @PacketData
    public int zPos;

At the moment, the packet library only supports the following data types: `byte`, `char`, `short`, `int`, `float`, `double`, and `long`.
Putting this all together gives us the simple `PlayerMovedPacket` class:

    public class PlayerMovedPacket extends Packet {
    
        @PacketData
        public int xPos;
        @PacketData
        public int yPos;
        @PacketData
        public int zPos;
    
        public byte getId() {
            return 0x01;
        }
    
    }

You may build and construct this packet however you want, but the library does not care as long as it knows what must be sent and received. This keeps the network data size at a minimum to ensure low latency (in addition to transitioning to a UDP backend) and a fast throughput.

The only thing left is to make your current (or the games current) `PacketManager` aware of this new packet. This can be done on any `PacketManager` by calling `boolean PacketManager#registerPacket(Class<? extends Packet>)`. The function returns whether or not the packet was newly registered (`true`) or previously registered (`false`).

## PacketManager
The `PacketManager` provides and concise and fast method to parse and build bytes for `Packet`s. It also is used to remember all currently registered `Packet`s so the server and client are able to read directly from the network into the correct `Packet` object. At the moment, whenever you build bytes from a `Packet`, the `PacketManager` will automatically register the packet so any future packets of that type may be received correctly.

To send a `Packet`, the process may differ depending upon Server and Client implementation, but building the bytes to be sent is done the same way using a `PacketManager`. Use the `byte[] PacketManager#getBytes(Packet)` method to create a sendable array of bytes for the packet. Use the ` <T extends Packet>  T PacketManager#getPacket(byte[])` method to parse any received packet that has previously been registered to the `PacketManager`. The following uses our above example on the server side.

    PacketManager pacman = server.getPacketManager();
    pacman.registerPacket(PlayerMovedPacket.class);
    
    PlayerMovedPacket packet = new PlayerMovedPacket();
    packet.xPos = 5;
    packet.yPos = 3;
    packet.zPos = 1;
    
    byte[] data = pacman.getBytes(packet);

    server.write(data);

And to receive this on the client is as easy as the following.

    PacketManager pacman = client.getPacketManager();
    pacman.registerPacket(PlayerMovedPacket.class);

    byte[] data = client.read();

    Packet packet = pacman.getPacket(data);
    if (packet instanceof PlayerMovedPacket) {
        PlayerMovedPacket pmp = (PlayerMovedPacket) packet;
        System.out.println("The players new position x y z is: " + pmp.xPos + " " + pmp.yPos + " " + pmp.zPos);
    }
