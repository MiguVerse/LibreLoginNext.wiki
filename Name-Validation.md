LibreLoginNext makes sure that players who enter have a valid username, and enforces a case-insensitivity policy.

Currently, a name must:
 - Be shorter than 17 characters
 - Match Regex pattern `[a-zA-Z0-9_]*`
 - Not exist anywhere in the database with differently capitalized name

You shouldn't change these restrictions unless you know what you are doing, as it may lead to unexpected behavior, but if you do want to change them, you can do so in the `allowed-nickname-characters` section of the configuration file.