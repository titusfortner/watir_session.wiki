Here is the list of hooks that you can access from your custom Session class

1. `#before_suite`
 * This needs to be explicitly added to your code after #start, but before any tests are run
2. `#before_browser`
 * This runs automatically at the beginning of the WatirSession#before_each method
3. `#create_browser`
 * This runs automatically in the WatirSession#before_each method and is used to override the default browser settings
4. `#before_each`
 * This needs to be explicitly added to your code to start your test. It runs #before_browser and #create_browser hooks.
5. `#after_each`
 * This needs to be explicitly added to your code to end your test. It runs #take_screenshot and #after_browser
6. `#take_screenshot`
 * This runs automatically in the WatirSession#after_each method and is used to override the screenshot settings
7. `#after_browser`
 * This runs automatically at the end of the WatirSession#after_each method
8. `#after_suite`
 * This needs to be explicitly added to your code after all the tests have run.
