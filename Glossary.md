# Glossary

| Word | Meaning |
|---|---|
| **Token** | The code a buyer receives for one certificate order. Pasting it into AutoInstall SSL is all the customer has to do. TheSSLStore tokens have 54 characters, GoGetSSL tokens 64. |
| **Order** | The purchase behind a token. An order runs for a period (for example one year) and can produce several certificates in that time. |
| **Certificate** | The file that makes a website answer over https. A certificate has its own, shorter life inside the order. |
| **Certificate authority (CA)** | The company that issues the certificate: DigiCert, Sectigo and their brands. |
| **Validation (DCV)** | The proof that the person ordering controls the domain. Done with a file on the website, a DNS record or an approval e-mail. |
| **DV, OV, EV** | How much the certificate authority checks: the domain only (DV), also the organisation (OV), or the organisation in more depth (EV). |
| **Wildcard** | A certificate for every subdomain of a domain (`*.example.com`). Always validated with a DNS record. |
| **Multi-domain, extra names (SAN)** | A certificate that covers more than one name. |
| **Private key** | The secret half of a certificate. The plugin creates it on the server and keeps it in the customer's home folder. |
| **Reissue (replace)** | A new certificate for the same order, for example with a new key or other names. |
| **Renewal** | A new order for the next period. The customer buys it and adds the new token. |
| **Website** | In this plugin: a DirectAdmin domain, subdomain or domain pointer that can hold a certificate. |
| **Server certificate** | The certificate of the server's host name: the DirectAdmin panel on port 2222, and the mail and FTP servers. |
| **ACME subscription** | A subscription that lets DirectAdmin get and renew certificates automatically from a certificate authority, with an account key (EAB) instead of a token per certificate. |
| **EAB** | External Account Binding: the key ID and HMAC key that tie an ACME account to a subscription. |
| **Partner Code, API key** | The API credentials of a TheSSLStore reseller account. The server needs them for TheSSLStore tokens. |
| **Test mode** | Tokens are checked against the test environment. Certificates issued there are not trusted by browsers. |
| **Background job** | The plugin's scheduled task. It runs every five minutes and carries orders on. |
| **Skip list** | DirectAdmin's list of websites its own automatic certificates (Let's Encrypt) leave alone. The plugin puts its websites there. |
