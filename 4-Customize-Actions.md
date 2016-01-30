So you want to use a different browser or customize the default behaviors.
You need to create one or more Session classes and [add hooks](https://github.com/titusfortner/watir_session/wiki/4a-Available-Hooks) for the desired method(s).

For example, to create a remote session, you can create Session. 
```Ruby
class RemoteSession
    require 'selenium/server'

  def before_suite 
     @server = Selenium::Server.new('selenium-server-standalone.jar')
     @server.start
   end

  def create_browser
    @browser = Watir::Browser.new(:remote, 
                                  url: 'http://127.0.0.1:4444/wd/hub')
  end

  def after_suite
     @server.stop
  end
end
```

#### Important:
Session classes must be registered in order to be activated:
```Ruby
WatirSession.start
WatirSession.register_session(RemoteSession)
```