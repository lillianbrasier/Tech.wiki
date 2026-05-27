The _dig_ command is a versatile DNS lookup tool that supports various query types (A, MX, NS, TXT, etc.) and detailed output.

### Common dig commands

* **dig domain.com:** Performs a default A ("Address" record like 192.168.1.2) record lookup for the domain.
* **dig domain.com A:** Retrieves the IPv4 address (A record) associated with the domain.
* **dig domain.com AAAA:** Retrieves the IPv6 address (AAAA record) associated with the domain.
* **dig domain.com MX:** Finds the mail servers (MX records) responsible for the domain.
* **dig domain.com NS:** Identifies the authoritative name servers for the domain.
* **dig domain.com TXT:** Retrieves any TXT records associated with the domain.
* **dig domain.com CNAME:** Retrieves the canonical name (CNAME) record for the domain.
* **dig domain.com SOA:** Retrieves the start of authority (SOA) record for the domain.
* **dig @1.1.1.1 domain.com:** Specifies a specific name server to query; in this case 1.1.1.1
* **dig +trace domain.com:** Shows the full path of DNS resolution.
* **dig -x 192.168.1.1:** Performs a reverse lookup on the IP address 192.168.1.1 to find the associated host name. You may need to specify a name server.
* **dig +short domain.com:** Provides a short, concise answer to the query.
* **dig +noall +answer domain.com:** Displays only the answer section of the query output.
* **dig domain.com ANY:** Retrieves all available DNS records for the domain (Note: Many DNS servers ignore ANY queries to reduce load and prevent abuse, as per RFC 8482).

### Breaking Down the Dig Command

<img width="866" height="580" alt="image" src="https://github.com/user-attachments/assets/5f67f6f5-9002-4e09-b06a-76676930fd15" />
<br><br>

### Header
  * **->>HEADER<<- opcode: QUERY, status: NOERROR, id: 12047:** This line indicates the type of query (QUERY), the successful status (NOERROR), and a unique identifier (12047) for this specific query.
  * **flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1:** This describes the flags in this DNS header.
    * **qr:** Query Response flag - indicates this is a response.
    * **rd:** Recursion Desired flag - means recursion was requested.
    * **ad:** Authentic Data flag - your DNS resolver has verified the DNSSEC signatures for the requested domain, confirming the returned records are authentic and haven't been tampered with.
* The remaining numbers indicate the number of entries in each section of the DNS response: 1 question, 1 answer, 0 authority records, and 1 additional record.

### opt pseudosection
* **; EDNS: version: 0, flags:; udp: 1232**: This line shows that your DNS query used EDNS (Extension Mechanisms for DNS), an update to the original DNS protocol that allows for larger payload sizes and features like DNSSEC.

### Question Section
* **;facebook.com.			IN	A:**  This line specifies the question: "What is the IPv4 address (A record) for facebook.com?"

### Answer Section
* **facebook.com.		8	IN	A	57.144.180.1:** This is the answer to the query. It indicates that the IP address associated with facebook.com is 57.144.180.1. The '8' represents the TTL (time-to-live), indicating how long the result can be cached before being refreshed.

### Footer
* **;; Query time: 3 msec** This shows the time it took for the query to be processed and the response to be received (3 milliseconds).
* **;; SERVER: 1.1.1.1#53(1.1.1.1) (UDP):** This identifies the DNS server that provided the answer and the protocol used (UDP).
* **;; WHEN: Tue May 26 22:08:07 EDT 2026** This is the timestamp of when the query was made.
* **;; MSG SIZE  rcvd: 57:** This indicates the size of the DNS message received (57 bytes).
