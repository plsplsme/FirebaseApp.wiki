# Authentification

Error 12500 set up email
https://stackoverflow.com/questions/47632035/google-sign-in-error-12500

https://medium.com/@myric.september/authenticate-using-google-sign-in-kotlin-firebase-4490f71d9e44
https://developers.google.com/identity/sign-in/android/start

## Login with another google account.

With most of the example on the web, there was the problem to log-in with another account.
Once you log-in with one google account, and then log-out and log-in, the app log-in with current user.

Here was the program of the login
```        
FirebaseAuth.getInstance().signOut()
```

Its because the client still login to the account. So we have to let the client log-out from the account.
```        
FirebaseAuth.getInstance().signOut()
mGoogleSignInClient.signOut()
```