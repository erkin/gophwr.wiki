TLS is, arguably, the most complicated issue in the gopherverse. Everyone wants it, but no one is exactly sure how it should be done. There are various conventions out there for how a server and a client should handle TLS connections. This topic has been argued to death on IRC and in mailing lists, but I'll try to give a summary of the ideas here.

Please let me know if I'm missing something.

### Issues
+ Gopher protocol, predating SSL and its ilk by many years, has no way to indicate whether a link is over TLS or not.
  + A separate URL scheme (such as `sgopher`, `gophers` or `gopher+tls`) is mostly irrelevant, as selectors don't denote a URL scheme within the address field.
  + It doesn't help that there's no agreed-on port for gopher over TLS. Although squatting 104 (DICOM) or 105 (CSO pbx) seems to be common.
+ We don't want to break the existing standard. Older clients that don't support TLS should be able to keep navigating the gopherverse without breakage.
+ Preferably, everyone should follow the same standard, so that any encrypted gopherhole can be accessed with any modern client.

## Approaches
### All or nothing
A gopherhole is either using TLS or not. This means two separate links must be provided wherever (perhaps via the `+` type), so that the user can opt to use either plaintext or TLS. This also means that two separate ports must be served, à la HTTPS. A server might have a link to a plaintext version of the gopherhole in the root directory. A client can implement a switch to be toggled by the user before connecting and decide to try a plain connection if an encrypted one fails.

### Transparent TLS
It is possible to serve both TLS and plaintext connection on the same port using dedicated server-side software (such as [sslh](https://github.com/yrutschle/sslh)) that tries to guess the protocol the client is attempting connect with. Thus, a client can attempt TLS on each gopherhole it connects, and fall back to plaintext if it fails. This has the disadvantage of having the server depend on external software to determine the protocol, but makes client-side implementation easier, and allows TLS-less clients to connect to the same port.

### Opportunistic TLS
A similar idea is to have the servers and clients implement opportunistic TLS to upgrade plaintext connection request to TLS, such as Upgrade+TLS or StartTLS. This adds overhead to both server and client implementations, but allows TLS-less clients connect to the same port, as above.

### 100k convention
An informal convention used by certain gopherholes is adding 100000 to the port number of the selector to indicate that it is a TLS-based connection. Since port numbers cannot exceed 65535, this means attempting to connect with a client that does not implement this convention would fail. A conformant client would recognise the port and subtract 100000 from it before connecting.

### Tor
Gopher over Tor enjoys a small-scale popularity in privacy-minded circles with the URL form `gopher://example.onion`. This obviously necessitates having Tor up and running, and having a client that can handle connection over Tor, for instance, with a SOCKS-based implementation.

### Gopher+
Another idea is making use of the Gopher+ protocol to embed TLS indication in the metadata, to clearly denote which links are plain and which links are encrypted. However, older clients would be unable to tell them apart.
