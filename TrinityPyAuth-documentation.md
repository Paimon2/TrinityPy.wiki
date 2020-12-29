Documentation for ``CalculateSRP6Verifier()``, ``GetSRP6RegistrationData()``, and ``VerifySRP6Login()`` is not provided. It is not my code.

### change_password()
``TrinityPyAuth.change_password(username, new_password)``<br>
username: str<br>
new_password: str<br>
Change a user's password, where ``username`` is the account name.

### change_password()
``TrinityPyAuth.are_credentials_correct(username, password)``<br>
username: str<br>
password: str<br>
Check if a user's username and password are correct. Useful for verifying if a login is correct. Returns a ``bool``.

### create_account()
``TrinityPyAuth.create_account(username, password, email)``<br>
username: str<br>
password: str<br>
Create a user with the given ``username``, ``email``, and ``password``.