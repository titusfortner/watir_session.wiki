### Create a CustomConfig class
This is where you specify the values that you would like global access to, along with any default values.
Default values will often come from Environment variables that can be toggled from a Continuous Integration tool.
```Ruby
require 'watir_model'

class CustomConfig < WatirModel

  key(:test_environment) { ENV['TEST_ENVIRONMENT'] || 'staging' }
  key(:foo) { 'bar' }
  key(:whatever)
end
```
### Access your configuration values
From anywhere in your test code you can now access your information.
Example for `your_spec.rb`
```Ruby
require 'spec_helper'

describe 'Your Feature' do
  it 'uses foo value' do
    expect(WatirSession.custom_config.foo).to eql('bar')
  end
end
```
Example for `home_page_object.rb`
```Ruby
class HomePageObject < BaseProjectPage
  def use_value
    form_name.set WatirSession.custom_config.foo
    form_name.value == 'bar'
  end
end
```
### Set new configuration values
You can also update your values at any point in your tests

Example for `home_page_object.rb`
```Ruby
class HomePageObject < BaseProjectPage
  def set_value
    WatirSession.custom_config.foo = 'barbar'
    form_name.set WatirSession.custom_config.foo
    form_name.value == 'barbar'
  end
end
```
