These are passwords and the like that you do not want to check in to your version control system. Typically these are set by Environment variables in your Continuous Integration setup, but would be cumbersome to do the same in your local testing. Fortunately Watir Session makes it so that you don't have to.

Let's say you have a ```config/secret.yml``` file that looks like this:
```
:account1_username:
:account1_password:
:account2_username:
:account2_password:
```

1\. Create a SecretConfig class
You need to define each item as a key, and usually you'll have an Environment Variable as the default value.

```Ruby
require 'watir_model'

class SecretConfig < WatirModel
  key(:account1_username) { ENV['ACCOUNT1_USERNAME'] }
  key(:account1_password) { ENV['ACCOUNT1_PASSWORD'] }
  key(:account2_username) { ENV['ACCOUNT2_USERNAME'] }
  key(:account2_password { ENV['ACCOUNT2_PASSWORD'] }
end
```
2\. Add the name of the yml file to CustomConfig class
If you name the key the same as the yml file, Watir Session will import the values automatically for you.
Do not specify a default value
```Ruby
require 'watir_model'

class CustomConfig < WatirModel
  key(:secret)
end
```
3\. Watir Session will automatically load these values, so that you can access them at any time with:
```
WatirSession.custom_config.secret.account1_username
```
