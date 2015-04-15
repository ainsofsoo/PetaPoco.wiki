## My Experience with Petapoco and Npoco

Petapoco is a great library and the documentation was easy to follow. The T4 templates included made getting started even simpler. All I needed to do was define my connection string inside an app.config or web.config file, plug it in to the T4 template and I was away.

I came across some bugs with Petapoco so I tried to find an alternative. Along came Npoco which seems to be the updated fork for Petapoco. Once I replaced Petapoco with Npoco my issue was solved.

FYI, my issue was that Petapoco handling null fields from my MySql database. Npoco worked it out just fine.

My only problem so far with Npoco is that it does not come with T4 templates. Actually there is another project on github with the templates but I could not get it to work. So my work around was to use the Petapoco templates to generate the Models/Entities but use Npoco for the main ORM.
