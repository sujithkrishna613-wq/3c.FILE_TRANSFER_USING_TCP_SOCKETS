# 3c.CREATION FOR FILE TRANSFER USING TCP SOCKETS
# SUJITH KRISHNA C
# 212225240162
## AIM
To write a python program for creating File Transfer using TCP Sockets Links
## ALGORITHM:
1. Import the necessary python modules.
2. Create a socket connection using socket module.
3. Send the message to write into the file to the client file.
4. Open the file and then send it to the client in byte format.
5. In the client side receive the file from server and then write the content into it.
## PROGRAM
# FILECLIENT
```
import socket

s = socket.socket()
s.connect(('localhost', 8000))

filename = input("Enter the filename: ")

s.send(filename.encode())

with open(filename, "rb") as f:
    while True:
        data = f.read(1024)
        if not data:
            break
        s.sendall(data)

s.shutdown(socket.SHUT_WR)

ack = s.recv(1024).decode()
print("Server:", ack)

s.close()
```
# FILESERVER
```
import socket

s = socket.socket()
s.bind(('localhost', 8000))
s.listen(1)

print("Server is waiting for connection...")

c, addr = s.accept()
print("Connected to:", addr)

filename = c.recv(1024).decode()

with open("received_" + filename, "wb") as f:
    while True:
        data = c.recv(1024)
        if not data:
            break
        f.write(data)

print("File received successfully")

c.send("File received successfully".encode())

c.close()
s.close()
```
## OUPUT
<img width="1920" height="1080" alt="Screenshot 2026-11-27 081546" src="https://github.com/user-attachments/assets/841becb8-f323-455d-a52a-a63534131f8d" />

## RESULT
Thus, the python program for creating File Transfer using TCP Sockets Links was 
successfully created and executed.
