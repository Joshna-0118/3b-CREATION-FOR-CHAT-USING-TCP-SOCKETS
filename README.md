# 3b-CREATION-FOR-CHAT-USING-TCP-SOCKETS

# Name: Joshna.M
# Reference Number: 212225230118

# AIM:
To write a python program for creating Chat using TCP Sockets Links.

# ALGORITHM:
  Import the necessary modules in python
  Create a socket connection to using the socket module.
  Send message to the client and receive the message from the client using the Socket module in server
  Send and receive the message using the send function in socket.

# PROGRAM:
**1. Server Program (server.py)**
```
import socket
s = socket.socket()
s.bind(('localhost', 8001))
s.listen(5)
print("Server is waiting for connection...")
c, addr = s.accept()
print("Client connected:", addr)
while True:
    ClientMessage = c.recv(1024).decode()
    if not ClientMessage or ClientMessage.lower() == "exit":
        break
    print("Client > ", ClientMessage)
    msg = input("Server > ")
    if msg.lower() == "exit":
        break
    c.send(msg.encode())
c.close()
s.close()
```
**2. Client Program (client.py)**
```
import socket
s = socket.socket()
s.connect(('localhost', 8001))
while True:
    msg = input("Client > ")
    if msg.lower() == "exit":
        break
    s.send(msg.encode())
    print("Server > ", s.recv(1024).decode())
s.close()
```
# OUPUT:

<img width="1514" height="332" alt="image" src="https://github.com/user-attachments/assets/bae6e1b1-b117-4e51-8392-491a7e03b7a6" />

# RESULT:
Thus, the python program for creating Chat using TCP Sockets Links was successfully created and executed.
