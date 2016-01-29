A great example of this is a `config/hosts.yml` file that stores data like:
```
staging:
  :www_url: staging.example.com
  :api_url: staging-api.example.com
  :default_email: staging@example.com 
testing:
  :www_url: testing.example.com
  :api_url: testing-api.example.com
  :default_email: testing@example.com 
```
Your test only needs one of these, so there is no need to need to access all of them.

1\. Create a HostsConfig class
It's easier to have a separate class than to clutter up CustomConfig directly.
Ideally add the name of the name of the yml file as a key as well
```Ruby
class HostsConfig < WatirModel
  key(:www_url)
  key(:api_url)
  key(:default_email)
end
```
2\. Add the key to CustomConfig
You need a spot to store this information in CustomConfig
Name this key with the singularized name of the yaml (e.g. hosts.yml -> key(:host))
Set the value that will be used to select the desired subset of values from your file.
```Ruby
class CustomConfig < WatirModel
  key(:host)  { ENV['HOST'] || 'staging' }
end
```
3\. Access your desired hosts file
```Ruby
WatirSession.custom_config.host.www_url
```