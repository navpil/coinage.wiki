When you type `mvn sonar:sonar` in your terminal it will complain with something similar to `No server was found on http://localhost:9000`. This may be contrary to your expectations it to be a simple reporting plugin such as PMD or JaCoCo.

Sonar is different. Strictly speaking it's not a reporting plugin, though it looks like if it was. It does not make an entry in your target/site directory, but will send information to the server and store it there. While this requires some setup it also gives an opportunity to see the history of code quality and is a viable approach inside enterprises. Sonar will also not do everything by itself. For example it will search for JaCoCo reports for its own codecoverage visualization.

In order to setup sonar server you need two things:
 - SonarQube - the server itself
 - Database to store data

As for database I chose [PostgreSQL](http://www.postgresqltutorial.com/install-postgresql/)

Most of the tutorials assume you're using Linux. Since I'm on Windows, I use the pgAdmin for administration, it's installed along with the PostgreSQL. Creating user and db in the pgAdmin is very simple.
Next install [SonarQube](http://www.sonarqube.org/downloads/) and [configure](http://docs.sonarqube.org/display/SONAR/Installing+the+Server) it to use the available PostgreSQL DB.

Start Postgres (by running `./postgres.exe -D ../data/` from the %PostgreSQL%\bin on Windows) and after that startup the sonarqube server (StartSonar.bat from windows-x86-xx on windows).

Now run the command `mvn sonar:sonar`. After that open the http://localhost:9000 (the default sonarqube location) and observe the results.