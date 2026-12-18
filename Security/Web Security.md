<h1 align='center'>Web Security</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

## HTTPS

HTTPS is HTTP encrypted with **Transport Layer Security (TLS)**, formerly known as Secure Sockets Layer (SSL). During the TLS handshake, the server proves its identity with a certificate and its private key, and both sides agree on a shared secret key. The rest of the communication is then encrypted with that key (see [Cryptography](./Cryptography.md#asymmetric-encryption)).

### Certbot cheatsheet

```sh
# List certificates
$ certbot certificates

# Obtain a new certificate via the HTTP-01 challenge, using the nginx plugin
$ certbot certonly --nginx --non-interactive --keep-until-expiring --agree-tos --no-eff-email --email EMAIL --domain DOMAIN_1 --domain DOMAIN_2

# Obtain a new certificate via the DNS-01 challenge (required for wildcard certificates)
# Manual certificates can't be renewed automatically, unless an authentication hook script is set with --manual-auth-hook
$ certbot certonly --manual --preferred-challenges dns --keep-until-expiring --agree-tos --no-eff-email --email EMAIL --domain DOMAIN_1

# Test the automatic renewal of all certificates
$ certbot renew --dry-run

# Delete certificate from system
$ certbot delete --cert-name DOMAIN
```

## CORS

Browsers apply the **same-origin policy**: a web page's scripts can't read responses from a different origin (scheme, domain and port). **Cross-Origin Resource Sharing (CORS)** lets a server relax this policy by listing the origins it allows in the `Access-Control-Allow-Origin` response header. For requests other than simple ones (e.g., `PUT` requests or requests with custom headers), the browser first sends an `OPTIONS` _preflight_ request to check if the server allows them (see [HTTP](../Networking/Network%20Protocols.md#http)).

```http
Access-Control-Allow-Origin: https://app.example.com
```

> [!IMPORTANT]
> CORS is enforced by browsers. It doesn't stop other clients, such as `curl`, from calling the server.

## CSP

**Content Security Policy (CSP)** is a response header that tells the browser which sources it may load scripts, styles, images and other resources from. It's a strong defense against [XSS](./Cyber%20Attacks.md#4-web-application-attacks), since the browser blocks inline scripts and scripts from unlisted domains.

```http
Content-Security-Policy: default-src 'self'; script-src 'self' https://cdn.example.com; frame-ancestors 'none'
```

## Sub-domain discovery

Attackers can find a domain's subdomains in several ways:
1. **Active enumeration**: brute forcing common subdomain names through DNS queries, or crawling websites for links.
2. **Public certificate data**: every publicly trusted certificate is recorded in public Certificate Transparency (CT) logs, so any subdomain with its own certificate is listed there. Services such as [crt.sh](https://crt.sh/) (free) and [Censys](https://censys.com/) index these logs and make them searchable.
    - To avoid exposing every subdomain in CT logs, use a single wildcard certificate (`*.example.com`), for example on a load balancer or reverse proxy in front of the services. This doesn't hide subdomains from the other methods, and a leaked wildcard key compromises every subdomain.
3. **Passive DNS (pDNS)**: databases of historical DNS resolutions, collected from DNS resolvers, sensors and network traffic. They reveal subdomains without scanning or probing the target.
