## Admin Commands
These commands are only available to users belonging to the admin role as defined in the .env file
- add: `~add <@user: discord.member> <raid_id: int> <spot: int>` Add tagged user to raid at designated spot.  Admin version of `~join` command.
- delete: `~delete <raid_id: int>` Deletes specified raid from DB and deletes raid post.
- refresh: `~refresh <raid_id: int>` Refreshes specified raid post using DB information.  Useful if an error occurs or change to DB are made.  Also very useful for testing.
- remove: `~remove <@user: discord.member> <raid_id: int> <spot: int>` Remove tagged user from raid.  Admin version of `~leave` command.
- reschedule: `~reschedule <raid_id: int> <new_time: str> Hidden command that reschedules raid, enclose new times in quotes if any whitespace is present