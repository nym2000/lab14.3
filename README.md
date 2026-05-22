**Reflection**

**Q. CSRF and the state Parameter: In your own words, explain how an attacker could perform a Cross-Site Request Forgery (CSRF) attack on an OAuth flow. How does using the state parameter, as recommended, prevent this specific attack?**

Ans. When you are trying to use your Google credentials with another third-party application, you are essentially linking the two together. An attacker could initiate an attack by partially logging into their own Google account, send the victim that link, and upon clicking, the victim is logged into that app but authenticated with the attacker's credentials. Next time, the attacker can utilize their own Google credential to log into the victim's application. With a proper implementation of the state parameter. there is a secret handshake between the browser and Google's authorization services via a randomly generated value - when using the hacker's link, the random value will not match and therefore the login flow will be disrupted.


**Q. Redirect URI Attacks: The article mentions that validating a redirect_uri by simply checking the domain or allowing subdomains is a common mistake. Describe a hypothetical scenario where a “leaky” redirect_uri validation (e.g., one that allows any path on a valid domain) could be exploited to steal an authorization code.**

Ans. The full URL has to be validated by the authorization server to prevent Redirect URI attacks. Let's say an app uses http://test.com for its domain and the authorization server only checks for http://test.com in the redirect_uri=http://test.com/attackpage.html. The attackpage.html is a compromised page where the login information can be captured by an attacker, allowing them to exchange the secret key for an access token, allowing them to log in as the victim.


**Q. User Experience vs. Security: Adding a third-party login option like “Login with Google” is a significant user experience improvement. However, it also introduces complexity and new potential security risks. Based on the article and your own thoughts, describe one key trade-off a development team must consider when deciding to implement OAuth. (For example, think about the balance between convenience for the user and the responsibility of the application to protect user data).**

Ans. "Login with Google" makes it very convenient for users - they do not have to memorize another password and can simply utilize one set of credentials for multiple services. However, it is shifting some of the burden to the developers as multiple pieces of information has to be verified and processed before the user can be let into the service. Developers cannot merely rely on Google's security architecture for their application's security.
