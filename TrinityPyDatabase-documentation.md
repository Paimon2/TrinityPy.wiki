Please have a look at the examples page first if you haven't already.
You'll have to set up TrinityPy to connect to your TrinityCore database!

### user_exists()
``TrinityPyDatabase.user_exists(name)``<br>
name: str<br>
Test if the account with the given `name `exists. ``True`` if it does.

### get_player_health()
``TrinityPyDatabase.get_player_health(name)``<br>
name: str<br>
Get the health for the **character** with the given `name`. Returns an ``int``.

### get_player_money()
``TrinityPyDatabase.get_player_money(name)``<br>
name: str<br>
Get the money (in copper) for the **character** with the given `name`. Returns an ``int``.

### get_player_xp()
``TrinityPyDatabase.get_player_xp(name)``<br>
name: str<br>
Get the XP for the **character** with the given `name`. Returns an ``int``.

### get_player_total_kills()
``TrinityPyDatabase.get_player_total_kills(name)``<br>
name: str<br>
Get the total kills for the **character** with the given `name`. Returns an ``int``.

### get_player_today_kills()
``TrinityPyDatabase.get_player_today_kills(name)``<br>
name: str<br>
Get today's kills for the **character** with the given `name`. Returns an ``int``.

### get_player_total_playtime()
``TrinityPyDatabase.get_player_total_playtime(name)``<br>
name: str<br>
Get the total playtime for the **character** with the given `name` in seconds. Returns an ``int``.

### get_player_ping()
``TrinityPyDatabase.get_player_ping(name)``<br>
name: str<br>
Get the latency (ping) for the **character** with the given `name`. Returns an ``int``.

### get_player_level()
``TrinityPyDatabase.get_player_ping(name)``<br>
name: str<br>
Get the latency (ping) for the **character** with the given `name`. Returns an ``int``.

### get_player_race_id()
``TrinityPyDatabase.get_player_race_id(name)``<br>
name: str<br>
Get the race ID for the **character** with the given `name`. Returns an ``int``.
> 1 = Human<br>
> 2 = Orc<br>
> 3 = Dwarf<br>
> 4 = Night Elf<br>
> 5 = Undead<br>
> 6 = Tauren<br>
> 7 = Gnome<br>
> 8 = Troll<br>
> 9 = Goblin<br>
> 10 = Blood Elf<br>
> 11 = Draenei<br>
> 12 = Fel Orc<br>
> 13 = Naga<br>
> 14 = Broken<br>
> 15 = Skeleton<br>
> 16 = Vrykul<br>
> 17 = Tuskarr<br>
> 18 = Forest Troll<br>
> 19 = Taunka<br>
> 20 = Northrend Skeleton<br>
> 21 = Ice Troll<br>

### get_player_class_id()
``TrinityPyDatabase.get_player_class_id(name)``<br>
name: str<br>
Get the class ID for the **character** with the given `name`. Returns an ``int``.
> 1 = Warrior<br>
> 2 = Paladin<br>
> 3 = Hunter<br>
> 4 = Rogue<br>
> 5 = Priest<br>
> 6 = Death Knight<br>
> 7 = Shaman<br>
> 8 = Mage<br>
> 9 = Warlock<br>
> 10 = Monk<br>
> 11 = Druid<br>

### get_player_class_name()
``TrinityPyDatabase.get_player_class_name(name)``<br>
name: str<br>
Get a human-readable string for the class name of the **character** with the given `name`. Returns a ``str``.

### get_player_race_name()
``TrinityPyDatabase.get_player_race_name(name)``<br>
name: str<br>
Get a human-readable string for the race name of the **character** with the given `name`. Returns a ``str``.

### get_player_honor_points()
``TrinityPyDatabase.get_player_honor_points(name)``<br>
name: str<br>
Get the honor points for the **character** with the given `name`. Returns an ``int``.

### raw_get_all_character_info()
``TrinityPyDatabase.raw_get_all_character_info(name)``<br>
name: str<br>
Get all raw character info directly from the database. Returns a ``List``.

### is_player_online()
``TrinityPyDatabase.is_player_online(name)``<br>
name: str<br>
Get if a character with the given ``name`` is online. Returns a ``bool``.

### get_online_players_count()
``TrinityPyDatabase.get_online_players_count()``<br>
Get the number of players currently playing. Returns an ``int``.

### set_player_money()
``TrinityPyDatabase.set_player_money(username, money)``<br>
name: str<br>
money: int<br>
Sets a user's money, where ``money`` is the amount in copper to be set, and the ``username`` is the name of the character.<br>
**Based on testing, it is recommended you ensure players are logged out before calling this!**<br>
_Tip: Check if a player is online using TrinityPyDatabase.[is_player_online](https://github.com/UltraFuture7000/TrinityPy/wiki/TrinityPyDatabase-documentation#is_player_online)(name)_<br>

### set_player_level()
``TrinityPyDatabase.set_player_level(username, level)``<br>
name: str<br>
level: int<br>
Sets a user's level, where ``level`` is the level to be set, and the ``username`` is the name of the character.<br>
**Based on testing, it is recommended you ensure players are logged out before calling this!**<br>
_Tip: Check if a player is online using TrinityPyDatabase.[is_player_online](https://github.com/UltraFuture7000/TrinityPy/wiki/TrinityPyDatabase-documentation#is_player_online)(name)_<br>

### set_player_health()
``TrinityPyDatabase.set_player_health(username, health)``<br>
name: str<br>
health: int<br>
Sets a user's health, where ``health`` is the health to be set, and the ``username`` is the name of the character.<br>
**Based on testing, it is recommended you ensure players are logged out before calling this!**<br>
_Tip: Check if a player is online using TrinityPyDatabase.[is_player_online](https://github.com/UltraFuture7000/TrinityPy/wiki/TrinityPyDatabase-documentation#is_player_online)(name)_<br>

### get_salt()
``TrinityPyDatabase.get_salt(username)``<br>
username: str<br>
Get the salt (parameter used in 3.3.5a's SRP6 authentication) for a user with ``username``. Returns ``bytes``.

### get_verifier()
``TrinityPyDatabase.get_verifier(username)``<br>
username: str<br>
Get the verifier (precomputed entry used for verifying correct credentials) for a user with ``username``. Returns ``bytes``.

### update_salt()
``TrinityPyDatabase.update_salt(username, new_salt)``<br>
username: str<br>
new_salt: bytes<br>
Set the salt (parameter used in 3.3.5a's SRP6 authentication) for a user with ``username``.

### update_verifier()
``TrinityPyDatabase.update_verifier(username, new_verifier)``<br>
username: str<br>
new_verifier: bytes<br>
Set the verifier (precomputed entry used for verifying correct credentials) for a user with ``username``.

### add_account_to_db()
``TrinityPyDatabase.update_verifier(username, password, email, verifier, salt)``<br>
username: str<br>
password: str<br>
email: str<br>
verifier: bytes<br>
salt: bytes<br>
Inserts an account into your auth database with the parameters above.<br>
_Tip: If you're looking to create an account, you should use TrinityPyAuth.[create_account](https://github.com/UltraFuture7000/TrinityPy/wiki/TrinityPyDatabase-documentation#is_player_online)() instead!_

### get_account_id_by_name(name)
``TrinityPyDatabase.get_player_ping(_name)``<br>
name: str<br>
Get the account ID for the **account** with the given `account_name`. Returns an ``int``.

### get_account_id_by_name()
``TrinityPyDatabase.get_guid_by_player_name(name)``<br>
name: str<br>
Get the GUID for the **account** with the given `account_name`. Returns an ``int``.

### get_login_flags_by_player_name()
``TrinityPyDatabase.get_login_flags_by_player_name(name)``<br>
name: str<br>
Get the login flags for the given ``name``. Returns ``bytes``.
> AT_LOGIN_NONE              = 0x000,<br>
> AT_LOGIN_RENAME            = 0x001,<br>
> AT_LOGIN_RESET_SPELLS      = 0x002<br>
> AT_LOGIN_RESET_TALENTS     = 0x004,<br>
> AT_LOGIN_CUSTOMIZE         = 0x008,<br>
> AT_LOGIN_RESET_PET_TALENTS = 0x010,<br>
> AT_LOGIN_FIRST             = 0x020,<br>
> AT_LOGIN_CHANGE_FACTION    = 0x040,<br>
> AT_LOGIN_CHANGE_RACE       = 0x080,<br>
> AT_LOGIN_RESURRECT         = 0x100,<br>

### revive_character_next_login(name)
``TrinityPyDatabase.revive_character_next_login(name)``<br>
name: str<br>
Revive the given ``character`` the next time they login.
**Based on testing, it is recommended you ensure players are logged out before calling this!**<br>
_Tip: Check if a player is online using TrinityPyDatabase.[is_player_online](https://github.com/UltraFuture7000/TrinityPy/wiki/TrinityPyDatabase-documentation#is_player_online)(name)_<br>

### rename_character_next_login(name)
``TrinityPyDatabase.rename_character_next_login(name)``<br>
name: str<br>
Rename the given ``character`` the next time they login.
**Based on testing, it is recommended you ensure players are logged out before calling this!**<br>
_Tip: Check if a player is online using TrinityPyDatabase.[is_player_online](https://github.com/UltraFuture7000/TrinityPy/wiki/TrinityPyDatabase-documentation#is_player_online)(name)_<br>

### customize_character_next_login(name)
``TrinityPyDatabase.customize_character_next_login(account_name)``<br>
account_name: str<br>
Give the player the ability to customize the given ``character`` the next time they login.

### change_race_next_login()
``TrinityPyDatabase.customize_character_next_login(account_name)``<br>
account_name: str<br>
Give the player the ability to change race for the given ``character`` the next time they login.
**Based on testing, this does not really work!**<br>

### get_top_characters_by_money()
``TrinityPyDatabase.get_top_characters_by_money(account_name)``<br>
account_name: str<br>
Get the top characters, sorted by money, highest to lowest. Returns a ``List`` containing a tuple which in turn contains the player name and their money.

### get_top_characters_by_total_kills()
``TrinityPyDatabase.get_top_characters_by_total_kills(account_name)``<br>
account_name: str<br>
Get the top characters, sorted by kills, highest to lowest. Returns a ``List`` containing a tuple which in turn contains the player name and their kill count.

### get_top_characters_by_total_time()
``TrinityPyDatabase.get_top_characters_by_total_time(account_name)``<br>
account_name: str<br>
Get the top characters, sorted by total play time in seconds, highest to lowest. Returns a ``List`` containing a tuple which in turn contains the player name and their play time in seconds.

### get_top_characters_by_health()
``TrinityPyDatabase.get_top_characters_by_total_time(account_name)``<br>
account_name: str<br>
Get the top characters, sorted by health, highest to lowest. Returns a ``List`` containing a tuple which in turn contains the player name and their health.<br>
_This might take a while to update properly!_

### get_characters_by_account_name()
``TrinityPyDatabase.get_characters_by_account_name(account_name)``<br>
account_name: str<br>
Get all character names under ``account_name``. Returns a ``List`` of all the character names.

### connect()
``connect(db_host, db_port, db_user, user_pass, auth_db_name, characters_db_name)``<br>
db_host: str _(where's the SQL database?)_<br>
db_port: str _(the port number of your SQL database)_<br>
db_user: str _(the name of your DB user)_<br>
db_pass: str _(the password of your DB user)_<br>
auth_db_name: str _(the name of your auth database)_<br>
characters_db_name: str _(the name of your characters database)_<br>
Connect to your auth and characters databases with the above parameters.