Below the surface of the main domain (e.g., example.com) and its associated information, lies a potential network of subdomains. These subdomains are extensions of the main domain. They're usually created to organize and separate different sections or functionalities of a website. For instance, a company might use _blog.example.com_ for its blog, _shop.example.com_ for its online store, or _mail.example.com_ for its email services. 

### Subdomain Enumeration

Subdomain enumeration is a critical reconnaissance technique used to expand an attack surface, discover hidden assets, or identify forgotten development environments. From a DNS perspective, this process systematically maps the hierarchical structures branching off a primary domain. Subdomains are typically represented by A (or AAAA for IPv6) records, which map the subdomain name to its corresponding IP address. Additionally, CNAME records might be used to create aliases for subdomains, pointing them to other domains or subdomains. 

1. **Active Subdomain Enumeration**

   To preform active subdomain enumeration the user must directly interact with the target domain's DNS servers to uncover subdomains. A common method used is brute-force enumeration, where the user will systematically test a list of potential subdomain names against the target domain. Tools like dnsenum, ffuf, and gobuster can automate this process. 

2. **Passive Subdomain Enumeration**

   This relies on external sources of information to discover subdomains without directly querying the target's DNS servers.

    * **Certificate Transparency (CT) logs:** Public repositories of SSL/TLS certificates. Often includes a list of associated subdomains in their Subject Alternative Name (SAN) field.
    * **Search engines:** By using specialized search operators (e.g., site:), you can filter results to show only subdomains related to the target domain.