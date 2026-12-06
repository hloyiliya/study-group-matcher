1.Why must secrets stay out of git?:

&#x20;Secrets must stay out of git so that only you may have access to the authentication of the project, so that not everyone can have access. Git keeps the old commits , so even if you delete the password , it could still be found. Since the repo is public , bots could scan GitHub for leaked passwords.



2.What is the difference between git and GitHub and why did we clone?:

git is where we make commits , these are updates about the project we are working on. It is like a documentation about the progress we made in our project. You can go back if something breaks.



GitHub is where the details about our project is in , an online website, where our git repository is in , where the changes we make to our project can be seen , not only by you , who's working on the project, also by recruiters and others , the public.



3.What does each of the five dependencies do ?:



Spring web: bundles of the related libraries that spring boot configures for you. It includes Spring MVC the part that lets you write a controller with something like @PostMapping("/api/courses") and embedded Tom Cat server so your app runs by itself without installing a separate server. It also converts java objects to and from JSON. Will be used for every endpoint. The app needs a way to receive messages from the outside world, like "please create this account" or "show me all the courses". Spring Web lets the app listen for those messages over the internet and send answers back. It's what makes your Java program behave like a website or an API.



Spring Data JPA:
lets you work with the database using Java objects instead of writing SQL by hand. JPA is the standard annotations like @Entity that says this class is a table. Hibernate is the library that implements JPA and generates the SQL behind the scenes.

Spring data gives you repository interfaces. If you write existsByEmail(String email) in an interface, spring creates the working query for you. A database stores data in tables with rows. Java works with objects. Normally you'd have to write SQL to move data between the two. With JPA, you describe a Java class (say, User) and it gets saved as a row in a table, and you can load it back as an object without writing SQL yourself. It's like a helper who does the filing for you.



Spring Security: 

handles authentication(who are you?) and authorization(what are you allowed to do?). Provides password hashing through passwordEncoder(bcrypt), which is why registration needs it. As soon as you add it, every endpoint becomes locked and returns 401 by default. It decides who gets in. It checks that people are who they say they are (logging in), and whether they're allowed to do something. It also scrambles passwords before they're stored, so that even if someone saw the database, they couldn't read them. By default it blocks everyone, and you then tell it what to let through.



PostgreSQL Driver:
Java cannot talk to PostgreSQL alone, a driver is the translator between java code and the database. Your app and PostgreSQL speak different "languages". The driver is a small piece of code that lets Java talk to PostgreSQL. It does nothing on its own. Without it, your app has no way to reach the database. 



Validation:

This adds Bean Validation so you can put annotations like @Email, @NotBlank and @SizeCmin=8

It checks that incoming data makes sense before your app uses it. For example: is this email really an email? Is the password long enough? If not, the request is rejected straight away with an error, so bad data never gets in.



4.What did the "Failed to configure a DataSource" error mean, and how did you fix it?

The error said the url attribute wasn't specified, the Spring did not know where the database was.



