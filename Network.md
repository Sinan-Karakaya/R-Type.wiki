# Network

The network is implemented as a static library in C++. This library uses Asio, another library employed for packet creation, as well as sending and receiving data.

This wiki will delve into understanding the network's operation and its architecture. We will explore the available protocols, including RFCs, and learn how to incorporate new packets.

## Architecture

We have a 'packets/' folder where you can find all packet classes. At the root of 'src/', we have a 'PacketFactory' where we create all packets from the buffer. Additionally, we have 'UDP,' 'UDPClient,' and 'UDPServer' to simplify the protocol.

[Click here to see how the 'UDPServer' and 'UDPClient' work.](#UDP)

[Click here to learn how to create another packet.](#CreateNewPacket)

### Packet

This is our packet class. We have an enum that represents the type of the packet. To understand more about this class, refer to the RFC that we have used. In the RFC, you can find our header and all the packets that have been implemented.

[Click here to see the RFC.](RFC-42656)

```C++
enum PacketType {
    NONE = -1,
    HELLOSERVER = 0,
    HELLOCLIENT = 1,
    BYESERVER = 2,
    PING = 3,
    PLAYERSPAWN = 4,
    PLAYERDIE = 5,
    ENTITYSPAWN = 6,
    ENTITYMOVE = 7,
    ENTITYHIT = 8,
    ENTITYDIE = 9,
    PLAYERLAUNCHBULLET = 10,
    PLAYERHITENTITY = 11,
    IMATEAPOT = 12,
    ACK = 13,
    KICKCLIENT = 14,
    ALL = 15
};
```

So, in the Packet class you can find how we serialize the data and the header.

```C++
Packet::Packet(std::vector<char> &buffer, uint32_t size, uint8_t type) : m_size(size), m_type(type)
    {
    if (buffer.size() < (sizeof(uint32_t) + sizeof(uint8_t) + sizeof(uint64_t) + sizeof(uint16_t)))
        throw PacketException("Packet is too small to be read");
    const char *data = buffer.data();

    data += sizeof(uint32_t) + sizeof(uint8_t);
    std::memcpy(&m_timestamp, data, sizeof(uint64_t));
    data += sizeof(uint64_t);
    std::memcpy(&m_dataSize, data, sizeof(uint16_t));
}

Packet::Packet(uint8_t type) : m_size(0), m_type(type), m_dataSize(0)
{
    m_timestamp =
        std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::system_clock::now().time_since_epoch())
            .count();
}

Packet::~Packet() {}

std::vector<char> Packet::serialize() const
{
    std::vector<char> buffer;
    std::vector<char> data;

    buffer = serializeHeader();
    data = serializeData();
    buffer.insert(buffer.end(), data.begin(), data.end());

    return buffer;
}

std::vector<char> Packet::serializeHeader() const
{
    std::vector<char> buffer;

    buffer.resize(sizeof(uint32_t) + sizeof(uint8_t) + sizeof(uint64_t) + sizeof(uint16_t));
    char *data = buffer.data();

    uint32_t totalSize = sizeof(uint32_t) + sizeof(uint8_t) + sizeof(uint64_t) + sizeof(uint16_t) + m_dataSize;
    std::memcpy(data, &totalSize, sizeof(uint32_t));
    data += sizeof(uint32_t);
    std::memcpy(data, &m_type, sizeof(uint8_t));
    data += sizeof(uint8_t);
    std::memcpy(data, &m_timestamp, sizeof(uint64_t));
    data += sizeof(uint64_t);
    std::memcpy(data, &m_dataSize, sizeof(uint16_t));

    return buffer;
}

/*
  HELPING STATIC FUNCTIONS
*/

/**
 * @brief Deserialize the length from packet header and return it
 *
 * @param buffer from read
 * @return uint32_t length of the packet
 */
uint32_t Packet::getPacketSizeFromBuffer(std::vector<char> &buffer)
{
    int32_t size = 0;

    if (buffer.size() < sizeof(uint32_t))
        throw PacketException("Packet is too small to be read");
    const char *data = buffer.data();

    std::memcpy(&size, data, sizeof(uint32_t));

    if (size < 0)
        throw PacketException("Packet size is negative");

    return (uint32_t)size;
}

/**
 * @brief Deserialize the type from packet header and return it
 *
 * @param buffer from read
 * @return uint8_t type of the packet
 */
uint8_t Packet::getPacketTypeFromBuffer(std::vector<char> &buffer)
{
    uint8_t type = 0;

    if (buffer.size() < (sizeof(uint32_t) + sizeof(uint8_t)))
        throw PacketException("Packet is too small to be read");
    const char *data = buffer.data();

    data += sizeof(uint32_t);
    std::memcpy(&type, data, sizeof(uint8_t));

    return type;
}
```

---

### PacketFactory

We currently have a large switch case. If you need to add another packet, please include it in this switch case.

[Click here to learn how to create another packet.](#CreateNewPacket)

```C++
std::unique_ptr<Packet> PacketFactory::createPacket(std::vector<char> &buffer, std::size_t bytesReceived)
{
    std::unique_ptr<Packet> packet;

    uint32_t packetSize = Packet::getPacketSizeFromBuffer(buffer);
    if (packetSize > bytesReceived)
        return nullptr;
    uint8_t packetType = Packet::getPacketTypeFromBuffer(buffer);

    switch (packetType) {
    case PacketType::HELLOSERVER:
        packet = std::make_unique<PacketHelloServer>(buffer, packetSize, packetType);
        break;
    case PacketType::HELLOCLIENT:
        packet = std::make_unique<PacketHelloClient>(buffer, packetSize, packetType);
        break;
    case PacketType::BYESERVER:
        packet = std::make_unique<PacketByeServer>(buffer, packetSize, packetType);
        break;
    case PacketType::PING:
        packet = std::make_unique<PacketPing>(buffer, packetSize, packetType);
        break;
    case PacketType::PLAYERSPAWN:
        packet = std::make_unique<PacketPlayerSpawn>(buffer, packetSize, packetType);
        break;
    case PacketType::PLAYERDIE:
        packet = std::make_unique<PacketPlayerDie>(buffer, packetSize, packetType);
        break;
    case PacketType::ENTITYSPAWN:
        packet = std::make_unique<PacketEntitySpawn>(buffer, packetSize, packetType);
        break;
    case PacketType::ENTITYMOVE:
        packet = std::make_unique<PacketEntityMove>(buffer, packetSize, packetType);
        break;
    case PacketType::ENTITYHIT:
        packet = std::make_unique<PacketEntityHit>(buffer, packetSize, packetType);
        break;
    case PacketType::ENTITYDIE:
        packet = std::make_unique<PacketEntityDie>(buffer, packetSize, packetType);
        break;
    case PacketType::PLAYERLAUNCHBULLET:
        packet = std::make_unique<PacketPlayerLaunchBullet>(buffer, packetSize, packetType);
        break;
    case PacketType::PLAYERHITENTITY:
        packet = std::make_unique<PacketPlayerHitEntity>(buffer, packetSize, packetType);
        break;
    case PacketType::ACK:
        packet = std::make_unique<PacketACK>(buffer, packetSize, packetType);
        break;
    case PacketType::IMATEAPOT:
        packet = std::make_unique<PacketImATeaPot>(buffer, packetSize, packetType);
        break;
    case PacketType::KICKCLIENT:
        packet = std::make_unique<PacketKickClient>(buffer, packetSize, packetType);
        break;
    default:
        NETWORK_LOG_INFO("Unknown packet type: {0}", packetType);
        break;
    }
    return packet;
}
```
---

## CreateNewPacket

To create a new packet you need to create an cpp and hpp file in the folder named packets. To follow our convention, you need to named your packed firstly with "Packet" and after the name, like "PacketPing" for example.

For example if we would like to an the PacketHelloServer, in the rfc, it take an float for the version and and string for the project name. So the hpp must be like this :

```C++
namespace RType::Network
{
    class PacketHelloServer : public Packet
    {
    public:
        PacketHelloServer(float version, std::string projectName);
        PacketHelloServer(std::vector<char> &buffer, uint32_t size, uint8_t type);
        ~PacketHelloServer() override = default;

        std::vector<char> serializeData() const override;

        float getVersion() const { return m_version; };
        std::string getProjectName() const { return m_projectName; };

    private:
        float m_version;
        std::string m_projectName;
    };
} // namespace RType::Network
```

Be careful it's really important to stay in the "RType::Network" namespace !
And next implement their function in an cpp file. For example :

```C++
namespace RType::Network
{
    PacketHelloServer::PacketHelloServer(float version, std::string projectName)
        : Packet(PacketType::HELLOSERVER), m_version(version), m_projectName(projectName)
    {
        m_dataSize = sizeof(float) + m_projectName.size();
    }

    PacketHelloServer::PacketHelloServer(std::vector<char> &buffer, uint32_t size, uint8_t type)
        : Packet(buffer, size, type)
    {
        const char *data = buffer.data();

        data += getHeaderSize();
        std::memcpy(&m_version, data, sizeof(float));
        data += sizeof(float);
        m_projectName = std::string(data);
    }

    std::vector<char> PacketHelloServer::serializeData() const
    {
        std::vector<char> buffer;

        buffer.resize(sizeof(float) + m_projectName.size());
        char *data = buffer.data();

        std::memcpy(data, &m_version, sizeof(float));
        data += sizeof(float);

        std::memcpy(data, m_projectName.c_str(), m_projectName.size());

        return buffer;
    }

} // namespace RType::Network
```

Next, go to the "PacketFactory.cpp" and in the switch case add another case but with your packet. So with this example we add this in the switch :

```C++
case PacketType::HELLOSERVER:
    packet = std::make_unique<PacketHelloServer>(buffer, packetSize, packetType);
    break;
```

Think to add the include in the "PacketFactory.hpp" like :

```C++
#include "packets/PacketHelloServer.hpp"
```

---

## UDP

### UDPClient

#### Receive packets

```C++
RType::Network::IOContextHolder m_ioContext;
RType::Network::UDPClient client(*m_ioContext, "127.0.0.1", 4242);

client.startReceiveFromServer([&](RType::Network::Packet &packet, asio::ip::udp::endpoint &endpoint) {
    // Handle
});
ioContext.run();
```

#### Send packets

```C++
RType::Network::IOContextHolder m_ioContext;
RType::Network::UDPClient client(*m_ioContext, "127.0.0.1", 4242);

RType::Network::PacketPing packet;
client.sendToServer(packet);
```

### UDPServer

#### Receive packets

```C++
RType::Network::IOContextHolder ioContext;
RType::Network::UDPServer server(*ioContext, 4242);

server.startReceive([&](RType::Network::Packet &packet, asio::ip::udp::endpoint &endpoint) {
    // Handle
});
ioContext.run();
```

#### Send packets

```C++
RType::Network::IOContextHolder ioContext;
RType::Network::UDPServer server(*ioContext, 4242);

RType::Network::PacketPing packet;
asio::ip::udp::endpoint &clientEndpoint;
server.sendData(packet, clientEndpoint);
```

# Prepare for V2:

Currently packets are hardcoder and it is not possible to master sending packets from systems. It is also not possible to choose the actions to perform when receiving packets.

The aim of this V2 is:

- Implementation of the creation of Packet from editor
- The configuration of actions to be done upon receipt of packets
- Configuration to send packets in entities