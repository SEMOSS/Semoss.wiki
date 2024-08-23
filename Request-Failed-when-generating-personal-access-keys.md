# Issue 
-  In the My Profile page of AI Core/CFG AI, when clicking "+ New Key", entering a name, and clicking "Generate", a new key is not created, and a popup appears with "Request failed with status code 401". 

# Solution 
- Navigate to C:\workspace\Semoss and open "social.properties".  Add the following line: 
 - [saml]_access_keys_allowed true 
 - Where [saml] is based on your login strategy in lower case e.g., native_, cac_, whatever you're using to login with 
 - If you are using Native login the above would be:
   - native_access_keys_allowed true
- Save social.properties 
- Republish and restart your tomcat server 