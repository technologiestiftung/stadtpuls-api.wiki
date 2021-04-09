To get the project ready you need to do some tasks.

- create a supabase project
- provision database with prisma
- create replication of users into the public users table (like mentioned in their [docs](https://supabase.io/docs/guides/auth#create-a-publicusers-table))
- disable realtime for all non public tables (how to can be found on the link above)
- enable row level security on all tables (sql scripts can be found --> tbd)

