## What is OAuth?
![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQNPmoiNkq4hSPukHOVaYO_fPTPXh_vEwfnHU4f77O5wltJ4dbFtXvIIl5RvZr4q3XwMi4&usqp=CAU)

* What is OAuth?  
"OAuth is an open-standard authorization protocol or framework that describes how unrelated servers and services can safely allow authenticated access to their assets without actually sharing the initial, related, single logon credential." 

***
   
* Give an example of what using OAuth would look like.  
A user types in a URL and goes to a login page. On this login page they are given more options to authenticate/login than just providing their username and password, examples of other authentication options would include Google and Facebook sites.  

***

* How does OAuth work? What are the steps that it takes to authenticate the user?
An end user goes to a URL (must be HTTPS), is logged into a another site or service and then initiates a transaction that need to access another site or service---Taken from the reading are the 12-steps that occur with OAuth: 
1. The first website connects to the second website on behalf of the user, using OAuth, providing the user’s verified identity.
2. The second site generates a one-time token and a one-time secret unique to the transaction and parties involved.
3. The first site gives this token and secret to the initiating user’s client software.
4. The client’s software presents the request token and secret to their authorization provider (which may or may not be the second site).
5. If not already authenticated to the authorization provider, the client may be asked to authenticate. After authentication, the client is asked to approve the authorization transaction to the second website.
6. The user approves (or their software silently approves) a particular transaction type at the first website.
7. The user is given an approved access token (notice it’s no longer a request token).
8. The user gives the approved access token to the first website.
9. The first website gives the access token to the second website as proof of authentication on behalf of the user.
10. The second website lets the first website access their site on behalf of the user.
11. The user sees a successfully completed transaction occurring.
12. OAuth is not the first authentication/authorization system to work this way on behalf of the end-user. In fact, many authentication systems, notably Kerberos, work similarly. What is special about OAuth is its ability to work across the web and its wide adoption. It succeeded with adoption rates where previous attempts failed (for various reasons).  

***

* What is OpenID?  
OAuth is for AUTHORIZATION (For machines logging on to machines on behalf of humans). 
OpenID is for AUTHENTICATION (For humans logging on to machines). 

***

***

## Authorization & Authentication flows

* What is the difference between authorization and authentication?
Authenticate is proving who you are. 
Authorize is what you can access. 
   
***

* What is Authorization Code Flow?
Authorization code flow exchanges an Authorization Code for a token. You pass along your application's Client Secret, which must always be kept secure, and you will have to store it in your client.  

***

* What is Authorization Code Flow with Proof Key for Code Exchange (PKCE)?
"The PKCE-enhanced Authorization Code Flow introduces a secret created by the calling application that can be verified by the authorization server; this secret is called the Code Verifier. Additionally, the calling app creates a transform value of the Code Verifier called the Code Challenge and sends this value over HTTPS to retrieve an Authorization Code. This way, a malicious attacker can only intercept the Authorization Code, and they cannot exchange it for a token without the Code Verifier."  

***

* What is Implicit Flow with Form Post?
Implicit Flow with Form Post flow uses OIDC to implement web sign-in that is very similar to the way SAML and WS-Federation operates. The web app requests and obtains tokens through the front channel, without the need for secrets or extra backend calls. 

***

* What is Client Credentials Flow?
CLient Credentials flow is when they pass along their Client ID and Client Secret to authenticate themselves and get a token. 

***

* What is Device Authorization Flow?
It passes along the Client ID to initiate the authorization process and get a token. 

***

* What is Resource Owner Password Flow?
It requests that users provide credentials (username and password), typically using an interactive form.

***

[What is OAuth](https://www.csoonline.com/article/3216404/what-is-oauth-how-the-open-authorization-framework-works.html)

[Authorization and Authentication flows](https://auth0.com/docs/flows)