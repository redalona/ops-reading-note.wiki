# Network Traffic Analysis with Wireshark
Below you will find reading material and additional resources that support today’s topic and the upcoming lecture.
<br> This is a great start when studying networking. It shows how everything works together.

<br>Reading
## [Layers of OSI Model](https://www.geeksforgeeks.org/layers-of-osi-model/)

1. What does “OSI” stand for?
- OSI stands for Open Systems Interconnection. It has been developed by ISO – ‘International Organization for Standardization‘, in the year 1984. It is a 7 layer architecture with each layer having specific functionality to perform. All these 7 layers work collaboratively to transmit the data from one person to another across the globe. 
2. List the 7 layers of the OSI model and what each one is responsible for.
![7 Layers](https://media.geeksforgeeks.org/wp-content/uploads/computer-network-osi-model-layers.png)
- **Physical Layer (Layer 1)** :
The lowest layer of the OSI reference model is the physical layer. It is responsible for the actual physical connection between the devices. The physical layer contains information in the form of bits. It is responsible for transmitting individual bits from one node to the next. When receiving data, this layer will get the signal received and convert it into 0s and 1s and send them to the Data Link layer, which will put the frame back together.  
- **Data Link Layer (DLL) (Layer 2)** :
The data link layer is responsible for the node-to-node delivery of the message. The main function of this layer is to make sure data transfer is error-free from one node to another, over the physical layer. When a packet arrives in a network, it is the responsibility of DLL to transmit it to the Host using its MAC address. 
- **Network Layer (Layer 3)** :
The network layer works for the transmission of data from one host to the other located in different networks. It also takes care of packet routing i.e. selection of the shortest path to transmit the packet, from the number of routes available. The sender & receiver’s IP addresses are placed in the header by the network layer. 
- **Transport Layer (Layer 4)** :
The transport layer provides services to the application layer and takes services from the network layer. The data in the transport layer is referred to as Segments. It is responsible for the End to End Delivery of the complete message. The transport layer also provides the acknowledgement of the successful data transmission and re-transmits the data if an error is found.
- **Session Layer (Layer 5)** :
This layer is responsible for the establishment of connection, maintenance of sessions, authentication, and also ensures security. 
- **Presentation Layer (Layer 6)** :
The presentation layer is also called the Translation layer. The data from the application layer is extracted here and manipulated as per the required format to transmit over the network. 
- **Application Layer (Layer 7)** :
At the very top of the OSI Reference Model stack of layers, we find the Application layer which is implemented by the network applications. These applications produce the data, which has to be transferred over the network. This layer also serves as a window for the application services to access the network and for displaying the received information to the user. 

3. Which layers are the “hardware layers”? What does that mean?
- Network Layer, Data Link Layer, and Physical Layer are also known as Lower Layers or Hardware Layers.
- It means that these layers that are controlled by the hardware of your computers.
4. Which layers are the “software layers”? What does that mean?
- Application Layer, Presentation Layer, and Session Layer are re also known as Upper Layers or Software Layers. 
- Software Layers are how these layers are interpreted in your operating system.
## [What Is Wireshark and How Is It Used?](https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it)
- Wireshark has many uses, including [troubleshooting networks](https://www.comptia.org/content/guides/a-guide-to-network-troubleshooting) that have performance issues. Cybersecurity professionals often use Wireshark to trace connections, view the contents of suspect network transactions and identify bursts of network traffic. It’s a major part of any IT pro’s toolkit – and hopefully, the IT pro has the knowledge to use it.

# Feel free to stop at “How to Use Wireshark”
1. What is Wireshark?
- Wireshark is a network protocol analyzer, or an application that captures packets from a network connection, such as from your computer to your home office or the internet.
2. What is a packet?
- Packet is the name given to a discrete unit of data in a typical Ethernet network.
3. What 3 high-level things does Wireshark accomplish?
- **Packet Capture**: Wireshark listens to a network connection in real time and then grabs entire streams of traffic – quite possibly tens of thousands of packets at a time.
- **Filtering**: Wireshark is capable of slicing and dicing all of this random live data using filters. By applying a filter, you can obtain just the information you need to see.
- **Visualization**: Wireshark, like any good packet sniffer, allows you to dive right into the very middle of a network packet. It also allows you to visualize entire conversations and network streams.


<br><br>Videos
<br>[Understanding the OSI Model](https://www.professormesser.com/network-plus/n10-008/n10-008-video/understanding-the-osi-model-3/)
<br>[Data Communication](https://www.professormesser.com/network-plus/n10-008/n10-008-video/data-communication/)
<br>[Packet, routers, and reliability](https://www.youtube.com/watch?v=aD_yi5VjF78)

## Things I want to know more about
What are the connections of these OSI Layers to wireshark?