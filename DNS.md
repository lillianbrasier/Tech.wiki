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

Zones: An area of administrative control of a portion of the DNS namespace. For example, if we had a zone for example.com, inside the zone we're going to have a number of records.
* Records: Entries or rows in the database that provide data.
* Resource Record Set: There's multiple records with the same name but different values. Two records with the same label/name is considered a resource record set. 
* Nameserver record: delegates the zone to another group, creating a redirection to a subzone. If someone does a look up for a record inside this subzone, it will first go to the main zone before being redirected to the subzone. 
* Type: The type is usually 'IN'
* Record Type: A
* IP address: 9.9.9.9