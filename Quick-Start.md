### Create a CustomConfig class
This is where you specify the values that you would like global access to, along with any default values.
```Ruby
require 'watir_model'

class CustomConfig < WatirModel

  key(:environment) { ENV['TEST_ENVIRONMENT'] }
  key(:foo) { 'bar' }
  key(:whatever)
end
```
### Start WatirSession before your tests
This initializes the default and defined configurations.

Example for `spec_helper.rb`
```Ruby
$LOAD_PATH.unshift File.expand_path('../../lib', __FILE__)
require 'your_project'

include YourProject

WatirSession.start
```
### Use before_each and after_each in your test harness
This is all you need to do in order to execute your tests per the set configurations.

Example for `spec_helper.rb`
```Ruby
RSpec.configure do |config|
  config.before(:each) do
    WatirSession.before_each
  end
  config.after(:each) do
    WatirSession.after_each
  end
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
    text_form_element.set WatirSession.custom_config.foo
  end
end
```