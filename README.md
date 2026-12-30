# Python-packet-sniffer
making a packet sniffer

# 1. introduction

## What is a packet sniffer?

If you were to go over to your ethernet cable and somehow were able to monitor the electricity flowing through the cable, you would notice electric pulses. While we see this as just changes in electricity, your computer sees it as binary (1's & 0's). This means whenever there is a pulse, it's one, and whenever there is no pulse, it's zero. 

Your computer takes these ones and zeros, groups them into bytes, and interprets them as data such as numbers, letters and images: something humans can read. But why is this relevant? When making a network application in Python for example (as done here) such as a traffic monitoring application. What we can then do is when that data is being sent across the network, we can look at the binary being sent through and reconstruct them.

This would then allow us to see the data that people on the network are looking at, what kind of requests they may be making, who they're talking to and more. It can also help you manage a big network divided into multiple parts where one part may be slow, you can "sniff" all your packets and find out where the bottleneck is located.

# 2. Unpacking the ethernet frame

``` Python
import socket
import struct
import textwrap

# unpack ethernet frame
def ethernet_frame(data):
    dest_mac, src_mac, proto = struct.unpack('! 6s 6s H', data[:14])
    return get_mac_addr(dest_mac), get_mac_addr(src_mac), proto, data[14:]
```

Here:

## The imports

- Import socket provides the necessary functions and classes to create and manage network connections.

- import struct is used to convert between Python values and C structs represented as byte objects, allowing for the handling of binary data.

## Getting data into the function

- The ethernet_frame function gets data passed in which listens to the network for packets. Whenever a packet is found, we pass it into the function which will unpack the packet itself to reveal what the binary is.

- We see data flowing through where we then pass it into this function.

## Unpacking the first 14 bytes

- Once we do so, grab the first 14 bytes and unpack it, as they will give us the destination, the source and the type.

- The first argument inside struct.unpack is the format. Before writing any format, we add the exclamation point. This tells Python to treat it as network data. The reason we need to state this is because the way data is stored on computers is different than the way it flows across the network.

- 6s stands for 6 bytes. Here, 6s is dest_mac and src_mac, and proto is H, which is a small unsigned integer of 2 bytes. Since we only are looking at the first 14 bytes we have sniffed we then pass them in using data[:14]. The colon means to start from the beginning and then get the following 14 bytes.

- dest_mac is the receiver and src_mac is the sender.

## The payload

- We also want to return all the data after, because the data that comes afterward which we don't know the size of, is the actual payload/data.

- The reason we don't know how big the data is because it differs depending on what type of data you are sending.

- For instance, if you're downloading an image it could be big, while if you just send a text it might be small.

# 3. Formatting MAC address

``` Python
import socket
import struct
import textwrap

# unpack ethernet frame
def ethernet_frame(data):
    dest_mac, src_mac, proto = struct.unpack('! 6s 6s H', data[:14])
    return get_mac_addr(dest_mac), get_mac_addr(src_mac), proto, data[14:]

# return properly formatted MAC address (ie AA:BB:CC:DD:EE:FF)
def get_mac_addr(bytes_addr):  # the MAC address as 6 bytes, which we can loop over
    bytes_str = map('{:02x}'.format, bytes_addr)  # turn each byte into two hexadecimal digits
    return ':'.join(bytes_str).upper()
```

Here:

## The input

- ``bytes_addr`` is the MAC address as 6 bytes. When Python loops over them, it gives each one as a number from 0 to 255.

## Formatting each byte

- map goes through the bytes one at a time and turns each into two hexadecimal digits.

- In ``{:02x}``, x means hexadecimal (base 16), 2 means at least two characters wide, and 0 means pad with a zero if it is shorter. So 0 becomes 00.

## Putting it together

- ``join`` puts a colon between each pair, and ``upper()`` makes the letters capitals.

| Step | Result |
|---|---|
| map | 00, 1a, 2b, 3c, 4d, ff |
| join | 00:1a:2b:3c:4d:ff |
| upper | 00:1A:2B:3C:4D:FF |

# 4. Byte order

But what are big/little endians?

- In computing, endianness (endians) is the order in which bytes within a word data type are transmitted over a data communication medium or addressed in computer memory, counting only byte significance. Endianness is primarily expressed as big-endian (BE) or little-endian (LE).

- Example: 0x0800 is stored as 08 00 in big-endian and 00 08 in little-endian.

- Side note: the tutorial returns socket.htons(proto), which swaps the two bytes again on little-endian computers, so IPv4 (0x0800) shows up as 8. We return proto as it is, so IPv4 shows up as 0x0800 (2048), and later checks must use == 0x0800 instead of == 8.

# 5. Capturing traffic

## Creating the main loop
We are going to create a loop to run infinitely listening for incoming packets. Whenever a packet is found, the loop will extract the information from the packet itself and display it to the user.

## Creating the raw socket

A socket is an interface that lets a program send and receive data over a network. Before the loop, we create a raw socket called conn, which lets us read whole frames from our network interface. ``socket.AF_PACKET`` makes it a link-layer socket (Linux only). A frame consists of a header, a payload and a checksum.

quick explanation of how the raw socket works
```
conn = socket.socket(socket.AF_PACKET, socket.SOCK_RAW, socket.ntohs(3))
```
Here:

- AF_PACKET means work at the level of Ethernet frames (Linux only).
  
- SOCK_RAW means hand over the bytes untouched, headers included.
  
- ntohs(3) means capture all protocols. This byte swap is correct and should stay, unlike the htons on proto, because the socket expects the number in network byte order.

## unpacking everything

```
import socket
import struct
import textwrap


def main():
    conn = socket.socket(socket.AF_PACKET, socket.SOCK_RAW, socket.ntohs(3)) # 
    while True:
        raw_data, addr = conn.recvfrom(65535) 
        dest_mac, src_mac, eth_proto, data = ethernet_frame(raw_data)
        print('\nEthernet Frame:')
        print('Destination: {}, Source: {}, Protocol: {}'.format(dest_mac, src_mac, eth_proto))

        
        # 

# unpack ethernet frame
def ethernet_frame(data):
    dest_mac, src_mac, proto = struct.unpack('! 6s 6s H', data[:14])
    return get_mac_addr(dest_mac), get_mac_addr(src_mac), proto, data[14:]

# return properly formatted MAC address (ie AA:BB:CC:DD:EE:FF)
def get_mac_addr(bytes_addr):
    bytes_str = map('{:02x}'.format, bytes_addr)
    return ':'.join(bytes_str).upper()

main()
```
Here:

- Whenever the socket sees a packet we receive it. When received we store the information in the variable data and address

- After storing the information, we take the data that comes across the network, passing it to our function and extracting everything from dest, src mac, eth proto and data. Then storing the extracted info into usable variables.

Side notes: 

- socket.ntohs ensures compatability with all machines
  
-  addr is just the address of the source while raw_data is the actual data itself we pass into the ethernet frame

So far the program sits on the network and waits for data to come across. Whenever any data does come across, it takes it and tries to figure out what it is. up to this point we can figure out the destination, the source and the ethernet protocol.

# 6. Understanding IP addresses and unpacking IP packets/packet headers

## IP address

IP addresses is how you connect with other computers on the internet. For example, a facebook server or youtube, not just your own router. Every computer has an IP address, whenever we want to talk to another computer we need their IP address.

```
import socket
import struct
import textwrap


def main():
    conn = socket.socket(socket.AF_PACKET, socket.SOCK_RAW, socket.ntohs(3))

    while True:
        raw_data, addr = conn.recvfrom(65535)
        dest_mac, src_mac, eth_proto, data = ethernet_frame(raw_data)
        print('\nEthernet Frame:')
        print('Destination: {}, Source: {}, Protocol: {}'.format(dest_mac, src_mac, eth_proto))

# unpack ethernet frame
def ethernet_frame(data):
    dest_mac, src_mac, proto = struct.unpack('! 6s 6s H', data[:14])
    return get_mac_addr(dest_mac), get_mac_addr(src_mac), proto, data[14:]

# return properly formatted MAC address (ie AA:BB:CC:DD:EE:FF)
def get_mac_addr(bytes_addr):
    bytes_str = map('{:02x}'.format, bytes_addr)
    return ':'.join(bytes_str).upper()

# Unpack IPv4 packet
def ipv4_packet(data):
    version_header_length = data[0]
    version = version_header_length >> 4 # we take the entire byte, and shift it by 4 to the right. This leaves us with only the version number
    header_length = (version_header_length & 15)
    ttl, proto, src, target = struct.unpack('! 8x, B B 2x 4s 4s', data[:20]) # the string is the format that our data is going to be unpacked into, and data[:20] checks from the beginning up to 20 bytes
    return version, header_length, ttl, proto, ipv4(src), ipv4(target), data[header_length:] # since all the data sits at the end, we start at the end of the header to get all the data.

# the IP packet is broken up into a header which is all the information like version, header length, ttl, protocol, source and target address along with the actual data.
# whenever we pass data into the ipv4_packet function, it extracts all the data from the header


# Return properly formatted IPv4 address
def ipv4(addr):
    return '.'.join(map(str, addr))

# we take each byte of the address and use map to convert it into a string. When in a proper string format, join puts a period between each byte, which gives a properly formatted IPv4 address.

main()
```
Here:

We take the IP packet and proceed with extracting the information from the IP header, first 
