# Python-packet-sniffer
making a packet sniffer

# 1. introduction

## What is a packet sniffer?

If you were to go over to your ethernet cable and somehow were able to monitor the electricity flowing through the cable, you would notice electric pulses. While we see this as just changes in electricity, your computer sees it as binary (1's & 0's). This means whenever there is a pulse, it's one, and whenever there is no pulse, it's zero. 

What your computer does is eventually take these ones and zero's, convert them in binary and then eventually convert it into data like numbers, letters, images etc. In short, something that's readable to humans. But why is this relevant? Well, if you ever want to make a network application in Python for example (as done here) such as a traffic monitoring application. What we can then do is when that data is being sent across the network, we can look at the binary being sent through and reconstruct them.

This would then allow us to see the data that people on the network are looking at, what kind of requests they may be making, who they're talking to and more. It can also help you manage a big network divided into multiple parts where one part may be slow, you can "sniff" all your packets and find out where the bottleneck is located.

``` Python
import socket
import struct
import textwrap

# unpack ethernet frame


def ethernet_frame(data):
    dest_mac, src_mac, proto = struct.unpack('! 6s 6s H', data[:14]) # start at the beginning and get the bytes that follow
    # we unpack the bytes where we then get the destination, the source and the proto which is the type
    return get_mac_addr(dest_mac), get_mac_addr(src_mac), socket.htons(proto), data[14:]
```

Here:
- We see data flowing through where we then pass it into this function.
  
- Once we do so, grab the first 14 bytes and unpack it, as they will give us the destination, the source and the type.
  
- We also want to return all the data after, because the data that comes afterward which we don't know the size of, is the actual payload/data.

- The reason we don't know how big the data is because it differs depending on what type of data you are sending.

- For instance, if you're downloading an image it could be big, while if you just send a text it might be small.

- Side note: the socket.htons(proto) method here makes sure we are either big endian or little endian

But what are big/little endians?

- In computing, endianness (endians) is the order in which bytes within a word data type are transmitted over a data communication medium or addressed in computer memory, counting only byte significance. Endianness is primarily expressed as big-endian (BE) or little-endian (LE).
