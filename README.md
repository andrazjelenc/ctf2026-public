# Xmas Cybersecurity CTF 2026
The competition ran from 1. December to 25. December 2026 and was hosted at ctf.andrazjelenc.com.

The platform was hosted on AWS, with a focus on using managed services wherever possible to minimize infrastructure maintenance, reduce the attack surface and offload operational responsibilities to AWS.

The frontend was initially planned as a static website hosted on Amazon S3 and distributed through CloudFront. However, CloudFront was not available on my AWS Free Tier account, so the approach was changed to an Amazon ECS service running an Nginx container, which served the frontend application. The backend REST API was implemented using Amazon API Gateway and two Python AWS Lambda functions. The functions used Amazon DynamoDB tables to store application state and competition data. Identity and access management was handled by Amazon Cognito, offloading user authentication and identity management to AWS rather than implementing these components independently.

Overall, the architecture aimed to keep the application relatively simple and serverless where possible, relying on managed AWS services for authentication, API handling, compute and data storage.


### Key statistics
- 73 total participants
- 17 participants completed all ten challenges (23.3%)
- Participants solved an average of 5.27 challenges
- 40 participants solved at least five challenges

### Observations

The competition started with accessible challenges that allowed most participants to get involved quickly. Difficulty increased as participants progressed, with Certificate Transparency (C6), Git history (C7) and RSA factorization (C9) proving to be among the least frequently solved challenges.

Interestingly, the final reverse-engineering challenge had a higher completion rate than several intermediate challenges, probably due to heavy usage of AI.

Overall, the results showed good engagement, with more than half of participants solving at least five challenges and almost one in four completing the entire challenge set.


### Challenge completion rates

| Challenge | Participants | Completion rate |
|---|---:|---:|
| C1 – Hidden in Plain Sight | 65 | 89.0% |
| C2 – Reindeer Path | 53 | 72.6% |
| C3 – Upstream Secrets | 45 | 61.6% |
| C4 – DNS Secrets | 32 | 43.8% |
| C5 – Hidden Directory | 49 | 67.1% |
| C6 – Certificate Transparency | 22 | 30.1% |
| C7 – Git History | 22 | 30.1% |
| C8 – Network Traffic Analysis | 35 | 47.9% |
| C9 – RSA Factorization | 21 | 28.8% |
| C10 – Vault | 41 | 56.2% |



# Challenge Solutions

The competition consisted of 10 challenges covering web security, DNS, OSINT, network traffic analysis, Git, reverse engineering and cryptography. Each challenge introduced a different technique or concept, with difficulty gradually increasing throughout the competition.

### C1 – Hidden in Plain Sight

**Points:** 10

The first challenge introduced participants to basic web inspection techniques. The flag was hidden directly in the HTML source code of the landing page.

**Solution:** Inspect the page source using browser developer tools or by requesting the HTML directly. The flag could be found in the HTML markup.

### C2 – Reindeer Path

**Points:** 10

The landing page loaded an additional JavaScript file containing a dummy function called `constructRaindeerPath`. The function was disguised as ordinary application logic but actually reconstructed the flag from an array of ASCII values.

**Solution:** Inspect the JavaScript files loaded by the landing page, locate the function and decode the ASCII values to recover the flag.

### C3 – Upstream Secrets

**Points:** 10

Not all information returned by a web server is visible in the rendered page. This challenge focused on HTTP response headers and the information they can expose.

The flag was Base64-encoded in the `X-Upstream-Trace` HTTP response header returned by the landing page.

**Solution:** Inspect the HTTP response headers using browser developer tools or a command-line tool such as `curl`. Extract and Base64-decode the header value.

### C4 – DNS Secrets

**Points:** 20

This challenge introduced participants to DNS record enumeration and the possibility of storing information in DNS records other than the commonly used A and AAAA records.

The flag was stored in a TXT DNS record associated with competition domain `ctf.andrazjelenc.com`.

**Solution:** Query the domain's TXT records using `dig` or another DNS lookup utility.

### C5 – Hidden Directory

**Points:** 20

Web servers often expose information about their directory structure through files intended for search engine crawlers. This challenge demonstrated how such information can unintentionally reveal hidden resources.

The `robots.txt` file disclosed the location of a hidden directory containing a text file with the flag.

**Solution:** Retrieve and inspect `/robots.txt`, identify the disclosed directory and access the text file.

### C6 – Certificate Transparency

**Points:** 30

Certificate Transparency logs provide a publicly accessible record of SSL/TLS certificates issued for domains. These records can unintentionally disclose subdomains that are not linked or advertised anywhere on the website.

The challenge involved discovering `h1dd3n.ctf.andrazjelenc.com` through Certificate Transparency logs. An SSL certificate had been issued for this otherwise undisclosed subdomain. Its DNS TXT record contained the flag.

**Solution:** Search Certificate Transparency logs for certificates associated with the main domain using pages like https://platform.censys.io. Identify the hidden subdomain and query its DNS TXT records.

### C7 – Git History

**Points:** 30

Information removed from a Git repository may still be recoverable through its commit history. This challenge combined OSINT techniques with basic Git knowledge.

The flag was hidden in the Git history of the public repo https://github.com/andrazjelenc/santa-secrets.

**Solution:** Find Github repository, review previous commits and deleted content reveals the flag.


### C8 – Network Traffic Analysis

**Points:** 40

A hidden directory found in previous challenge C5 contained a PCAP network capture file. Its filename hinted that some information was leaking through network traffic.

The flag was encoded as ASCII values corresponding to the last octet of the destination IP addresses in ICMP Echo Request (ping) packets.

**Solution:** Open the PCAP file using Wireshark or analyze it with `tshark`. Filter ICMP Echo Requests, extract the destination IP addresses, take their last octets and convert the resulting numbers from ASCII to text. This can also be beautifully achieved using Python script.

### C9 – RSA Factorization

**Points:** 50

The same Git repository used in C7 contained an RSA public key. Its description suggested that the key was secure because of the prime numbers used to generate it.

However, the two prime factors, \(p\) and \(q\), were too close to each other. This made the RSA modulus vulnerable to Fermat's factorization method.

**Solution:** Apply Fermat's factorization to recover the two prime factors of the RSA modulus. Once \(p\) and \(q\) are known, calculate the private exponent and use the reconstructed private key to decrypt the message.

This challenge demonstrated why RSA security depends not only on key size but also on the proper generation of its prime factors.

### C10 – Vault

**Points:** 50

The final challenge involved a Vault application hidden inside a directory found in previous challenge C5. Solving it required analyzing and modifying a compiled binary.

The application used a Linear Congruential Generator (LCG) as part of its encryption process. It also contained an artificial delay that made brute-force attempts unnecessarily slow.

**Solution:**

1. Download application from hidden directory.
2. Decompile or disassemble the binary using a tool such as Ghidra.
3. Analyze the application logic and identify the artificial delay caused by a `sleep` call.
4. Patch the binary to remove the delay.
5. Write a brute-force wrapper that tries all possible PIN combinations.
6. Recover the flag once the correct PIN is found.

Knowing the expected flag format made it possible to automate the search.

An alternative approach could involve analyzing the Linear Congruential Generator and determining whether its internal state or parameters could be recovered mathematically, potentially avoiding exhaustive PIN enumeration.
