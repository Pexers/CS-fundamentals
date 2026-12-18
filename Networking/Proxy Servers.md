<h1 align='center'>Proxy Servers</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

A proxy server is an intermediary server that forwards requests and responses between clients and servers.

## Forward Proxy Vs Reverse Proxy

A **forward proxy**, often just called a proxy, proxy server or web proxy, sits in front of a group of client machines. When those clients make requests to the Internet, the proxy intercepts them and talks to the web servers on their behalf, like a middleman. It's used to:
- **Protect identity online**: websites only see the proxy's IP address, not the client's. This makes it harder to trace users, such as journalists or political dissidents, back to their activity.
- **Bypass browsing restrictions**: some governments, schools and companies use firewalls to limit which sites users can access. Users can get around these restrictions by connecting to a proxy instead of directly to the sites.
- **Block access to certain content**: organizations can also use proxies to filter content. For example, a school network might route all traffic through a proxy that refuses to forward requests to social media sites.

A **reverse proxy** sits in front of web servers and forwards client (e.g., web browser) requests to them. It's used to improve security, performance and reliability:
- **Load balancing**: a single origin server may not handle all the traffic of a popular website. A reverse proxy can spread the incoming traffic across a pool of servers, so that none of them gets overloaded (see [Load Balancing Algorithms](#load-balancing-algorithms)). If a server fails, the others take over its traffic.
- **Protection from attacks**: the website never needs to reveal the IP address of its origin servers. This makes targeted attacks, such as DDoS, much harder, since attackers can only target the reverse proxy, which usually has tighter security and more resources.
- **Global Server Load Balancing (GSLB)**: the website is distributed across servers around the world, and clients are sent to the closest one. This reduces the distance that requests and responses travel, and therefore load times.
- **Caching**: a reverse proxy can cache responses. For example, a user in Paris visiting a website hosted in Los Angeles might connect to a reverse proxy in Paris, which fetches the content from L.A. and caches it. Other users in Paris then get the cached copy, which is much faster. A **Content Delivery Network (CDN)** is a worldwide network of such caching reverse proxies.
- **TLS termination**: encrypting and decrypting TLS traffic is computationally expensive. A reverse proxy can decrypt incoming requests and encrypt outgoing responses, freeing up resources on the origin servers.

<p align="center">
  <img alt="Reverse proxy diagram" src="https://user-images.githubusercontent.com/47757441/226172537-9465e191-ac6a-4ba0-a3cb-b85986527234.jpg" width="570">
</p>

### Why is it called a 'reverse' proxy?

A forward proxy acts **on behalf of clients**, while a reverse proxy acts **on behalf of servers**. The first protects the clients, the second protects the servers.

## Load Balancing Algorithms

A load balancer, such as a reverse proxy, uses an algorithm to pick which server handles each request:

| Algorithm         | How it picks a server                                                                 | Best for                                                       |
| ----------------- | ------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| Round robin       | Each server in turn. _Weighted_ round robin sends more requests to stronger servers.  | Servers of similar capacity and requests of similar cost.      |
| Least connections | The server with the fewest active connections.                                         | Requests that take very different times, or long-lived connections. |
| IP hash           | A hash of the client's IP address, so the same client always reaches the same server. | Keeping a client on the same server (_sticky sessions_).       |

Load balancers also run _health checks_ and stop sending traffic to servers that fail them. For layer 4 and layer 7 load balancers, see [Cloud Networking](../Infrastructure/Cloud%20Computing/Cloud%20Networking.md#load-balancers).

## Forward Proxy Vs VPN

Both a forward proxy and a [VPN](./Area%20Networks.md) hide your IP address. However:
- A proxy usually handles the traffic of a single application, such as a browser, and doesn't encrypt it by itself.
- A VPN works at the operating system level, so it handles all the device's traffic, and encrypts it between the device and the VPN server.

If you already use a VPN, also connecting through a proxy is usually unnecessary.

## NGINX

NGINX is a popular web server, commonly used as a reverse proxy and load balancer.

The [nginx-reverse-proxy-ssl.conf](./templates/nginx-reverse-proxy-ssl.conf) template configures a reverse proxy with HTTP to HTTPS redirection, Let's Encrypt certificates, TLS hardening and WebSocket support. Placeholders such as `{{ tool }}` and `{{ server_full_domain }}` use Jinja2 syntax, so tools like Ansible can render the file.

NGINX uses round robin by default. Adding `least_conn;` or `ip_hash;` to an `upstream` block switches the algorithm.

### NGINX cheatsheet

```sh
# Test the configuration and reload it if valid
$ nginx -t && nginx -s reload
```
