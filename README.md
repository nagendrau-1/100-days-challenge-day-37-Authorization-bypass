# 100-days-challenge-day-37-Authorization-bypass

Demonstrated Authorization bypass leading to privilege escalation

Authorization Bypass Vulnerability 

Authorization bypass occurs when an application fails to properly verify what a user is allowed to do, allowing attackers to access restricted features, data, or roles without the required permissions.

 What Went Wrong
 
•	Missing server-side role validation

•	Trusting client-side parameters (user role, user ID, resource ID)

•	Insecure Direct Object References (IDOR)

•	Broken access control logic

 Impact
 
•	Unauthorized access to admin or sensitive endpoints

•	Data exposure or manipulation

•	Potential privilege escalation

•	Full application compromise

 How It’s Exploited
 
1.	Attacker logs in as a low-privileged user
	
2.	Intercepts a request using a proxy tool
   
3.	Modifies role, user ID, or resource parameters
   
4.	Replays the request and gains unauthorized access
   
 Mitigation
 
•	Enforce strict server-side authorization checks

•	Implement Role-Based Access Control (RBAC)

•	Use non-predictable IDs (UUIDs)

•	Validate access on every request

•	Log and monitor suspicious activity

 Conclusion
 
Authorization bypass vulnerabilities are a major cause of data breaches and system takeovers.

Regular security testing and strong access control policies are critical.

Privilege Escalation Vulnerability Explained

Privilege escalation occurs when a user gains higher-level permissions than intended, allowing access to restricted features, sensitive data, or administrative functionality.

 What Went Wrong
 
•	Weak or missing authorization checks

•	Improper role validation on sensitive endpoints

•	Insecure Direct Object References (IDOR)

•	Misconfigured access control logic

•	Trusting client-side role parameters

 Impact
 
•	Low-privileged users gain admin-level access

•	Unauthorized data modification or deletion

•	Exposure of sensitive system resources

•	Increased risk of full application compromise

 How It’s Exploited
 
1.	Attacker logs in as a normal user
  
2.	Intercepts a privileged request using a proxy tool
	
3.	Modifies role, user ID, or endpoint path
	
4.	Replays the request and accesses admin functionality
   
 Mitigation
 
•	Enforce strict server-side authorization on every request

•	Implement Role-Based Access Control (RBAC)

•	Apply the Principle of Least Privilege

•	Use non-predictable identifiers (UUIDs)

•	Enable logging, monitoring, and alerts for abnormal behavior

 Conclusion
 
Privilege escalation vulnerabilities can quickly lead to complete system takeover. 

Strong access control, continuous testing, and secure design practices are essential for maintaining application security.

#CyberSecurity

#PrivilegeEscalation

#Authorization

#BrokenAccessControl

#WebSecurity

#EthicalHacking 

#OWASP

#Pentesting 


Academy: SKILLSUPRISE

Mentor: Manojkumar Koravangi
