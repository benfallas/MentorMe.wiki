In order for mentorme's Google sign in to work on local computer, the developer should generate a SHA1 key on the local machine and add it to the Google Console. 

1. Go to the Google Console
2. Log in
3. Click on credentials on the left side bar
4. Click on create credentials
5. Select Auth Client ID
6. Select Android for "application type"
7. open Terminal
8. Run 
    keytool -exportcert -keystore path-to-debug-or-production-keystore -list -v
9. copy SHA1 and pasted in the text field
10. for package name type
    mentorme.csumb.edu.mentorme