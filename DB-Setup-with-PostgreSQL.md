# Database Setup
If you want to use features of the bot that rely on a database, you must install PostgreSQL. Then, open the psql shell and create a user and database.
#### Windows
The installer will ask you to set a superuser password. Once the installation is finished, open a psql shell in a command prompt/terminal window and, when prompted, use the superuser password you provided in the installer.
```
psql -U postgres
```

#### Linux
You might require root to open a psql shell:
```sh
sudo -iu postgres
psql
```

## User and DB Setup
This will create a user and database. Be sure to use an actual secure password.
```sql
CREATE USER username WITH PASSWORD 'very_secure_password';
CREATE DATABASE database_name;
GRANT ALL PRIVILEGES ON DATABASE database_name TO username;
```
Next, find `connectionInfo` in your config file and set it up. Using the example information given above, it should look like this:
```js
connectionInfo: {
  user: 'username',
  host: 'localhost',
  database: 'database_name',
  password: 'very_secure_password',
  port: '5432',
  client_encoding: 'utf8'
}
```
Don't forget to set `db.use` and other relevant options to `true`! You will find `db` above `connectionInfo`, and it should look similar to this:
```js
db: {
    use: true,
    useTables: {
      users: true, //user activity time, visits
      //Disabling the "users" table will disable the child tables below
      emote_data: true, //Emote counts
      duel_stats: true, //Dueling stats, will also disable duels
      chat: true, //Chat logging, quotes
      bump_stats: true, //Bump counts for moderators
      saved_polls: true, //Storage of poll info for reuse
      video_play_data: true //Not implemented
}
```

Once the bot starts and if `db.use` is set, it will attempt to create a schema (which is just the name of the room you're connecting to) with multiple tables inside the database.