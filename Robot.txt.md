Imagine you're a guest at a grand house party. While you're free to mingle and explore, there might be certain rooms marked "Private" that you're expected to avoid. This is akin to how robots.txt functions in the world of web crawling.


### **What is robots.txt?**
* **robots.txt:** A simple text file placed in the root directory of a website (e.g., www.example.com/robots.txt). This file contains instructions in the form of "directives" that tell bots which parts of the website they can and cannot crawl.
* **Robots Exclusion Standard:** Guidelines for how web crawlers should behave when visiting a website.

**For example, a directive might look like this:**

<img width="151" height="67" alt="image" src="https://github.com/user-attachments/assets/c2300890-520c-4e53-9ab4-32cb861339bc" />

This directive tells all user-agents (* is a wildcard) that they are not allowed to access any URLs that start with /private/. 

### **The robots.txt Structure**
* **User-agent:** This line specifies which crawler or bot the following rules apply to. A wildcard (*) indicates that the rules apply to all bots. Specific user agents can also be targeted, such as "Googlebot" (Google's crawler) or "Bingbot" (Microsoft's crawler).
* **Directives**: These lines provide specific instructions to the identified user-agent.

