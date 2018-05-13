# SSL/TLS Ciphersuits
The redirector is the only part that uses ssl, its response tells the client to use plain tcp in further connections. For Windows 10 this produces a problem as the ciphersuit supported by the game is no longer supported by Windows 10.
* [List of Windows 7 ciphersuits](https://msdn.microsoft.com/en-us/library/windows/desktop/mt767780(v=vs.85).aspx)
* [List of Windows 10 ciphersuits](https://msdn.microsoft.com/en-us/library/windows/desktop/mt813794(v=vs.85).aspx)

Here the available cyphersuits from the game:
![](https://i.imgur.com/Xp3MZgH.png)

Here the choosen ciphersuits by the backend:
![](https://i.imgur.com/MP267Ln.png)