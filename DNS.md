DNS (Domain Name System) is the equivalent of a GPS used for our computers. DNS works by translating easily understood domain names like www.example.com, into IP addresses which act as precise numerical coordinates. Where a GPS translates destination locations unto latitude and longitude for navigation, DNS does the same with human-readable domain names into numerical IP addresses to allow computers the ability to communicate with each other. 

### **How does DNS work?**
1. **Your Computer Asks for Directions (DNS Query):** The first thing a computer will do after you enter a domain name is check its memory (cache), to see if it has the IP address for the typed domain name stored from a previous visit. 
2. **The DNS Resolver Checks its Map (Recursive Lookup):** The Resolver first checks its own cache to see if the requested domain name's IP address is already stored there. If not, a journey through the DNS hierarchy begins. The Resolver asks the root name server, which acts as a librarian for internet.
3. **Root Name Server Points the Way:** The root server isn't aware of the exact address, but knows the Top-Level Domain (TLD) name server does, which is responsible for the ending of a domain (e.g, .com, .org). So in all, the root name server points the Resolver in the right direction.
4. **TLD Name Server Narrows It Down:** The TLD name server acts as a regional map, knowing exactly which authoritative name server is responsible for the specific domain you're looking for (e.g., example.com) and sends the resolver there.
5. **Authoritative Name Server Delivers the Address:** The authoritative name server is the final stop. It's like the street address of the website you want, holding the correct IP address and sending it back to the resolver.
6. **The DNS Resolver Returns the Information:** the resolver receives the IP address from the authoritative name server before sending it back to the computer. The IP address is then cached to the resolvers memory for a while. 
7. **Your Computer Connects:** With the received IP address, your computer can connect directly to the web server hosting the website, and you can start browsing.

### What is a host file?
The host file is a text file that can be used to map hostnames to IP addresses. This method bypasses the DNS process, allowing a manual method of domain name resolution. The hosts file is located in _C:\Windows\System32\drivers\etc\hosts_ on Windows and in _/etc/hosts_ on Linux and MacOS. 

### What are DNS Zones?

**Zones:** An area of administrative control of a portion of the DNS namespace. For example, if we had a zone for example.com, inside the zone we're going to have a number of records.

An example of a zone for example.com:

<img width="613" height="468" alt="image" src="https://github.com/user-attachments/assets/676d3ef0-0cc2-4f87-acfc-2212d8f1e933" />
<br><br>

**Records:** Entries or rows in the database that provide data. Is also referred to as a text-based instruction within a zone file that dictates how domain requests are handled.

**Fields:** The fields inside a record consist of a Name, TTL, Class, Type, and RDATA.
* **Name (Owner):** The specific host or fully qualified domain name (FQDN) the record belongs to (e.g., www or @ for the root apex.)
* **TTL (Time-To-Live):** The duration (in seconds) that a DNS resolver or server is allowed to cache the record before fetching an updated version.
* **Class:** The second part of a record. There are a number of classes defined but the only one ever really used is IN which stands for internet. 
* **Type:** Dictates the format and purpose of the data inside a DNS zone. It tells servers how to interpret the record—whether it points to an IP address, routes email, or provides security.
  * **A (Address):** Maps a hostname to an IPv4 address (e.g., pointing example.com to 93.184.216.34).
  * **AAAA (Quad-A):** Maps a hostname to an IPv6 address.
  * **CNAME (Canonical Name):** Points an alias name to the true (canonical) hostname, instead of an IP address.
  * **MX (Mail Exchange):** Directs email to the mail servers responsible for accepting messages on behalf of your domain.
* **Value:** The destination or specific piece of information a record points to within a zone. The value can be an IP address, a domain name, or a plain text string.

**Resource Record Set:** A name used to describe when there are multiple records with the same name but each hold different values. 

**Nameserver record:** Delegates the zone to another group, creating a redirection to a subzone. If someone does a lookup for a record that is held inside this subzone, it will first go to the main zone before being redirected to the subzone. 

### DNS terms by Hack the Box

DNS Concepts:

<img width="1018" height="713" alt="image" src="https://github.com/user-attachments/assets/079caf5f-dadf-4a14-ba49-fd7e859410a5" />
<br><br>

DNS Records:

<img width="683" height="756" alt="image" src="https://github.com/user-attachments/assets/fed22c4c-37cb-4131-ba60-927decb61f2b" />

