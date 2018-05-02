# SSL Bypass

The game uses protossl sdk for interfacing with SSL streams, and the source code was published by ea [itself](https://github.com/xebecnan/EAWebkit/blob/master/EAWebKitSupportPackages/DirtySDKEAWebKit/local/core/source/proto/protossl.c).

The goal is to bypass the checking of the SSL certificate, in order to do that, the "VerifyCertificate" has to be refound and detoured by a function that simply always returns 0. Here a simple guide to find the function:

1. find the binary string `36 36 36 36 36 36 36 36 36 36 ` which is used inside the SSL process
![](https://i.imgur.com/wOAjfh3.png)

2. follow one of the lower xrefs (they would be not named yet) as they are used in the main update loop
![](https://i.imgur.com/SpcP5PU.png)

3. the function should only have one xref and thats the main update loop
![](https://i.imgur.com/sRgc93U.png)

4. rename most obvious functions in compare with the source code from ea. then find the `ProtoSSLUpdateRecvServerCert` function
![](https://i.imgur.com/z6TmUPV.png)

5. here the verifycertificate function should be used short before the end, note down its address and detour with f.e.
`

	signed int __cdecl VerifyCertificate(int a1, size_t *a2, char a3)
	{
		return 0;
	}`