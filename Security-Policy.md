# Security Policy
Pixel & Tonic works very hard to ensure that Craft is 100% safe and secure, but no software is perfect.
 
Should you encounter a security vulnerability in Craft, we want to hear from you. We will investigate all legitimate reports and do our best to quickly fix the problem.
 
Before submitting a report, please review our guidelines as to what constitutes a security vulnerability and how we'd like you to go about finding them.
 
## Responsible Disclosure Policy
 
While working to identify potential security vulnerabilities in Craft, we ask that you:

- Share any issues that you discover with us via support@craftcms.com as soon as possible
- Give us an appropriate amount of time to address any reported issue before making it public
- Only report issues that are [in scope](/doc/Security-Policy-jEDbPENHSZcPGeMyfNMg4#:h2=Qualifying-Vulnerabilities:)
- Check our list of [non-qualifying vulnerabilities](/doc/Security-Policy-jEDbPENHSZcPGeMyfNMg4#:h2=Non-Qualifying-Vulnerabilities) to make sure that you aren’t spending time chasing down a vulnerability that doesn’t quality for a bounty
- Provide a quality report with precise explanations and concrete attack scenarios

## Bug Bounties
 
To show our appreciation for the work it can take to find and report a vulnerability, we’re happy to offer researchers a monetary reward.
 
Reward amount may vary depending upon the severity of the vulnerability reported. Our minimum reward is $100 USD and we expect to pay $500+ USD for major vulnerabilities.
  
Pixel & Tonic will assess all submissions and determine if they qualify for a bounty. Depending on their impact, not all reported issues may quality for a monetary reward.
 
## Scope
 
Craft is a self-hosted CMS and vulnerabilities must all be tested against local Craft installations that you own.
 
Do ***not*** test against [craftcms.com](https://craftcms.com), [pixelandtonic.com](http://pixelandtonic.com/), [craftcommerce.com](https://craftcommerce.com) or any of their subdomains and do ***not*** test against a Craft installation that you do not own. If you do, that is grounds for disqualification.

The goal of this program is to find vulnerabilities in Craft itself.  You can install a local copy of Craft by following these [installation instructions](https://craftcms.com/docs/installing).
 
## Rules
 
 You must follow our [Responsible Disclosure Policy](/doc/Security-Policy-jEDbPENHSZcPGeMyfNMg4#:h2=Responsible-Disclosure-Policy:).
 
The vulnerability must be previously unknown to us.  If a duplicate report is submitted while the vulnerability is still in the wild, we will only award a bounty if the duplicate submission provides more information or shows the vulnerability to be more extensive.
 
Craft relies on 3rd party software for some operations. Vulnerabilities in any Craft’s dependencies might qualify if they affect a typical Craft installation.

## Vulnerabilities

### Qualifying

- [Cross-Site Scripting (XSS)](https://en.wikipedia.org/wiki/Cross-site_scripting)
- [Cross-Site Request Forgery (CSRF)](https://en.wikipedia.org/wiki/Cross-site_request_forgery)
- [Arbitrary Code Execution](https://en.wikipedia.org/wiki/Arbitrary_code_execution)
- [Privilege Escalation](https://en.wikipedia.org/wiki/Privilege_escalation)
- [SQL Injection](https://en.wikipedia.org/wiki/SQL_injection)
- [Session Hijacking](https://en.wikipedia.org/wiki/Session_hijacking)

### Non-Qualifying

- Reports from automated tools or scanners
- Theoretical attacks without actual proof of exploitability
- Server configuration issues outside of Craft’s control
- [Denial of Service](https://en.wikipedia.org/wiki/Denial-of-service_attack) attacks
- [Brute force attacks](https://en.wikipedia.org/wiki/Brute-force_attack) (e.g. on password or token hashes)
- Username or email address enumeration
- Social engineering of Pixel & Tonic staff or users of Craft installations
- Physical attacks against Craft installations
- Attacks involving physical access to a user’s device, or involving a device or network that is already seriously compromised (e.g. [man-in-the-middle attacks](https://en.wikipedia.org/wiki/Man-in-the-middle_attack))
- Attacks that are the result of a 3rd party Craft plugin should be reported to the plugin’s author
- Bugs that rely on an unlikely user interaction (i.e. the user effectively attacking themselves)
- Disclosure of tools or libraries used by Craft and/or their versions
- Issues that are the result of a user doing something silly (like sharing their password publicly)
- Missing security headers which do not lead directly to a vulnerability via proof of concept
- Vulnerabilities affecting users of outdated/unsupported browsers or platforms
- Vulnerabilities affecting outdated versions of Craft
- Any behavior that is clearly documented.
- Issues discovered while scanning a site you don’t own without permission
- The OPTIONS header
- Missing CSRF tokens on forms (unless you have a proof of concept, many forms either don't need CSRF or are mitigated in other ways) and "logout" CSRF attacks
- [Open redirects](https://www.owasp.org/index.php/open_redirect)