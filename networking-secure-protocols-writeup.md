# TryHackMe: Networking Secure Protocols

## Introduction

This room introduced several technologies and protocols used to protect network communication. The topics included Transport Layer Security (TLS), Secure Shell (SSH), SFTP, FTPS, Virtual Private Networks (VPNs), and packet analysis with Wireshark.

The main lesson I took from the room is that different security mechanisms address different communication requirements. TLS protects application-protocol traffic, SSH provides secure remote access and related capabilities, secure file-transfer protocols protect file transfers, and VPN technologies can create protected connections between devices or networks.

## 1. Transport Layer Security

TLS stands for Transport Layer Security. It is a cryptographic protocol used to protect communication between endpoints. TLS can provide confidentiality and integrity through authenticated encryption, and it commonly provides server authentication through certificates. Client authentication can also be used when a deployment requires it.

TLS is used to protect application protocols rather than replacing their application-level purpose. For example, HTTPS is HTTP protected by TLS. SMTP can be protected using STARTTLS or implicit TLS, and POP3 and IMAP also have TLS-protected configurations.

A useful distinction is that TLS provides the security mechanisms while the application protocol continues to perform its own function. HTTP still handles web requests and responses, while TLS protects the communication channel.

## 2. Secure Shell

SSH stands for Secure Shell. It is primarily used for secure remote administration of systems. The default SSH port is TCP port 22.

Unlike Telnet, SSH encrypts the communication between the client and server and provides mechanisms for server authentication and user authentication. SSH can also support secure file transfer and port forwarding.

A typical command for connecting to a remote host is:

```bash
ssh username@hostname
```

The command identifies the user and destination host. The client and server then negotiate the SSH connection and authenticate according to the server's configuration.

## 3. SFTP

SFTP stands for SSH File Transfer Protocol. It is a file-transfer protocol that operates over SSH and should not be confused with FTPS.

SFTP commonly uses TCP port 22 because it runs over SSH. A typical connection command is:

```bash
sftp username@hostname
```

Within an SFTP session, `get filename` downloads a file from the remote system, while `put filename` uploads a file. SFTP has its own command environment, even though some commands resemble familiar Unix shell commands.

SFTP uses SSH's security mechanisms, including SSH host-key verification and user authentication. It does not require a TLS certificate in the way FTPS does.

## 4. FTPS

FTPS means FTP secured using TLS. It is different from SFTP, which operates over SSH.

Traditional FTP uses TCP port 21 for its control connection. Explicit FTPS commonly starts on port 21 and upgrades the connection to TLS. Implicit FTPS commonly uses TCP port 990. FTP also uses separate data connections, and the ports used for those connections depend on whether active or passive mode is configured.

Because FTP uses separate control and data connections, FTPS can require additional firewall configuration. TLS certificates are used as part of the TLS authentication process.

The key distinction is that SFTP is based on SSH, while FTPS is FTP protected using TLS. They provide secure file transfer through different protocols and mechanisms.

## 5. Common Secure Protocol Ports

SSH and SFTP commonly use TCP port 22. Traditional Telnet uses TCP port 23 but does not provide encryption. HTTP commonly uses TCP port 80, while HTTPS commonly uses TCP port 443 for HTTP/1.1 and HTTP/2. HTTP/3 uses QUIC over UDP, commonly on port 443.

Traditional FTP uses TCP port 21 for its control connection. Explicit FTPS commonly upgrades a connection on port 21, while implicit FTPS commonly uses TCP port 990. SMTP server-to-server transfer commonly uses TCP port 25, and client message submission commonly uses port 587 with STARTTLS or port 465 with implicit TLS.

POP3 commonly uses TCP port 110 without implicit TLS and port 995 with implicit TLS. IMAP commonly uses TCP port 143 without implicit TLS and port 993 with implicit TLS. STARTTLS can also be supported on the standard POP3 and IMAP ports.

These are common port assignments, not proof of which protocol is running on a port. Services can be configured to use non-standard ports.

## 6. Virtual Private Networks

A VPN, or Virtual Private Network, creates a logical connection between systems or networks across an existing network such as the Internet. Depending on the VPN technology, it can use encryption and authentication to protect traffic travelling through the tunnel.

A site-to-site VPN connects networks in different locations. For example, a company may connect a branch office network to its main office network so that resources can be accessed across the protected connection.

A remote-access VPN connects an individual device, such as a laptop, to a private network. This can allow an authorised user to access internal company resources while working from another location.

A VPN can also affect the public IP address seen by external websites. If the VPN is configured to route general Internet traffic through the VPN server, external websites will normally see the VPN server's public IP address. However, some VPN configurations use split tunnelling, where only traffic intended for the private network is sent through the VPN and other Internet traffic uses the user's normal connection.

Connecting to a VPN therefore does not automatically mean that every packet is routed through it. The actual behaviour depends on the routing and DNS configuration.

## 7. VPN Limitations and Verification

A VPN should not automatically be assumed to provide complete privacy or correct routing. Depending on its configuration, an administrator or analyst may need to check for IP address leaks, DNS leaks, IPv6 leaks, split-tunnelling behaviour, and incorrect routing.

The important lesson is that a security control should be verified rather than assumed to work exactly as intended. A VPN protects traffic according to its design and configuration, but it does not remove the need for endpoint security, access control, and careful handling of sensitive information.

## 8. Wireshark Challenge

The final challenge involved analysing a packet capture containing TLS traffic. The provided files were:

```text
randy-chromium.pcapng
ssl-key.log
```

The browser had been configured to save TLS session secrets to the key-log file. Normally, TLS encrypts application data, so Wireshark cannot display the protected application contents from a packet capture alone. When the corresponding session secrets are available and correctly configured, Wireshark can decrypt the captured TLS sessions for which those secrets apply.

I opened the `randy-chromium.pcapng` capture in Wireshark. I then configured the TLS protocol preferences to use the supplied key-log file. The preference is commonly labelled as the TLS pre-master-secret log filename or key-log filename, depending on the Wireshark version.

After configuring the key-log file, Wireshark could decrypt the captured TLS sessions for which the required secrets were available. This allowed me to inspect application-layer traffic that had previously appeared as encrypted TLS data.

## 9. Finding the Relevant Traffic

Decrypting the traffic was not enough by itself because the capture contained many packets. I needed to identify the relevant application protocol and narrow down the traffic.

The Wireshark display filter:

```text
http2
```

helped me display HTTP/2 traffic. One of the packets contained a POST request associated with a Facebook login page. The decrypted request included form parameters similar to:

```text
email=...
&pass=...
```

This demonstrated why packet analysis requires a structured approach. I first identify the protocol, apply a suitable display filter, locate relevant requests, inspect packet details, and then extract information supported by the decrypted data.

## 10. Challenge Answer

The decrypted login request contained the following value:

```text
pass=THM%7BB8WM6P%7D
```

The value was URL-encoded. In this example, `%7B` represents an opening curly brace and `%7D` represents a closing curly brace. Decoding the value produced:

```text
THM{B8WM6P}
```

This was the flag recorded for the challenge.

## 11. What I Learned

This room gave me practical exposure to Wireshark and showed me how encrypted traffic can be investigated when the appropriate session secrets are legitimately available. The key-log file did not make TLS inherently weak. It provided the session secrets needed to decrypt the specific captured sessions in the lab.

I also learned to distinguish SFTP from FTPS. SFTP operates over SSH, while FTPS is FTP protected with TLS. SSH provides secure remote access and can also support tunnelling and file transfer. VPNs provide logical connections between devices or networks, but their actual routing and privacy behaviour depends on configuration.

The Wireshark challenge reinforced the importance of starting with an investigative question, identifying the relevant protocol, applying a display filter, and examining the packets that contain the information I need.

## Conclusion

This room helped me understand how several technologies protect network communication. TLS protects application traffic, SSH provides secure remote access, SFTP and FTPS secure file transfer through different mechanisms, and VPNs can create protected logical connections across existing networks.

The practical Wireshark exercise showed me that encrypted traffic can be analysed when the appropriate session secrets are available. It also demonstrated how protocol identification, filtering, and careful inspection can turn a large packet capture into useful evidence.

These notes record the concepts and lab activity covered in the TryHackMe Networking Secure Protocols room.
