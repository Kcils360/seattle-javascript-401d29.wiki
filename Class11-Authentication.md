Today's topic is Authentication, Passwords and such.  
The article we read today went over a bunch of useful "don't dos" when it comes to password storage, but it seems like the one they liked for for a specific option called bcrypt.  I guess the last word I had heard was that a salted password hashed with sha256 with was enough of a hash to stump most password hackers.  

I can see the value of hashing the salt with the password and they system being able to unhash and compare the salt.  

Obviously the best practice is just to store the plaintext password next to the users username.  Super secure.