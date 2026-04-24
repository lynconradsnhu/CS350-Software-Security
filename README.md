# CS350-Software-Security

1. Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?
   
The client, Artemis Financial, offers a software application used in the transfer of sensitive financial and private information. Their project requires secure communications compliant with international standards, encrypted storage and secure REST APIs. They are primarily looking to modernize their application with the most up-to-date security practices. 

2. What did you do well when you found your client’s software security vulnerabilities? Why is it important to code securely? What value does software security add to a company’s overall well-being?

Upon identifying security vulnerabilities via manual analysis or static dependency check, I documented the vulnerabilities and consulted resources to develop the best possible resolutions catered towards the needs of the application. The more security practices in place within an application, the better organized and documented the code is and the less likely it will be for attacks to succeed. Software security should be implemented to a degree appropriate for a company and their business rules. When it is, especially when logging is also implemented, companies are better equiped to handle exploits when they occur. 

4. Which part of the vulnerability assessment was challenging or helpful to you?

The most difficult part of deciphering the vulnerability assessment was determining which dependency check vulnerabilities were false-positives, not relavent, or essential to address. The NVD database usually provides plenty of information to make these decisions. This analysis can help to inform security decisions for different layers of an application.

5. How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?

To increase layers of security, I first performed a manual review of the code and documented any vulnerabilities I identified, organized by application layer and risk. I then performed a static dependency check and documented the medium to high vulnerabilities in the report. Using this documentation and the security needs for the company, I decided on security practices and encryption and made the changes at each application level, frequently stopping to verify no new vulnerabilities were added. In the future I would use much the same process and add other OWASP tools depending on the scope of the project.

6. How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?

I used manual review and static dependency checking along with runtime testing to verify the security and functionality of the code throughout development. While making changes, I stopped frequently to perform these same checks to ensure no new vulnerabilities were added. This iterative development approach helped me monitor my changes and correct mistakes throughout the development process.

7. What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?

Maven, keytool and documentation were all very helpful tools and practices that I would use in future projects, especially Java projects. Depending on the project I may also use other OWASP tools that were introduced in CS350 Software Security.

8. Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?

The biggest takeaway from this course for me was the ability to analyze and document security vulnerabilities at different levels of an application. I would share that documentation and the resulting security implementation plan it informed. 
