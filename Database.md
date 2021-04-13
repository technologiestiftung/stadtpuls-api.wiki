To get the project ready you need to do some tasks.

- create a supabase project
- get your service key and postgresql://… connection string
- add the connection string to your DATABASE_URL  in <rootDir>/packages/next-iot-hub-db/.env
- add your service key to <rootDir>/packages/next-iot-hub-api/.env
- provision database with prisma `cd packages/next-iot-hub-db/ && npx prisma db push --preview-feature`
- use the script <rootDir>/packages/next-iot-hub-db/supabase/init-db.sql to give your DB the final touches
  - creates replication of users into the public users table (like mentioned in their [docs](https://supabase.io/docs/guides/auth#create-a-publicusers-table))
  - disables realtime for all non public tables (how to can be found on the link above)
  - enables row level security on all tables (sql scripts can be found --> tbd)
  - creates delete cascades
- use the script <rootDir>/packages/next-iot-hub-db/supabase/remote-procedure-calls.sql to setup a function that allows to delete a user

