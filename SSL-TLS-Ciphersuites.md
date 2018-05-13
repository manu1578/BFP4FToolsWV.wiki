# SSL/TLS Ciphersuites
The redirector is the only part that uses ssl, its response tells the client to use plain tcp in further connections. For Windows 10 this produces a problem as the ciphersuite supported by the game (TLS_RSA_WITH_RC4_128_SHA and TLS_RSA_WITH_RC4_128_MD5) is no longer supported by Windows 10.
* [List of Windows 7 ciphersuites](https://msdn.microsoft.com/en-us/library/windows/desktop/mt767780(v=vs.85).aspx)
* [List of Windows 10 ciphersuites](https://msdn.microsoft.com/en-us/library/windows/desktop/mt813794(v=vs.85).aspx)

Here the available cyphersuites from the game:
![](https://i.imgur.com/Xp3MZgH.png)

Here the choosen ciphersuites by the backend:
![](https://i.imgur.com/MP267Ln.png)