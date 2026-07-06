

### Stored XSS

Stored XSS or Persistent XSS is when an injected XSS payload gets stored in the back-end database and retrieved upon visiting the page. This means that the XSS attack is persistent and may affect any user that visits the page.

### Reflected XSS

Reflected XSS vulnerabilities occur when our input reaches the back-end server and gets returned to us without being filtered or sanitized. There are many cases in which our entire input might get returned to us, like error messages or confirmation messages. In these cases, we may attempt using XSS payloads to see whether they execute. However, as these are usually temporary messages, once we move from the page, they would not execute again, and hence they are Non-Persistent.

### DOM XSS

DOM XSS is completely processed on the client-side through JavaScript. DOM XSS occurs when JavaScript is used to change the page source through the Document Object Model (DOM).

**Source & Sink**
1. **The Source:** is the JavaScript object that takes the user input, and it can be any input parameter like a URL parameter or an input field
2. **The Sink:** is the function that writes the user input to a DOM Object on the page. If the Sink function does not properly sanitize the user input, it would be vulnerable to an XSS attack.