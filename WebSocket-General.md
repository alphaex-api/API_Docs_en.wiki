##1. General
###1.1 Goal

This document specifies Market API of Huobi trading platform. Those who wish easily to achieve full real-time data from Huobi.com can implement this interface and quickly acquire the relevant skills. Furthermore, it is also a handbook for developers to check Huobi API parameters more conveniently.

###1.2 Objective reader

We write this document for those who take position of Product Manager, Technical Director, Project Manager, Architect, Developer, Test Engineer, Design Reviews, User Manual's Writer and etc.


###1.3 Introduction of interface technology

Huobi market-API currently uses Socket.IO protocol, which is compatible with websocket, flashsocket, xhr-polling, jsonp-polling and etc. Web, webapp(html5) or native client can easily access into Huobi.com to achieve real-time data regardless of using computer or mobile device.

The current version of Socket.IO is 0.9.16, which is acknowledged as the most stable(bug-free) one by majorities. 0.9.16 version of socket.io-client is designed for js users, for other assembly language users, please find in open-source library on gibhub.

