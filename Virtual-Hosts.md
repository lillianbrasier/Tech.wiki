Once the DNS directs traffic to the correct server, the web server configuration becomes crucial in determining how the incoming requests are handled. Web servers like Apache, Nginx, or IIS are designed to host multiple websites or applications on a single server. They achieve this through virtual hosting, which allows them to differentiate between domains, subdomains, or even separate websites with distinct content.

### **How Virtual Hosts Work: Understanding VHosts and Subdomains**
At the core of virtual hosting is the ability of web servers to distinguish between multiple websites or applications sharing the same IP address. This is achieved by leveraging the HTTP Host header, a piece of information included in every HTTP request sent by a web browser.

The key difference between VHosts and subdomains is their relationship to the Domain Name System (DNS) and the web server's configuration.

* **Subdomains:** These are extensions of a main domain name (e.g., blog.example.com is a subdomain of example.com). Subdomains typically have their own DNS records, pointing to either the same IP address as the main domain or a different one. They can be used to organise different sections or services of a website.
* **Virtual Hosts (VHosts):** Virtual hosts are configurations within a web server that allow multiple websites or applications to be hosted on a single server. They can be associated with top-level domains (e.g., example.com) or subdomains (e.g., dev.example.com). Each virtual host can have its own separate configuration, enabling precise control over how requests are handled.

### **Server VHost Lookup**

<img width="1021" height="577" alt="image" src="https://github.com/user-attachments/assets/80c3a5f9-fd41-47de-af77-61ab78983322" />

* **Browser Requests a Website:** When you enter a domain name (e.g., www.inlanefreight.com) into your browser, it initiates an HTTP request to the web server associated with that domain's IP address.
* **Host Header Reveals the Domain:** The browser includes the domain name in the request's Host header, which acts as a label to inform the web server which website is being requested.
* **Web Server Determines the Virtual Host:** The web server receives the request, examines the Host header, and consults its virtual host configuration to find a matching entry for the requested domain name.
* **Serving the Right Content:** Upon identifying the correct virtual host configuration, the web server retrieves the corresponding files and resources associated with that website from its document root and sends them back to the browser as the HTTP response.

### **Types of Virtual Hosting**

* **Name-Based Virtual Hosting:** This method relies solely on the HTTP Host header to distinguish between websites. It is the most common and flexible method, as it doesn't require multiple IP addresses. It’s cost-effective, easy to set up, and supports most modern web servers. However, it requires the web server to support name-based virtual hosting and can have limitations with certain protocols like SSL/TLS.
* **IP-Based Virtual Hosting:** This type of hosting assigns a unique IP address to each website hosted on the server. The server determines which website to serve based on the IP address to which the request was sent. It doesn't rely on the Host header, can be used with any protocol, and offers better isolation between websites. Still, it requires multiple IP addresses, which can be expensive and less scalable.
* **Port-Based Virtual Hosting:** Different websites are associated with different ports on the same IP address. For example, one website might be accessible on port 80, while another is on port 8080. Port-based virtual hosting can be used when IP addresses are limited, but it’s not as common or user-friendly as name-based virtual hosting and might require users to specify the port number in the URL.

### **Brute Forcing Host Headers**
* **Target Identification:** First, identify the target web server's IP address. This can be done through DNS lookups or other reconnaissance techniques.
* **Wordlist Preparation:** Prepare a wordlist containing potential virtual host names. You can use a pre-compiled wordlist, such as SecLists, or create a custom one based on your target's industry, naming conventions, or other relevant information.

**The gobuster command to bruteforce vhosts generally looks like this:**

<img width="997" height="85" alt="image" src="https://github.com/user-attachments/assets/cfb88703-04e6-4cd4-b3d2-cacfb1ead4e8" />

* **-u flag:** Specifies the target URL (replace <target_IP_address> with the actual IP).
* **-w flag:** Specifies the wordlist file (replace <wordlist_file> with the path to your wordlist).
* **--append-domain flag:** Appends the base domain to each word in the wordlist.

**There are a couple of other arguments that are worth knowing:**
* **-t flag:** Increases the number of threads for faster scanning.
* **-k flag:** Ignores SSL/TLS certificate errors.
* **-o flag:** Saves the output to a file for later analysis.





