NOTE: This is a working draft of documents per [issue #462](https://github.com/strongloop/expressjs.com/issues/462).  It has not been finalized or approved and is **NOT** official in any way.  If you are interested in contributing, please comment on the issue.

This is all based on https://nodejs.org/en/security/.

----
Contents:
- [Reporting a bug](#reporting-a-bug)
- [Disclosure Policy](#disclosure-policy)
- [Receiving Security Updates](#receiving-security-updates)
- [Comments on this Policy](#comments-on-this-policy)

## Reporting a Bug

The Express team and community take all security bugs in Express seriously.  Thank you for improving the security of Express. We appreciate your efforts and responsible disclosure and we will make every effort to and acknowledge your contributions.

Report security bugs by emailing {email addr tbd}.   Email to this address is delivered to a subset of the core team who handle security issues.

The security team will acknowledge your email within 24 hours, and will send a more detailed response  within 48 hours indicating the next steps in handling your report.
After the initial reply to your report, the security team will endeavor to keep you informed of the progress towards a fix and full announcement, and may ask for additional information or guidance.  

Report security bugs in third-party modules to the person or team maintaining the module.
You can also report a vulnerability through the [Node Security Project](https://nodesecurity.io/report).

## Disclosure Policy

When the security team receives a security bug report, they will assign it to a primary handler.
This person will coordinate the fix and release process, involving the following steps: 
- Confirm the problem and determine the affected versions. 
- Audit code to find any potential similar problems. 
- Prepare fixes for all releases still under maintenance. These fixes are not committed to the public repository but rather held locally pending the announcement.
- Chose a suggested embargo date for this vulnerability and [request](https://cve.mitre.org/cve/request_id.html) a CVE (Common Vulnerabilities and Exposures) ID for the vulnerability.

On the embargo date, the Express security mailing list (?) is sent a copy of the announcement. The changes are pushed to the public repository. Within 6 hours of the mailing list being notified, a copy of the advisory will be published on the StrongLoop blog (?).

Typically the embargo date will be set 72 hours from the time the CVE ID is issued. However, this may vary depending on the severity of the bug or difficulty in applying a fix.

This process can take some time, especially when coordination is required with maintainers of other projects. Every effort will be made to handle the bug in as timely a manner as possible, however, it’s important that we follow the release process above to ensure that the disclosure is handled in a consistent manner.

## Receiving Security Updates

Security notifications will be distributed via the following methods.

- https://groups.google.com/forum/#!forum/express-js
- http://blog.strongloop.com
- http://expressjs.com/advanced/security-updates.html
 
## Comments on this Policy

If you have suggestions on how this process could be improved please submit a pull request or email _TBD_ to discuss.