Here is the list of hooks that you can access from your custom Session class

1. `#start`

** This executes at the same time as WatirSession#start

2. `#before_suite`
This needs to be explicitly added to your code after #start, but before any tests are run
3. `#before_browser`

This runs automatically at the beginning of the WatirSession#before_each method
4. `#create_browser`

This runs automatically in the WatirSession#before_each method and is used to override the default browser settings
5. `#before_each`

This needs to be explicitly added to your code to start your test. It runs #before_browser and #create_browser hooks.
6. `#after_each`

This needs to be explicitly added to your code to end your test. It runs any hooks defined for #take_screenshot and #after_browser
7. `#take_screenshot`

This runs automatically in the WatirSession#after_each method and is used to override the screenshot settings
8. `#after_browser`
This runs automatically at the end of the WatirSession#after_each method

9. `#after_suite`
This needs to be explicitly added to your code after all the tests have run.
