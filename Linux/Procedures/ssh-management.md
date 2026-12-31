# SSH secure management

## ToC

- [How to properly manage keys](#how-to-properly-manage-keys)
- [SSH Bastion](#ssh-bastion)
- [Hardening the SSH server](#hardening-the-ssh-server)
- [SFTP Only](#sftp-only)

## How to properly manage keys

### The rough idea

You generate a public-private key pair for each developer. However, you don’t upload the public keys to your servers.

Instead, you sign the public keys with a so-called certificate authority (CA) key which you generate before. This signing simply generates a third certificate file which you give back to the developer and they put it inside of their ```.ssh/``` folder next to the private and public key.

On the servers, you simply tell the server the public key of your CA and the server can detect if a user has a properly signed certificate and only allows access to the developers who have such a signed certificate.

### Implementation

#### Basic

Generate a certificate authority public-private key pair of which you should keep the private key very secure. Keep it on a machine that is not a server, and never copy it to the servers:

```bash
umask 077                                # you want it to be private
mkdir ~/my-ca && cd ~/my-ca
ssh-keygen -t ecdsa -b 384 -C CA -f ca  # be sure to use a passphrase and store it securely
```

The servers must accept the key type of the CA and of the developers. ECDSA P-384 works with every OpenSSH version in the table of the [Cryptography](#cryptography) section, which also lists the post-quantum key types of the newer versions.

Upload the public key of your CA on your server at ```/etc/ssh/ca.pub```.

On your server you specify that all users signed by your CA are allowed to access the server by editing ```/etc/ssh/sshd_config```:

```conf
# Trust all with a certificate signed by ca.pub
TrustedUserCAKeys /etc/ssh/ca.pub
```

Each developer generates their public-private key pair and sends you only the public key:

```bash
ssh-keygen -t ecdsa -b 384 -f ~/.ssh/id_ecdsa
```

Then you sign their public key to generate their certificate:

```bash
# Inside your ~/my-ca folder, sign their public key (here: id_ecdsa.pub)
ssh-keygen -s ca -I USER_ID -n LOGIN_NAME -V +12w -z 1 id_ecdsa.pub
```

Quick explanation:

|Option|Explanation|
|---|---|
|```-s ca```|you want to use your CA to sign|
|```-I USER_ID```|the id of your user / the username. The server writes it to its log at every login|
|```-n LOGIN_NAME```|the user name on the server that this person may log in as, several can be separated by commas. Without it the server refuses the certificate|
|```-V +12w```|how long before the certificate expires - here valid for 12 weeks. A stolen key works until then unless you revoke it, so shorter is safer|
|```-z 1```|the serial number of this certificate - can be used to make this particular certificate invalid later, should be unique|
|```id_ecdsa.pub```|the public key of the developer which you want to sign|

It will generate the certificate ```id_ecdsa-cert.pub``` which you can send to the developer and they put it into their ```~/.ssh``` folder next to their public-private key pair.

Test the configuration and restart the SSH server, then check that the login with the certificate works:

```bash
sshd -t && systemctl restart ssh # the service is named sshd on RHEL-based systems
```

Once it works, stop the server from accepting the keys in ```~/.ssh/authorized_keys```. Otherwise anybody who gets in once can add a key there, and that key keeps working after the certificate expires or is revoked. Add this line to ```/etc/ssh/sshd_config``` and restart the SSH server again:

```conf
AuthorizedKeysFile none
```

**Warning: after this change a certificate is the only way to log in. Keep your current session open and test the login from a second terminal, otherwise you might lose access to your server!**

#### Advanced

You probably have developers with different experience and different teams and roles and not everyone accessing the same servers.

On the server, create the folder to configure access:

```bash
mkdir /etc/ssh/auth_principals
```

Inside that folder, you can create files with the name of the server user that someone could login as. For example to let some roles log in as *ubuntu*, add the file ```/etc/ssh/auth_principals/ubuntu```.  
Now edit the file and add the roles, one per line:

```conf
admin
senior-developer
```

Do not create a file for *root*: the root login stays disabled, see [Hardening the SSH server](#hardening-the-ssh-server).

Configure the server to use roles by again adding a line to ```/etc/ssh/sshd_config```:

```conf
AuthorizedPrincipalsFile /etc/ssh/auth_principals/%u
```

**Warning: from now on the login name in a certificate is no longer enough. A server user can only be reached with a certificate that has one of the roles in the file of that user, and a user without a file cannot be reached with a certificate at all. Create the files before you add this line!**

This is how you sign a key with roles:

```bash
ssh-keygen -s ca -I USER_ID -n ROLE1,ROLE2 -V +12w -z 2 id_ecdsa.pub
```

**There can’t be spaces between the comma for different roles!**

### Revoking keys

Finally, if you want to invalidate a certificate, you can do that by the user name or the serial number of the certificate (```-z``` flag). It’s recommended to make a list of generated certificates in an Excel spreadsheet or have a database depending on the number of your users.

```bash
ssh-keygen -k -f revoked-keys -u -s ca list-to-revoke
```

**For the initial generation, use it without the update flag (```-u```).**

The list-to-revoke needs to consist of usernames (ids) or serial numbers (```-z``` flag during generation) like this:

```output
serial: 1
id: test.user
```

This would revoke access to the certificate with serial ```1``` and all certificates with id ```test.user```.

To make the server respect revoked keys, you need to add the generated / updated revoked keys file to ```/etc/ssh/revoked-keys``` and configure it again in ```/etc/ssh/sshd_config```:

```conf
RevokedKeys /etc/ssh/revoked-keys
```

Copy the updated file to every server each time you revoke something: a server only knows the revocations in its own copy.

**Warning: Make sure that the ```revoked-keys``` file is accessible and readable, otherwise you might lose access to your server!**

### Host certificates

The same idea works for the servers. If you sign the host key of each server, the clients can verify a server that they have never seen before, or whose host keys were regenerated, without the "host key has changed" warning that people learn to ignore.

Generate a second CA for the hosts. With separate keys, a leak of one of them does not affect the other:

```bash
# Inside your ~/my-ca folder
ssh-keygen -t ecdsa -b 384 -C "Host CA" -f host-ca
```

Copy the public host key of the server (for example ```/etc/ssh/ssh_host_ecdsa_key.pub```) to your CA machine and sign it. The ```-h``` option makes it a host certificate, and ```-n``` must list every name and address that the clients use to reach this server:

```bash
ssh-keygen -s host-ca -I server.example.com -h -n server.example.com,10.5.5.10 -V +52w ssh_host_ecdsa_key.pub
```

Copy the generated ```ssh_host_ecdsa_key-cert.pub``` to ```/etc/ssh/``` on the server, add this line to ```/etc/ssh/sshd_config``` and restart the SSH server:

```conf
HostCertificate /etc/ssh/ssh_host_ecdsa_key-cert.pub
```

On the clients, add one line to ```~/.ssh/known_hosts``` (or to ```/etc/ssh/ssh_known_hosts``` for all the users of the machine). It says which hosts the CA may vouch for, followed by the content of ```host-ca.pub```:

```conf
@cert-authority *.example.com,10.5.5.* ecdsa-sha2-nistp384 AAAA...
```

Sign the host key again before the certificate expires and every time the host key is regenerated. Repeat this for each host key type that the server has.

## SSH Bastion

An SSH bastion is a critical component of your computing environment, as it reduces the attack surface to just one machine. Therefore, setting up security on this machine is absolutely critical. Before we get to SSH configuration, make sure that the regular Linux security hardening is applied:

* All network ports except those needed for SSH are not accessible from the Internet
* SSH port is moved from 22 to something else
* ```root``` user is disabled

### Access a host via bastion

To use a bastion, execute the following command:

```bash
ssh -J bastion.example.com 10.5.5.10
```

To avoid using -J flag many times, you can configure your client to apply this flag automatically based on the destination host name or address, and you can use wildcards.  
Edit ```~/.ssh/config```:

```conf
Host 10.5.5.*
    ProxyJump bastion.example.com
```

With the configuration above in place, the user only needs to execute ```ssh 10.5.5.10```.

**With `ProxyJump` your machine logs in to the bastion and then, through it, to the destination host. Both logins use the key and the certificate on your machine, so never copy private keys to the bastion. If the two hosts need a different user or key, add the `User` and `IdentityFile` to the configuration of each host:**

```conf
Host bastion.example.com
    Hostname bastion.example.com
    User bastion-user
    Identityfile /path/to/bastion-key.key
    IdentitiesOnly yes
    ServerAliveInterval 30
    ServerAliveCountMax 3
Host remote-host
    Hostname destination.remote.host
    User host-username
    ProxyJump bastion.example.com
    Identityfile /path/to/remote-host-key.key
    IdentitiesOnly yes
    ServerAliveInterval 30
    ServerAliveCountMax 3
```

### Use the bastion as a SOCKS5 Proxy

With the following configuration set run `ssh -N my-bastion`. The `-N` option keeps the connection open without starting a session, which the bastion refuses:

```conf
Host my-bastion
	Hostname <bastion_ip>
	User bastionuser
	Identityfile <path_to_private_key.key>
	DynamicForward 8080
	Compression yes # Optional
	LogLevel QUIET # Optional
```

This creates a SOCKS5 proxy on `localhost:8080`. You need to configure your browser to use the proxy like you configure it for Tor from proxy settings. The proxy only reaches the destinations that the `PermitOpen` line of the bastion allows, see the next section.

### Bastion configuration

Regular users must only be able to jump through the bastion, not log in to it. Create a separate user account for them, in this example we’ll call it ```bastionuser```, and add this block at the end of ```/etc/ssh/sshd_config```:

```conf
Match User bastionuser
	# No terminal and no remote commands
	PermitTTY no
	ForceCommand /usr/sbin/nologin

	# Only jump to the SSH port of other hosts, nothing else
	AllowTcpForwarding local
	PermitOpen *:22
	AllowAgentForwarding no
	AllowStreamLocalForwarding no
	X11Forwarding no
	PermitTunnel no
	GatewayPorts no
```

Keep in mind:

* `PermitOpen` lists the destinations that can be reached through the bastion, as `host:port` separated by spaces. A `*` in place of the host means any host. Without this line the bastion forwards to every host and port that it can reach, including its own local services and the metadata endpoint of a cloud provider. If you use the SOCKS5 proxy, add the ports that you need, for example `PermitOpen *:22 *:443`.
* The administrators of the bastion keep their own user account, which this block does not touch. If you put the same lines outside of a `Match` block, nobody can log in to the bastion anymore, administrators included: only do that if you have console access.
* All the regular users share the `bastionuser` account, but the server logs the ID of the certificate (the `-I` value) at every login, so you can still tell who connected. This only holds if every person has their own certificate.

Test the configuration, then restart the SSH server:

```bash
sshd -t && systemctl restart ssh # the service is named sshd on RHEL-based systems
```

The regular users will have to use the following client configuration:

```conf
Host 10.5.5.*
    ProxyJump bastionuser@bastion.example.com
```

The bastion and the destination machines must both trust your CA, see [How to properly manage keys](#how-to-properly-manage-keys). The certificate of a user must be valid on both: sign it with `bastionuser` and with the login name (or the role) for the destination machines, for example `-n bastionuser,LOGIN_NAME`.

## Hardening the SSH server

Install a Host Intrusion Detection System such as [OSSEC](server-hardening.md#install--configure-ossec-hids) or Wazuh (which also uses OSSEC). You can also combine Suricata with Wazuh to have alerts directly in your SIEM.

Apply the following configuration to the ```/etc/ssh/sshd_config``` file:

```conf
# Disable root ssh acces
PermitRootLogin no

# Disable password login
PasswordAuthentication no
AuthenticationMethods publickey

# Drop connections whose client stopped responding (it is probed after 300 seconds of silence)
ClientAliveInterval 300

# Explicitly allow SSH users. Replace the placeholders with all the users of this server
# (on the bastion: bastionuser and the administrators): everybody else is locked out
AllowUsers <user1> <user2>
```

`ClientAliveInterval` does not log out a user who is idle. If you need that and the server runs OpenSSH 9.2 or newer, also add `ChannelTimeout session:*=30m`, which closes a session after 30 minutes without traffic.

**You should also change the port SSH server is lisening on to avoid SSH port scanning (which creates quite a lot of noise in the logs and IDSes), but do not be lazy and use ports that end in 22 such as 10022 or 30022, those are easy to guess.**

### Cryptography

The settings below follow the [USG follow-up joint statement on post-quantum cryptography](https://www.cisa.gov/news-events/news/usg-follow-joint-statement-post-quantum-cryptography) (ODNI, ONCD, NSA, CISA and NIST, 30 December 2026) and the [NIST transition timelines](https://csrc.nist.gov/projects/crypto-transitions/timelines) it refers to:

|Algorithms|Status|In OpenSSH|
|---|---|---|
|Elliptic curves smaller than 384 bits|Deprecated now, disallowed after 31 December 2027|`ssh-ed25519`, `ecdsa-sha2-nistp256`, `curve25519-sha256`, `ecdh-sha2-nistp256`|
|RSA (2048 bits or more), P-384, P-521|Interim only: acceptable through 2028, deprecated from 2029|`rsa-sha2-256/512`, `ecdsa-sha2-nistp384/521`, `ecdh-sha2-nistp384/521`|
|ML-KEM, ML-DSA|The post-quantum standards to migrate to|`mlkem768x25519-sha256` (OpenSSH 9.9+), `ssh-mldsa87-p384` (OpenSSH 10.7+)|

Finite-field Diffie-Hellman key exchange is dropped as well (`sshd` stopped offering it by default in OpenSSH 10.0), so filtering `/etc/ssh/moduli` is no longer needed. Ciphers and MACs are unchanged: the statement only covers public-key algorithms.

What to use, based on the OpenSSH version of the server (check with `ssh -V`). Each version links to its complete procedure:

|OpenSSH version|Key exchange|Host, user and CA keys|`ssh-keygen` options|
|---|---|---|---|
|[8.9 to 9.0](#openssh-89-to-90) (Ubuntu 22.04)|`ecdh-sha2-nistp384`, `ecdh-sha2-nistp521` (interim, not post-quantum)|ECDSA P-384 or RSA 4096|`-t ecdsa -b 384` or `-t rsa -b 4096`|
|[9.1 to 9.8](#openssh-91-to-98) (Ubuntu 24.04)|`ecdh-sha2-nistp384`, `ecdh-sha2-nistp521` (interim, not post-quantum)|ECDSA P-384 or RSA 4096|`-t ecdsa -b 384` or `-t rsa -b 4096`|
|[9.9 to 10.5](#openssh-99-to-105) (Ubuntu 26.04)|`mlkem768x25519-sha256`|ECDSA P-384 or RSA 4096|`-t ecdsa -b 384` or `-t rsa -b 4096`|
|[10.6](#openssh-106)|`mlkem768x25519-sha256`|ML-DSA-44 + Ed25519 hybrid|`-t mldsa44-ed25519`|
|[10.7 or newer](#openssh-107-or-newer)|`mlkem768x25519-sha256`|ML-DSA-87 + ECDSA P-384 hybrid|`-t mldsa87-p384`|

Follow the procedure for the OpenSSH version of the server. For user and CA keys, a key only works if every machine that handles it knows its type: the client and the server for a user key, the machine that signs and the servers for a CA key. Use the key type from the row of the oldest OpenSSH involved.

About the key exchange algorithms:

* `mlkem768x25519-sha256` is a hybrid of ML-KEM-768 (the parameter set NIST recommends as default) and X25519. OpenSSH has no pure ML-KEM key exchange, and NIST allows hybrids in which at least one input comes from an approved scheme such as ML-KEM.
* `ecdh-sha2-nistp384` and `ecdh-sha2-nistp521` are approved by NIST as an interim step only. They are not post-quantum: traffic recorded today can be decrypted once a large enough quantum computer exists. From OpenSSH 9.9 they are only the fallback for clients without ML-KEM: remove them from `KexAlgorithms` once all your clients run OpenSSH 9.9 or newer.
* `sntrup761x25519-sha512@openssh.com` is post-quantum and exists in all the versions above, but it is not a NIST standard, so it is not part of the configurations. On a server older than OpenSSH 9.9, put it first in `KexAlgorithms` if protection of recorded traffic matters more to you than using only NIST-approved algorithms.

Before you start, on any version:

1. **Re-issue the user keys and the CA key with a key type from the table. Every configuration below rejects Ed25519 and ECDSA P-256 user keys and certificates, so otherwise you might lose access to your server!**
2. If you applied an older version of this guide, delete `/etc/ssh/sshd_config.d/ssh-audit_hardening.conf` and `/etc/ssh/sshd_config.d/hardening.conf`. The file is now named `00-hardening.conf`, because `sshd` keeps the first value that it reads for each option and reads the files of this folder in name order.
3. Keep your current session open until the last step of the procedure succeeded.

#### OpenSSH 8.9 to 9.0

Ubuntu 22.04 ships OpenSSH 8.9. These versions have no ML-KEM, so the key exchange is not post-quantum: treat this configuration as temporary and plan the upgrade. They also have no `RequiredRSASize`, so `sshd` cannot enforce a minimum RSA key size: check yourself that no user or CA RSA key is smaller than 3072 bits.

**Step 1.** Replace the host keys:

```bash
rm /etc/ssh/ssh_host_*
ssh-keygen -t ecdsa -b 384 -f /etc/ssh/ssh_host_ecdsa_key -N ""
ssh-keygen -t rsa -b 4096 -f /etc/ssh/ssh_host_rsa_key -N ""
```

**Step 2.** Write the configuration:

```bash
cat > /etc/ssh/sshd_config.d/00-hardening.conf << 'EOF'
# Host keys: ECDSA P-384 and RSA 4096
HostKey /etc/ssh/ssh_host_ecdsa_key
HostKey /etc/ssh/ssh_host_rsa_key

# Key exchange: P-384 and P-521 (interim, not post-quantum)
KexAlgorithms ecdh-sha2-nistp384,ecdh-sha2-nistp521

# Ciphers and MACs, as per sshaudit.com hardening guide
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com,aes256-ctr,aes192-ctr,aes128-ctr
MACs hmac-sha2-256-etm@openssh.com,hmac-sha2-512-etm@openssh.com,umac-128-etm@openssh.com

# Host key, user key and CA signatures: P-384, P-521 and RSA
HostKeyAlgorithms ecdsa-sha2-nistp384,ecdsa-sha2-nistp384-cert-v01@openssh.com,rsa-sha2-512,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256,rsa-sha2-256-cert-v01@openssh.com
PubkeyAcceptedAlgorithms ecdsa-sha2-nistp384,ecdsa-sha2-nistp384-cert-v01@openssh.com,ecdsa-sha2-nistp521,ecdsa-sha2-nistp521-cert-v01@openssh.com,rsa-sha2-512,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256,rsa-sha2-256-cert-v01@openssh.com
CASignatureAlgorithms ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,rsa-sha2-512,rsa-sha2-256
EOF
```

**Step 3.** Test the configuration, then restart the SSH server:

```bash
sshd -t && systemctl restart ssh # the service is named sshd on RHEL-based systems
```

**Step 4.** From a second terminal, check that you can still log in and that the client reports this key exchange:

```bash
ssh -v user@server true 2>&1 | grep 'kex: algorithm'
# debug1: kex: algorithm: ecdh-sha2-nistp384
```

#### OpenSSH 9.1 to 9.8

Ubuntu 24.04 ships OpenSSH 9.6. These versions have no ML-KEM, so the key exchange is not post-quantum: treat this configuration as temporary and plan the upgrade (Ubuntu 26.04 ships OpenSSH 10.2).

**Step 1.** Replace the host keys:

```bash
rm /etc/ssh/ssh_host_*
ssh-keygen -t ecdsa -b 384 -f /etc/ssh/ssh_host_ecdsa_key -N ""
ssh-keygen -t rsa -b 4096 -f /etc/ssh/ssh_host_rsa_key -N ""
```

**Step 2.** Write the configuration:

```bash
cat > /etc/ssh/sshd_config.d/00-hardening.conf << 'EOF'
# Host keys: ECDSA P-384 and RSA 4096
HostKey /etc/ssh/ssh_host_ecdsa_key
HostKey /etc/ssh/ssh_host_rsa_key

# Key exchange: P-384 and P-521 (interim, not post-quantum)
KexAlgorithms ecdh-sha2-nistp384,ecdh-sha2-nistp521

# Ciphers and MACs, as per sshaudit.com hardening guide
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com,aes256-ctr,aes192-ctr,aes128-ctr
MACs hmac-sha2-256-etm@openssh.com,hmac-sha2-512-etm@openssh.com,umac-128-etm@openssh.com

# Host key, user key and CA signatures: P-384, P-521 and RSA of 3072 bits or more
HostKeyAlgorithms ecdsa-sha2-nistp384,ecdsa-sha2-nistp384-cert-v01@openssh.com,rsa-sha2-512,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256,rsa-sha2-256-cert-v01@openssh.com
PubkeyAcceptedAlgorithms ecdsa-sha2-nistp384,ecdsa-sha2-nistp384-cert-v01@openssh.com,ecdsa-sha2-nistp521,ecdsa-sha2-nistp521-cert-v01@openssh.com,rsa-sha2-512,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256,rsa-sha2-256-cert-v01@openssh.com
CASignatureAlgorithms ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,rsa-sha2-512,rsa-sha2-256
RequiredRSASize 3072
EOF
```

**Step 3.** Test the configuration, then restart the SSH server:

```bash
sshd -t && systemctl restart ssh # the service is named sshd on RHEL-based systems
```

**Step 4.** From a second terminal, check that you can still log in and that the client reports this key exchange:

```bash
ssh -v user@server true 2>&1 | grep 'kex: algorithm'
# debug1: kex: algorithm: ecdh-sha2-nistp384
```

#### OpenSSH 9.9 to 10.5

Ubuntu 26.04 ships OpenSSH 10.2. These versions have the post-quantum key exchange, but no post-quantum signatures yet.

**Step 1.** Replace the host keys:

```bash
rm /etc/ssh/ssh_host_*
ssh-keygen -t ecdsa -b 384 -f /etc/ssh/ssh_host_ecdsa_key -N ""
ssh-keygen -t rsa -b 4096 -f /etc/ssh/ssh_host_rsa_key -N ""
```

**Step 2.** Write the configuration:

```bash
cat > /etc/ssh/sshd_config.d/00-hardening.conf << 'EOF'
# Host keys: ECDSA P-384 and RSA 4096
HostKey /etc/ssh/ssh_host_ecdsa_key
HostKey /etc/ssh/ssh_host_rsa_key

# Key exchange: ML-KEM hybrid first, P-384 and P-521 for clients without ML-KEM
KexAlgorithms mlkem768x25519-sha256,ecdh-sha2-nistp384,ecdh-sha2-nistp521

# Ciphers and MACs, as per sshaudit.com hardening guide
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com,aes256-ctr,aes192-ctr,aes128-ctr
MACs hmac-sha2-256-etm@openssh.com,hmac-sha2-512-etm@openssh.com,umac-128-etm@openssh.com

# Host key, user key and CA signatures: P-384, P-521 and RSA of 3072 bits or more
HostKeyAlgorithms ecdsa-sha2-nistp384,ecdsa-sha2-nistp384-cert-v01@openssh.com,rsa-sha2-512,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256,rsa-sha2-256-cert-v01@openssh.com
PubkeyAcceptedAlgorithms ecdsa-sha2-nistp384,ecdsa-sha2-nistp384-cert-v01@openssh.com,ecdsa-sha2-nistp521,ecdsa-sha2-nistp521-cert-v01@openssh.com,rsa-sha2-512,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256,rsa-sha2-256-cert-v01@openssh.com
CASignatureAlgorithms ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,rsa-sha2-512,rsa-sha2-256
RequiredRSASize 3072
EOF
```

**Step 3.** Test the configuration, then restart the SSH server:

```bash
sshd -t && systemctl restart ssh # the service is named sshd on RHEL-based systems
```

**Step 4.** From a second terminal, check that you can still log in. With a client that runs OpenSSH 9.9 or newer, it must report the post-quantum key exchange:

```bash
ssh -v user@server true 2>&1 | grep 'kex: algorithm'
# debug1: kex: algorithm: mlkem768x25519-sha256
```

#### OpenSSH 10.6

This version adds the first post-quantum signature, a hybrid of ML-DSA-44 and Ed25519. The ECDSA P-384 and RSA 4096 host keys stay, so that older clients can still verify the server.

**Step 1.** Replace the host keys:

```bash
rm /etc/ssh/ssh_host_*
ssh-keygen -t mldsa44-ed25519 -f /etc/ssh/ssh_host_mldsa44_ed25519_key -N ""
ssh-keygen -t ecdsa -b 384 -f /etc/ssh/ssh_host_ecdsa_key -N ""
ssh-keygen -t rsa -b 4096 -f /etc/ssh/ssh_host_rsa_key -N ""
```

**Step 2.** Write the configuration:

```bash
cat > /etc/ssh/sshd_config.d/00-hardening.conf << 'EOF'
# Host keys: ML-DSA-44 + Ed25519 hybrid, then ECDSA P-384 and RSA 4096 for older clients
HostKey /etc/ssh/ssh_host_mldsa44_ed25519_key
HostKey /etc/ssh/ssh_host_ecdsa_key
HostKey /etc/ssh/ssh_host_rsa_key

# Key exchange: ML-KEM hybrid first, P-384 and P-521 for clients without ML-KEM
KexAlgorithms mlkem768x25519-sha256,ecdh-sha2-nistp384,ecdh-sha2-nistp521

# Ciphers and MACs, as per sshaudit.com hardening guide
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com,aes256-ctr,aes192-ctr,aes128-ctr
MACs hmac-sha2-256-etm@openssh.com,hmac-sha2-512-etm@openssh.com,umac-128-etm@openssh.com

# Host key, user key and CA signatures: ML-DSA hybrid, P-384, P-521 and RSA of 3072 bits or more
HostKeyAlgorithms ssh-mldsa44-ed25519,ssh-mldsa44-ed25519-cert,ecdsa-sha2-nistp384,ecdsa-sha2-nistp384-cert-v01@openssh.com,rsa-sha2-512,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256,rsa-sha2-256-cert-v01@openssh.com
PubkeyAcceptedAlgorithms ssh-mldsa44-ed25519,ssh-mldsa44-ed25519-cert,ecdsa-sha2-nistp384,ecdsa-sha2-nistp384-cert-v01@openssh.com,ecdsa-sha2-nistp521,ecdsa-sha2-nistp521-cert-v01@openssh.com,rsa-sha2-512,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256,rsa-sha2-256-cert-v01@openssh.com
CASignatureAlgorithms ssh-mldsa44-ed25519,ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,rsa-sha2-512,rsa-sha2-256
RequiredRSASize 3072
EOF
```

**Step 3.** Test the configuration, then restart the SSH server:

```bash
sshd -t && systemctl restart ssh # the service is named sshd on RHEL-based systems
```

**Step 4.** From a second terminal, check that you can still log in. With a client that runs OpenSSH 9.9 or newer, it must report the post-quantum key exchange:

```bash
ssh -v user@server true 2>&1 | grep 'kex: algorithm'
# debug1: kex: algorithm: mlkem768x25519-sha256
```

An OpenSSH 10.6 client still prefers the ECDSA host key (10.7 clients prefer the hybrid ones by default). To make it verify the server with the hybrid host key, add this to `~/.ssh/config` on the client:

```conf
Host *
    HostKeyAlgorithms ^ssh-mldsa44-ed25519
```

#### OpenSSH 10.7 or newer

This version adds a hybrid of ML-DSA-87 and ECDSA P-384, in which both halves are approved. The ECDSA P-384 and RSA 4096 host keys stay, so that older clients can still verify the server. User and CA keys of the ML-DSA-44 + Ed25519 type are still accepted, so that keys issued for OpenSSH 10.6 keep working.

**Step 1.** Replace the host keys:

```bash
rm /etc/ssh/ssh_host_*
ssh-keygen -t mldsa87-p384 -f /etc/ssh/ssh_host_mldsa87_p384_key -N ""
ssh-keygen -t ecdsa -b 384 -f /etc/ssh/ssh_host_ecdsa_key -N ""
ssh-keygen -t rsa -b 4096 -f /etc/ssh/ssh_host_rsa_key -N ""
```

**Step 2.** Write the configuration:

```bash
cat > /etc/ssh/sshd_config.d/00-hardening.conf << 'EOF'
# Host keys: ML-DSA-87 + ECDSA P-384 hybrid, then ECDSA P-384 and RSA 4096 for older clients
HostKey /etc/ssh/ssh_host_mldsa87_p384_key
HostKey /etc/ssh/ssh_host_ecdsa_key
HostKey /etc/ssh/ssh_host_rsa_key

# Key exchange: ML-KEM hybrid first, P-384 and P-521 for clients without ML-KEM
KexAlgorithms mlkem768x25519-sha256,ecdh-sha2-nistp384,ecdh-sha2-nistp521

# Ciphers and MACs, as per sshaudit.com hardening guide
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com,aes256-ctr,aes192-ctr,aes128-ctr
MACs hmac-sha2-256-etm@openssh.com,hmac-sha2-512-etm@openssh.com,umac-128-etm@openssh.com

# Host key, user key and CA signatures: ML-DSA hybrids, P-384, P-521 and RSA of 3072 bits or more
HostKeyAlgorithms ssh-mldsa87-p384,ssh-mldsa87-p384-cert,ecdsa-sha2-nistp384,ecdsa-sha2-nistp384-cert-v01@openssh.com,rsa-sha2-512,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256,rsa-sha2-256-cert-v01@openssh.com
PubkeyAcceptedAlgorithms ssh-mldsa87-p384,ssh-mldsa87-p384-cert,ssh-mldsa44-ed25519,ssh-mldsa44-ed25519-cert,ecdsa-sha2-nistp384,ecdsa-sha2-nistp384-cert-v01@openssh.com,ecdsa-sha2-nistp521,ecdsa-sha2-nistp521-cert-v01@openssh.com,rsa-sha2-512,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256,rsa-sha2-256-cert-v01@openssh.com
CASignatureAlgorithms ssh-mldsa87-p384,ssh-mldsa44-ed25519,ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,rsa-sha2-512,rsa-sha2-256
RequiredRSASize 3072
EOF
```

**Step 3.** Test the configuration, then restart the SSH server:

```bash
sshd -t && systemctl restart ssh # the service is named sshd on RHEL-based systems
```

**Step 4.** From a second terminal, check that you can still log in. With a client that runs OpenSSH 9.9 or newer, it must report the post-quantum key exchange:

```bash
ssh -v user@server true 2>&1 | grep 'kex: algorithm'
# debug1: kex: algorithm: mlkem768x25519-sha256
```

### Second factor authentication and sudo

Probably the simplest yet most effective control is to implement a second factor authentication in your SSH server. [Google’s Google Authenticator PAM module](https://goteleport.com/blog/ssh-2fa-tutorial/) is the popular choice. But it only supports TOTP-based authentication. For more robust authentication, opt for solutions that enable authentication based on [U2F](https://www.yubico.com/authentication-standards/fido-u2f/) or [WebAuthn](https://en.wikipedia.org/wiki/WebAuthn) for SSH. Keep in mind that the OpenSSH FIDO key types `ecdsa-sk` and `ed25519-sk` use P-256 and Ed25519, so the configurations above reject them. OpenSSH 10.7 adds a P-384 type (`ecdsa384-sk`): to use it, add `sk-ecdsa-sha2-nistp384@openssh.com` to `PubkeyAcceptedAlgorithms`.

If, after adding an extra user, and you login via SSH you need to input the password for `sudo`, please run `visudo` and add the following lines at the end of the file then restart `ssh` service (this is made for `ubuntu` user):

```conf
# User rules for ubuntu
ubuntu ALL=(ALL) NOPASSWD:ALL
```

## SFTP Only

**Step 1.** Create the user and its folders. `sshd` only accepts a chroot directory if it and every folder above it are owned by `root` and not writable by anybody else, so it cannot be inside the home of the user:

```bash
useradd -m -s /usr/sbin/nologin sftp.user
mkdir -p /srv/sftp/sftp.user/upload
chown root:root /srv/sftp /srv/sftp/sftp.user
chmod 755 /srv/sftp /srv/sftp/sftp.user
chown sftp.user:sftp.user /srv/sftp/sftp.user/upload
```

**Step 2.** Make the following changes in `/etc/ssh/sshd_config`:

- If the file has an `AllowUsers` line, add `sftp.user` to it.
- Replace the existing `Subsystem sftp` line with `Subsystem sftp internal-sftp`. Do not add a second line: only the first one counts.
- Add this block at the end of the file:

```conf
Match User sftp.user
    ChrootDirectory /srv/sftp/%u
    ForceCommand internal-sftp
    PermitTTY no
    X11Forwarding no
    AllowTcpForwarding no
    AllowAgentForwarding no
```

**Step 3.** Test the changes, then restart the SSH server:

```bash
sshd -t && systemctl restart ssh # the service is named sshd on RHEL-based systems
```

**Step 4.** Check that the user lands in the chroot and can only write to `upload`:

```bash
sftp sftp.user@server
```

The user logs in with a key and a certificate like everybody else, signed with `-n sftp.user`. Password login is not enabled, and the `AuthenticationMethods publickey` line of the hardening section blocks it anyway. If a partner really cannot use keys, add `PasswordAuthentication yes` and `AuthenticationMethods password` to the block above, and restrict who can reach the SSH port, because passwords can be brute-forced.

## Sources

* [paepper.com](https://www.paepper.com/blog/posts/how-to-properly-manage-ssh-keys-for-server-access/)
* [goteleport.com](https://goteleport.com/blog/ssh-bastion-host/)
* [Visual Guide to SSH tunnels](https://robotmoon.com/ssh-tunnels/)
* [`ssh_config` Docs](https://man7.org/linux/man-pages/man5/ssh_config.5.html)
* [ssh-audit.com](https://www.sshaudit.com/hardening_guides.html)
* [CISA - USG Follow-Up Joint Statement on Post Quantum Cryptography](https://www.cisa.gov/news-events/news/usg-follow-joint-statement-post-quantum-cryptography)
* [NIST - Cryptographic Algorithm Transitions](https://csrc.nist.gov/projects/crypto-transitions)
* [OpenSSH - Post-Quantum Cryptography](https://www.openssh.org/pq.html)

## Future Update

* [Google’s Google Authenticator PAM module](https://goteleport.com/blog/ssh-2fa-tutorial/)
