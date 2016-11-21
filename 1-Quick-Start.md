### Start WatirSession before your tests
This initializes the default and defined configurations. It needs to be loaded before any tests start

```Ruby
WatirSession.start
```
### Call the required hooks in your test harness
Call `#before_each` and `#after_each` in their appropriate location in order to execute your tests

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
WatirSession initializes the browser for you, just refer to it wherever you need to.

Example for `your_spec.rb`
```Ruby
describe 'Your Feature' do
  let(:browser) { WatirSession.browser }

  it 'uses foo value' do
    expect(browser).to be_a?(Watir::Browser)
  end
end
```