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
    return get_mac_addr(dest_mac), get_mac_addr(src_mac), socket.htons(proto), data[14:]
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

## MAC addresses

- Afterward, get_mac_addr takes a MAC address (dest_mac or src_mac) and converts it into a readable format."

## The payload

- We also want to return all the data after, because the data that comes afterward which we don't know the size of, is the actual payload/data.

- The reason we don't know how big the data is because it differs depending on what type of data you are sending.

- For instance, if you're downloading an image it could be big, while if you just send a text it might be small.

# 3. Byte order

But what are big/little endians?

- In computing, endianness (endians) is the order in which bytes within a word data type are transmitted over a data communication medium or addressed in computer memory, counting only byte significance. Endianness is primarily expressed as big-endian (BE) or little-endian (LE).

- Example: 0x0800 is stored as 08 00 in big-endian and 00 08 in little-endian.

- Side note: socket.htons(proto) swaps the two bytes of proto on little-endian computers (and does nothing on big-endian ones). struct.unpack with ! has already read the value correctly, so this extra swap makes IPv4 (0x0800) show up as 8. The tutorial's later check relies on this.
