### Modify WatirConfig
The simplest change that can be made is to set WatirSession#watir_config with non-default values:

```Ruby
WatirSession.watir_config = WatirConfig.new(browser: :firefox,
                                            watir_timeout: 15)
```
### Create a CustomConfig class
If you want global access to additional values, you need to create a CustomConfig class.

```Ruby
require 'watir_model'

class CustomConfig < WatirModel

  key(:test_environment) { ENV['TEST_ENVIRONMENT'] || 'staging' }
  key(:foo) { 'bar' }
  key(:whatever)
end
```
### Access your custom configuration values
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
### Set new custom configuration values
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
