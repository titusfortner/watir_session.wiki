So you want to use a different browser or customize the default behaviors.
You need to create one or more Session classes and [add hooks](https://github.com/titusfortner/watir_session/wiki/5a-Available-Hooks) for the desired method(s).

For example, to create a remote session for 
```Ruby
class RemoteSession
    require 'selenium/server'

  def before_suite 
     Selenium::Server.new('selenium-server-standalone.jar',
                          port: Selenium::WebDriver::PortProber.above(4444),
                          timeout: 60)
     @server.start
   end

  def create_browser
    @browser = Watir::Browser.new(:remote, 
                                  url: 'http://myserver:4444/wd/hub')
  end

  def after_suite
     @server.stop
  end
end
```