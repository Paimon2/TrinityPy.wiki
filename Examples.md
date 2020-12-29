## Check if login is correct
```python
import TrinityPyAuth
import TrinityPyDatabase

TrinityPyDatabase.connect("127.0.0.1", 3306, "trinity", "trinity", "auth", "characters")

TrinityPyAuth.are_credentials_correct("TestUser123456", "hunter2")
```

## Create an account
```python
import TrinityPyAuth
import TrinityPyDatabase

TrinityPyDatabase.connect("127.0.0.1", 3306, "trinity", "trinity", "auth", "characters")

TrinityPyAuth.create_account("JokerMan456780", "iamjokerman2", "test1233@gmail.com")
```

## Change password for account
```python
import TrinityPyAuth
import TrinityPyDatabase

TrinityPyDatabase.connect("127.0.0.1", 3306, "trinity", "trinity", "auth", "characters")

TrinityPyAuth.change_password("JokerMan4567", "iamjokerman23")
```

## Get level for account
```python
import TrinityPyDatabase

TrinityPyDatabase.connect("127.0.0.1", 3306, "trinity", "trinity", "auth", "characters")

TrinityPyDatabase.get_player_level("Kalaumyaymoo")
```

## Revive a player the next time they login
```python
import TrinityPyDatabase

TrinityPyDatabase.connect("127.0.0.1", 3306, "trinity", "trinity", "auth", "characters")

TrinityPyDatabase.revive_character_next_login("Kalaumyaymoo")
```

## Set a player's money to 900000
```python
import TrinityPyDatabase

TrinityPyDatabase.connect("127.0.0.1", 3306, "trinity", "trinity", "auth", "characters")

TrinityPyDatabase.set_player_money("Kalaumyaymoo", 900000)
```

Check out further documentation!
[TrinityPyAuth](https://github.com/UltraFuture7000/TrinityPy/wiki/TrinityPyAuth-documentation) and [TrinityPyDatabase](https://github.com/UltraFuture7000/TrinityPy/wiki/TrinityPyDatabase-documentation)