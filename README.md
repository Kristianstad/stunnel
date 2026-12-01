# stunnel
Secure and Minimal stunnel (TLS proxy). Runs as a non-privileged user and can therefore only listen on unprivileged ports (>=1024); map the port you want to expose with `-p`, f ex `-p 636:8636`.

A self-signed certificate is generated at startup if no private key is provided. The stunnel configuration is generated from the VAR-parameters below, or you can provide your own.

Logs go to stderr (`docker logs`). Increase VAR_DEBUG to log more.

## Environment variables
### pre-set runtime variables
* VAR_LINUX_USER="stunnel"
* VAR_LISTEN_PORT="8443" (the port this container listens to internally, must be >=1024)
* VAR_SERVICE="stunnel" (name of the stunnel service section)
* VAR_CLIENT="no" (set to yes to wrap a plain local listener in TLS towards a remote TLS server)
* VAR_DEBUG="5" (stunnel debug level, 0-7)
* VAR_DELAY="no"
* VAR_VERIFY_CHAIN="no" (yes = verify the peer certificate chain against VAR_CA_FILE, see Certificate verification)
* VAR_VERIFY_PEER="no" (yes = only trust the exact certificate found in VAR_CA_FILE, i e pinning)
* VAR_KEEPALIVE="yes" (TCP keepalive, see Keepalive and idle timeout)
* VAR_KEEPALIVE_IDLE="60" (seconds without traffic before the first keepalive probe)
* VAR_KEEPALIVE_INTVL="10" (seconds between keepalive probes)
* VAR_KEEPALIVE_CNT="3" (unanswered probes before the connection is closed)
* VAR_CA_FILE="/etc/ssl/certs/ca-certificates.crt"
* VAR_CONFIG_DIR="/etc/stunnel"
* VAR_CONFIG_FILE="/etc/stunnel/generated.conf"
* VAR_CERT_FILE="/etc/stunnel/stunnel.pem"
* VAR_KEY_FILE="/etc/stunnel/stunnel.key"
* VAR_CERT_CN="localhost" (common name of the generated self-signed certificate)
* VAR_CERT_DAYS="365" (validity of the generated self-signed certificate)
* VAR_FINAL_COMMAND='stunnel $VAR_CONFIG_FILE'

### Runtime variables
* VAR_LISTEN_ADDRESS (address to listen on, f ex 0.0.0.0 or 127.0.0.1. Optional, default is all addresses, IPv4 and IPv6)
* VAR_TIMEOUT_IDLE (seconds a connection may be idle before stunnel closes it. Optional, stunnel default is 43200)
* VAR_HOST (host to connect to, required unless you provide your own configuration file)
* VAR_PORT (port to connect to, required unless you provide your own configuration file)
* VAR_CHECK_HOST (host name the peer certificate must match. Optional, single value)
* VAR_CHECK_IP (IP address the peer certificate must match. Optional, single value)
* VAR_SNI (server name sent to the remote server. Optional, client mode only)
* VAR_PROTOCOL (stunnel protocol negotiation, f ex pgsql. Optional)
* VAR_CIPHERS (stunnel ciphers. Optional)
* VAR_PSKSECRETS_FILE (file with PSK secrets. Optional)

## Keepalive and idle timeout
TCP keepalive is enabled by default on both sides of the proxy: towards the client and towards the remote host. After VAR_KEEPALIVE_IDLE seconds without traffic a probe is sent, and then every VAR_KEEPALIVE_INTVL seconds. After VAR_KEEPALIVE_CNT unanswered probes the connection is closed. With the defaults a dead peer is detected after about 90 seconds (60 + 10 x 3), compared with more than two hours with typical kernel defaults. The probes also stop firewalls and overlay networks from dropping connections that are idle but still in use. Set VAR_KEEPALIVE="no" to disable.

VAR_TIMEOUT_IDLE is the number of seconds a connection can go without any data in either direction before stunnel closes it. Keepalive probes do not count as data. Set it higher than the idle timeout of whatever connects to stunnel (f ex a proxy with a connection pool), otherwise that client may try to reuse a connection that stunnel has just closed. An idle timeout is logged as "Connection reset".

## Certificate verification
Verification is off by default. Use VAR_VERIFY_CHAIN or VAR_VERIFY_PEER, not both.

| Situation | Settings |
| --- | --- |
| Server without client authentication | none (default) |
| Server requiring client certificates (mutual TLS) | VAR_VERIFY_CHAIN=yes and VAR_CA_FILE=your own CA |
| Client verifying the remote server | VAR_CLIENT=yes, VAR_VERIFY_CHAIN=yes, VAR_CHECK_HOST (or VAR_CHECK_IP) and VAR_SNI |
| Client trusting only one known certificate | VAR_CLIENT=yes, VAR_VERIFY_PEER=yes and VAR_CA_FILE=that certificate |

**Mutual TLS:** the default VAR_CA_FILE is the public CA bundle. With VAR_VERIFY_CHAIN=yes on a server, that would accept client certificates signed by any public CA. Always point VAR_CA_FILE at your own CA.

**Client mode:** VAR_VERIFY_CHAIN only proves that the certificate was signed by a trusted CA. Add VAR_CHECK_HOST or VAR_CHECK_IP to also check that it belongs to the server you connect to. A warning is logged at startup if they are missing.

Example, protect a local plaintext client and verify the remote server:

    docker run -d \
      -e VAR_CLIENT=yes -e VAR_HOST=db.example.com -e VAR_PORT=5432 -e VAR_LISTEN_PORT=8432 \
      -e VAR_VERIFY_CHAIN=yes -e VAR_CHECK_HOST=db.example.com -e VAR_SNI=db.example.com \
      ghcr.io/kristianstad/stunnel

## Certificate and private key
If VAR_KEY_FILE is missing or empty, a self-signed certificate and key are generated at startup (VAR_CERT_CN, VAR_CERT_DAYS). To use your own, mount them and point VAR_CERT_FILE and VAR_KEY_FILE at them. The files must be readable by the stunnel user (uid 102, gid 0).

The container refuses to start if only one of the certificate and the key is present.

In client mode with a generated configuration (VAR_CLIENT=yes), no certificate is generated and none is used, unless you provide both VAR_CERT_FILE and VAR_KEY_FILE. Provide them to present a client certificate (mutual TLS).

## Your own stunnel configuration
If VAR_CONFIG_FILE exists and is not empty, it is used as it is and no configuration is generated (VAR_HOST and VAR_PORT are then not needed). The generated certificate and key are still created at VAR_CERT_FILE and VAR_KEY_FILE if missing, so your configuration can refer to them. This also applies in client mode. Note that `setuid`, `setgid` and `chroot` must not be used, since stunnel never runs as root.

## Example
Secure an LDAP container named `directory` on port 636:

    docker run -d --name ldaps --link directory:ldap \
      --cap-drop ALL --cap-add CHOWN --cap-add SETPCAP --cap-add SETGID --cap-add SETUID \
      -e VAR_HOST=ldap -e VAR_PORT=389 -e VAR_LISTEN_PORT=8636 \
      -p 636:8636 \
      ghcr.io/kristianstad/stunnel

## Healthcheck
`healthcheck` (same program as in tcp_proxy) is included. Without arguments it connects to 127.0.0.1 on VAR_LISTEN_PORT. Use it without `--tls`: that option performs a PostgreSQL SSLRequest before the TLS handshake and is not meant for stunnel. Each check is a plain TCP connect, which stunnel logs as an "unexpected eof" error. The check connects to 127.0.0.1, so it reports unhealthy if you set VAR_LISTEN_ADDRESS to anything other than 0.0.0.0 or 127.0.0.1.

## Capabilities
Can drop all but CHOWN, SETPCAP, SETGID and SETUID.

## Differences from dweomer/stunnel
| dweomer/stunnel | This image |
| --- | --- |
| STUNNEL_SERVICE | VAR_SERVICE |
| STUNNEL_ACCEPT | VAR_LISTEN_ADDRESS (optional) and VAR_LISTEN_PORT (>=1024) |
| STUNNEL_CONNECT=host:port | VAR_HOST and VAR_PORT |
| STUNNEL_CLIENT | VAR_CLIENT |
| STUNNEL_DEBUG (default 7) | VAR_DEBUG (default 5) |
| STUNNEL_CAFILE | VAR_CA_FILE |
| STUNNEL_VERIFY_CHAIN | VAR_VERIFY_CHAIN |
| STUNNEL_KEY | VAR_KEY_FILE |
| STUNNEL_CRT | VAR_CERT_FILE |
| STUNNEL_DELAY | VAR_DELAY |
| STUNNEL_PROTOCOL | VAR_PROTOCOL |
| STUNNEL_VERIFY | removed (obsolete in stunnel), use VAR_VERIFY_CHAIN or VAR_VERIFY_PEER. The container refuses to start if VAR_VERIFY is set |

* TCP keepalive is enabled by default (VAR_KEEPALIVE).
* Runs as a non-privileged user, without `setuid`/`setgid` in the configuration.
* Logs to stderr instead of /var/log/stunnel/stunnel.log.
* The CA file and certificate are no longer added to the system trust store at startup.
* No envsubst/gettext. The configuration is generated by a shell script (`finalfs/start/stage3/100-stunnel`).
* A pid file is not used.

## Credits
Based on [dweomer/stunnel](https://github.com/dweomer/dockerfiles-stunnel) by Jacob Blain Christen (MIT License).
