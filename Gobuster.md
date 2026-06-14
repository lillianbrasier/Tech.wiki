# Filtering options

* **-s:** Include only responses with the specified status codes (comma-separated).
    * **Example:** You're looking for redirects, so you filter for codes 301,302,307
* **-b:** Exclude responses with the specified status codes (comma-separated).
    * **Example:** The server returns many 404 errors. Exclude them with -b 404
* **--exclude-length**: Exclude responses with specific content lengths (comma-separated, supports ranges).
    * **Example:** You're not interested in 0-byte or 404-byte responses, so use --exclude-length 0,404


# Fuzzing

### Fuzzing vhosts

Gobuster takes each word from the wordlist, appends the base domain to it, and then sends an HTTP request to the target URL with that modified Host header. By analyzing the server's responses (e.g., status codes, response size), Gobuster can identify valid vhosts that might not be publicly advertised or documented.

<img width="805" height="97" alt="image" src="https://github.com/user-attachments/assets/784c2f27-66a2-49b5-9923-5d4f475c4f1d" />

* **gobuster vhost:** This flag activates Gobuster's vhost fuzzing mode, instructing it to focus on discovering virtual hosts rather than directories or files.
* **-u http://inlanefreight.htb:81:** This specifies the base URL of the target server. Gobuster will use this URL as the foundation for constructing requests with different vhost names. In this example, the target server is located at inlanefreight.htb and listens on port 81.
* **-w /usr/share/seclists/Discovery/Web-Content/common.txt:** This points to the wordlist file that Gobuster will use to generate potential vhost names. The common.txt wordlist from SecLists contains a collection of commonly used vhost names and subdomains.
* **--append-domain:** This crucial flag instructs Gobuster to append the base domain (inlanefreight.htb) to each word in the wordlist. This ensures that the Host header in each request includes a complete domain name (e.g., admin.inlanefreight.htb), which is essential for vhost discovery.

### Subdomain Fuzzing

Gobuster excels at subdomain enumeration, a crucial step in mapping the attack surface of a target domain. By systematically testing variations of potential subdomain names, Gobuster can uncover hidden or forgotten subdomains that might host valuable information or vulnerabilities.

<img width="782" height="82" alt="image" src="https://github.com/user-attachments/assets/d914f5b7-be32-4f4d-93e7-c301a7ced769" />

* **gobuster dns:** Activates Gobuster's DNS fuzzing mode, directing it to focus on discovering subdomains.
* **-d inlanefreight.com:** Specifies the target domain (e.g., inlanefreight.com) for which you want to discover subdomains.4
* **-w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt:** This points to the wordlist file that Gobuster will use to generate potential subdomain names. In this example, we're using a wordlist containing the top 5000 most common subdomains.
