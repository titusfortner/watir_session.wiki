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
### Access the browser from anywhere in your code
You do not need to write startup code for your browser
Example for `your_spec.rb`
```Ruby
require 'spec_helper'

describe 'Your Feature' do
  it 'uses foo value' do
    WatirSession.browser.goto('google.com')
    expect(WatirSession.browser.url).to eql('https://google.com'))
  end
end
```