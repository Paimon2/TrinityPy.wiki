Welcome to the TrinityPy wiki!

## Before using the library

You've got to connect to your database first. Just like the following:

```python
import TrinityPyDatabase
import TrinityPyAuth

TrinityPyDatabase.connect("127.0.0.1", 3306,
                          "trinity", # Your SQL username
                          "trinity", # Password for your SQL user
                          "auth", # Name of your TrinityCore auth database
                          "characters") # Name of your TrinityCore characters database


# That's it! You can now use any other API functionality.
```

## Examples
See [examples](https://github.com/UltraFuture7000/TrinityPy/wiki/Examples).

## Further steps
[TrinityPyAuth.py documentation](https://github.com/UltraFuture7000/TrinityPy/wiki/TrinityPyAuth-documentation)<br>
[TrinityPyDatabase.py documentation](https://github.com/UltraFuture7000/TrinityPy/wiki/TrinityPyDatabase-documentation)

