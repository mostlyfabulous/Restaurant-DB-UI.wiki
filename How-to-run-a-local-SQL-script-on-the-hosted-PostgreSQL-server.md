# Running local SQL files

1) `cd` to the directory on your machine with the SQL file

2) Open a terminal window

3) Use: `heroku pg:psql --app YOUR_APP_NAME_HERE < filename.sql`

Based on: https://stackoverflow.com/questions/20508898/how-can-i-import-a-sql-file-into-my-heroku-postgres-database
