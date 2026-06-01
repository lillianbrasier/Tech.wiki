One of the cornerstones of this trust in the sprawling mass of the internet is the Secure Sockets Layer/Transport Layer Security (SSL/TLS) protocol, which encrypts communication between your browser and a website. At the heart of SSL/TLS lies the digital certificate, a small file that verifies a website's identity and allows for secure, encrypted communication.


* **Certificate Transparency (CT):** Logs that are public, append-only ledgers that record the issuance of SSL/TLS certificates. Whenever a Certificate Authority (CA) issues a new certificate, it must submit it to multiple CT logs. Independent organisations maintain these logs and are open for anyone to inspect. Think of CT logs as a global registry of certificates. They provide a transparent and verifiable record of every SSL/TLS certificate issued for a website. 

### **How Certificate Transparency Logs Work**

1. **Certificate Issuance:** When a website owner requests an SSL/TLS certificate from a Certificate Authority (CA), the CA performs due diligence to verify the owner's identity and domain ownership. Once verified, the CA issues a pre-certificate, a preliminary certificate version.
2. **Log Submission:** The CA then submits this pre-certificate to multiple CT logs. Each log is operated by a different organisation, ensuring redundancy and decentralisation. The logs are essentially append-only, meaning that once a certificate is added, it cannot be modified or deleted, ensuring the integrity of the historical record.
3. **Signed Certificate Timestamp (SCT):** Upon receiving the pre-certificate, each CT log generates a Signed Certificate Timestamp (SCT). This SCT is a cryptographic proof that the certificate was submitted to the log at a specific time. The SCT is then included in the final certificate issued to the website owner.
4. **Browser Verification:** When a user's browser connects to a website, it checks the certificate's SCTs. These SCTs are verified against the public CT logs to confirm that the certificate was issued and logged correctly. If the SCTs are valid, the browser establishes a secure connection; if not, it may display a warning to the user.
5. **Monitoring and Auditing:** CT logs are continuously monitored by various entities, including security researchers, website owners, and browser vendors. These monitors look for anomalies or suspicious certificates, such as those issued for domains they don't own or certificates violating industry standards. If any issues are found, they can be reported to the relevant CA for investigation and potential revocation of the certificate.

### **The Merkle Tree Structure**

Let's visualise this with a hypothetical Merkle tree for inlanefreight.com:

<img width="1031" height="675" alt="image" src="https://github.com/user-attachments/assets/c5d740f1-7aab-4d46-8062-a193e53cd735" />

* **Root Hash:** The topmost node, a single hash representing the entire log's state.
* **Hash 1 & Hash 2:** Intermediate nodes, each a hash of two child nodes (either certificates or other hashes).
* **Cert 1 - Cert 4:** Leaf nodes representing individual SSL/TLS certificates for different subdomains of inlanefreight.com.

To verify Cert 2 (blog.inlanefreight.com), you would need: 

1. **Cert 2's hash:** This directly verifies the certificate itself.
2. **Hash 1:** Verifies that Cert 2's hash is correctly paired with Cert 1's hash.
3. **Root Hash:** Confirms that Hash 1 is a valid part of the overall log structure.

### **Searching CT Logs**

* [Censys](https://search.censys.io/): Powerful search engine for internet-connected devices, advanced filtering by domain, IP, certificate attributes.



