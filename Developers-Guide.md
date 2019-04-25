# Developers Guide

:construction: Under development  :construction: 

1. clone repo
2. `conda env create -f fortis.yml`
2b. `conda activate fortis`
3. Initialise postgres data base if not done already
   `initdb -D ~/postgresdata/`
3b. if you already have a different postgress folder modify `.env` accordingly
4. `source .env`
5. `createdb FORTIS`
6. edit layout.html (comment out script with comment `<!-- FORCE https script -->`) not for local servers
7. `python manage.py db upgrade`
8. `python manage.py runserver`
9. make your edits and test
10. Update requirements.txt etc `conda env export | grep -v "^prefix: " >  fortis.yml`
11. edit layout.html (uncomment out script with comment `<!-- FORCE https script -->`) gives https capability on heroku