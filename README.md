# CS-305-Software-Security


## Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?
Artemis Financial is a company that handles client data and they needed a web application to keep their business more secure. They had asked for their data to be verified and also their communications secured over HTTPS, and they wanted to upgrade any vulnerable components.

## What did you do well when you found your client’s software security vulnerabilities? Why is it important to code securely? What value does software security add to a company’s overall well-being?
I followed the process of the vulnerability assessment which went from an architecture review to manually reviewing the code. I also used the Dependency Check from OWASP to see which parts were outdated and needed to be upgraded. Secure coding is what can protect the company and their reputation from major damage during a breach.  

## Which part of the vulnerability assessment was challenging or helpful to you?
The Dependency Check was one of the parts that was both challenging and helpful. Sometimes it was great to figure out which concerns could be fixed and retested, and other times it was difficult to determine what was needing to be done with a particular vulnerability.  

## How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?
By upgrading to a supported framework, adding a checksum, and enabling HTTPS to protect data in transit, I was able to add layers of security. In the future, I could use the same process, using tools like Dependency Check and pick mitigations that follow NIST and OWASP.  

## How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?
After each change, I ran the application to make sure that it worked, and anytime it failed I went back and fixed and retested. I ran OWASP Dependency Check multiple times until finally it reported zero vulnerabilities and manually checked the new controller and API to make sure that there were no other vulnerabilities being introduced.  

## What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?
OWASP Dependency Check, Java's MessageDigest library, and NIST and OWASP standards are all tools and practices that can be used in anything I work on in the future. I also learned how to be more secure in keeping secrets like the NVD API key and keeping it out of source files.  

## Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?
I would show this Vulnerability Assessment Report to employers since it shows a process for finding security risks and also shows the ability to write up a report.  
