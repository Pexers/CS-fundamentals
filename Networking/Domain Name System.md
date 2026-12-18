<h1 align='center'>Domain Name System</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

The **Domain Name System (DNS)** is a hierarchical and distributed naming system that translates human-readable domain names, such as `www.example.com`, into IP addresses, such as `192.0.2.1`. It's often called the "phonebook of the Internet", because it lets users reach resources by name instead of by numeric address.

DNS follows a client-server model. Standard queries use **UDP** port **53**, while zone transfers and large responses use **TCP** port **53**.

## How DNS Works

DNS maps domain names to IP addresses through a globally distributed database of records. When a user enters a domain name in a browser, a DNS resolver finds the matching IP address by querying several DNS servers on behalf of the client.

Key components:

- **DNS Resolver**: A server that receives queries from clients and recursively resolves them by querying other DNS servers.
- **Root Name Server**: The top-level DNS server that directs queries to the appropriate TLD name server. There are 13 root server identities (`a.root-servers.net` to `m.root-servers.net`), each served by many machines around the world that share the same IP address (_anycast_).
- **TLD Name Server**: Manages domains under a specific top-level domain, such as `.com`, `.org`, or `.net`.
- **Authoritative Name Server**: Holds the actual DNS records for a domain and provides definitive answers.

## DNS Namespace Hierarchy

The DNS namespace is structured as an inverted tree, read from right to left:

```text
www.example.com.
│   │       │  │
│   │       │  └── Root domain (implied trailing dot)
│   │       └───── Top-Level Domain (TLD): .com
│   └───────────── Second-Level Domain: example
└───────────────── Subdomain/Host: www
```

- **Root Domain** (`.`): The highest level of the DNS hierarchy, managed by root name servers.
- **Top-Level Domain (TLD)**: Domains such as `.com`, `.org`, `.net`, and country-code TLDs like `.uk` or `.de`.
- **Second-Level Domain**: The domain name registered by an individual or organization, such as `example` in `example.com`.
- **Subdomain**: A subdivision of a domain, such as `www`, `mail`, or `api`.

## DNS Record Types

DNS records are entries stored on authoritative name servers that provide information about a domain. The most common types are:

### A Record

An **A record** maps a domain name to an IPv4 address.

```text
example.com.    IN    A    192.0.2.1
```

### AAAA Record

An **AAAA record** (quad-A record) maps a domain name to an IPv6 address.

```text
example.com.    IN    AAAA    2001:db8::1
```

### CNAME Record

A **CNAME record** (Canonical Name record) makes one domain name an alias of another, instead of pointing directly to an IP address.

```text
www.example.com.    IN    CNAME    example.com.
```

> [!IMPORTANT]
> A CNAME record cannot coexist with other records for the same name. For this reason, it can't be placed at the root of a domain (apex), which always has SOA and NS records. Use an **ALIAS** or **ANAME** record instead if your DNS provider supports it.

### MX Record

An **MX record** (Mail Exchange record) specifies the mail servers responsible for receiving email on behalf of a domain. MX records include a priority value, where lower numbers indicate higher priority.

```text
example.com.    IN    MX    10    mail.example.com.
example.com.    IN    MX    20    mail2.example.com.
```

### NS Record

An **NS record** (Name Server record) delegates a domain or subdomain to a set of authoritative name servers.

```text
example.com.    IN    NS    ns1.example.com.
example.com.    IN    NS    ns2.example.com.
```

### PTR Record

A **PTR record** (Pointer record) maps an IP address back to a domain name. It's used for reverse DNS lookups, often by mail servers to detect spam. The IPv4 address is written in reverse order under the special `in-addr.arpa` domain.

```text
1.2.0.192.in-addr.arpa.    IN    PTR    example.com.
```

### SOA Record

An **SOA record** (Start of Authority record) provides administrative information about a DNS zone, including the primary name server, the responsible administrator's email, and timing parameters for zone transfers and caching.

```text
example.com.    IN    SOA    ns1.example.com. admin.example.com. (
                        2024010101  ; Serial
                        3600        ; Refresh
                        1800        ; Retry
                        604800      ; Expire
                        86400       ; Negative caching TTL (how long "not found" answers are cached)
)
```

### TXT Record

A **TXT record** (Text record) stores arbitrary text for a domain. It's commonly used for domain verification, SPF (Sender Policy Framework), DKIM (DomainKeys Identified Mail), and DMARC policies.

```text
example.com.    IN    TXT    "v=spf1 include:_spf.example.com ~all"
```

### SRV Record

An **SRV record** (Service record) defines the hostname and port number for specific services, such as SIP or XMPP.

```text
_sip._tcp.example.com.    IN    SRV    10 5 5060 sipserver.example.com.
```

### CAA Record

A **CAA record** (Certification Authority Authorization record) specifies which certificate authorities are allowed to issue TLS certificates for a domain.

```text
example.com.    IN    CAA    0 issue "letsencrypt.org"
```

## DNS Resolution Process

When a client looks up the IP address of `www.example.com`:

1. **Client Query**: If the answer isn't in the browser cache, the OS cache or the `hosts` file, the client sends a query to its configured DNS resolver. The resolver is usually provided by the ISP or the local network, or is a public one, such as `1.1.1.1` or `8.8.8.8`.
2. **Resolver Cache**: The resolver checks its cache for a recent answer. If found, it returns the result immediately.
3. **Root Server Query**: If the answer is not cached, the resolver queries a root name server for the `.com` TLD name servers.
4. **TLD Server Query**: The resolver queries a `.com` TLD server for the authoritative name servers of `example.com`.
5. **Authoritative Server Query**: The resolver queries the authoritative name server for `example.com`, which returns the A record for `www.example.com`.
6. **Response to Client**: The resolver caches the result and returns the IP address to the client.

The client's query to the resolver is a **recursive query**, since the resolver does all the work. The resolver's queries to the root, TLD and authoritative servers are **iterative queries**, since each server only points to the next one.

## DNS Caching and TTL

DNS responses are cached at several levels to improve performance and reduce the load on authoritative servers:

- **Browser Cache**: Browsers cache DNS records for a short period.
- **Operating System Cache**: The OS maintains a local DNS cache.
- **Resolver Cache**: DNS resolvers cache responses based on the record's TTL value.

The **Time To Live (TTL)** is a value in seconds that tells caches how long a DNS record is valid. When the TTL expires, the record must be looked up again.

> [!TIP]
> Lower TTL values allow faster propagation of DNS changes but increase query load. Higher TTL values reduce query load but slow down propagation.

## DNSSEC

**DNSSEC** (Domain Name System Security Extensions) lets resolvers verify that DNS responses come from the legitimate authoritative server and weren't tampered with. It protects against attacks such as DNS spoofing and cache poisoning.

DNSSEC uses [digital signatures](../Security/Cryptography.md#digital-signatures), but it doesn't encrypt DNS traffic. Protocols such as DNS over TLS (DoT, TCP port 853) and DNS over HTTPS (DoH, port 443) do.

## Common DNS Tools

```sh
# Query a specific record type (flexible DNS lookup utility)
$ dig www.example.com A

# Follow the resolution from the root servers down to the authoritative server
$ dig +trace www.example.com

# Simple DNS lookup
$ nslookup www.example.com
$ host www.example.com

# Get domain registration information
$ whois example.com
```
