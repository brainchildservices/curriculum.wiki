# How does the Internet work?

This article discusses what the Internet is and how it works.

`Objective: You will learn the basics of the technical infrastructure of the Web and the difference between Internet and the Web.`

The Internet is the backbone of the Web, the technical infrastructure that makes the Web possible. At its most basic, the Internet is a large network of computers which communicate all together.

The history of the Internet is somewhat obscure. It began in the 1960s as a US-army-funded research project, then evolved into a public infrastructure in the 1980s with the support of many public universities and private companies. The various technologies that support the Internet have evolved over time, but the way it works hasn't changed that much: Internet is a way to connect computers all together and ensure that, whatever happens, they find a way to stay connected.

A simple network

When two computers need to communicate, you have to link them, either physically (usually with an Ethernet cable) or wirelessly (for example with WiFi or Bluetooth systems). All modern computers can sustain any of those connections.

`Note: For the rest of this article, we will only talk about physical cables, but wireless networks work the same.`

![image](https://user-images.githubusercontent.com/67912894/120761436-ce977080-c532-11eb-9be6-6e1eeab898b9.png)

Such a network is not limited to two computers. You can connect as many computers as you wish. But it gets complicated quickly. If you're trying to connect, say, ten computers, you need 45 cables, with nine plugs per computer!

![image](https://user-images.githubusercontent.com/67912894/120761575-f8e92e00-c532-11eb-8e2e-1ec778cf2983.png)

To solve this problem, each computer on a network is connected to a special tiny computer called a router. This router has only one job: like a signaler at a railway station, it makes sure that a message sent from a given computer arrives at the right destination computer. To send a message to computer B, computer A must send the message to the router, which in turn forwards the message to computer B and makes sure the message is not delivered to computer C.

Once we add a router to the system, our network of 10 computers only requires 10 cables: a single plug for each computer and a router with 10 plugs.

![image](https://user-images.githubusercontent.com/67912894/120761791-2e8e1700-c533-11eb-9ebc-a7895ad4eb06.png)

To solve this problem, each computer on a network is connected to a special tiny computer called a router. This router has only one job: like a signaler at a railway station, it makes sure that a message sent from a given computer arrives at the right destination computer. To send a message to computer B, computer A must send the message to the router, which in turn forwards the message to computer B and makes sure the message is not delivered to computer C.

Once we add a router to the system, our network of 10 computers only requires 10 cables: a single plug for each computer and a router with 10 plugs.

![image](https://user-images.githubusercontent.com/67912894/120761894-4a91b880-c533-11eb-92e2-4f370d2d1d37.png)

## Finding computers

f you want to send a message to a computer, you have to specify which one. Thus any computer linked to a network has a unique address that identifies it, called an "`IP address`" (where IP stands for Internet Protocol). It's an address made of a series of four numbers separated by dots, for example: 192.168.2.10.

That's perfectly fine for computers, but we human beings have a hard time remembering that sort of address. To make things easier, we can alias an IP address with a human readable name called a domain name. For example (at the time of writing; IP addresses can change) google.com is the domain name used on top of the IP address 173.194.121.32. So using the domain name is the easiest way for us to reach a computer over the Internet.

![image](https://user-images.githubusercontent.com/67912894/120762132-96446200-c533-11eb-93b4-342d45e672c8.png)

