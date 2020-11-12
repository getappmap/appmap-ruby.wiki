# Frequently Asked Questions

## Table of Contents
1. [Is there a mapping checklist for configuring my Ruby application?](#is-there-a-mapping-checklist-for-configuring-my-ruby-application)
2. [Why aren't my AppMaps showing HTTP requests?](#why-arent-my-appmaps-showing-http-requests)
3. [Why are my AppMaps generating an incorrect data model view?](#why-are-my-appmaps-generating-an-incorrect-data-model-view)
4. [How do I check that the AppMap dependencies are being loaded correctly?](#how-do-i-check-that-the-appmap-dependencies-are-being-loaded-correctly)
5. [How can I map an application that doesn't have any unit tests?](#how-can-i-map-an-application-that-doesnt-have-any-unit-tests)
6. [I've read through the FAQ and still haven't answered my question](#ive-read-through-the-faq-and-still-havent-answered-my-question)

## Is there a mapping checklist for configuring my Ruby application?
- [ ] [appmap-ruby gem](https://github.com/applandinc/appmap-ruby#installation)
- [ ] [appmap.yml](https://github.com/applandinc/appmap-ruby#configuration)
- [ ] [unit test dependencies](https://github.com/applandinc/appmap-ruby#running)
- [ ] [Railtie dependency (if needed)](https://github.com/applandinc/appmap-ruby#installation)

## Why aren't my AppMaps showing HTTP requests?
If this is a Ruby on Rails application, you're most likely missing the [Railtie dependency](https://app.land/setup/ruby_client#railtie-dependency). Remember, unlike the `appmap dependency`, we want this loaded ***after*** Rails has been loaded.

## Why are my AppMaps generating an incorrect data model view?
Currently, AppMaps can only parse `postgresql` syntax. If you're using a supported database and this still occurs, check that the [Railtie dependency](https://app.land/setup/ruby_client#railtie-dependency) has been included before running again.

## How do I check that the AppMap dependencies are being loaded correctly?
An easy way to test this is to add some debugging statements. First, add the following to the top of `lib/myProject.rb`:
```ruby
STDERR.puts “+++ myProject.rb”
STDERR.puts Kernel.caller.join(“\n”)
STDERR.puts “===”
```
Then at the top of `lib/appmap.rb` (`bundle info --path appmap` will tell you where it is installed), add the following:
```ruby
STDERR.puts “+++ appmap.rb”
STDERR.puts Kernel.caller.join(“\n”)
STDERR.puts “===”
```
`Kernel.caller.join(“\n”)` will return the backtrace from the point where you put it. When you run `bundle install` you’ll be able to see the stack trace and confirm whether or not `appmap.rb` is being loaded before everything else. Don’t forget to remove them once you’re done!

## How can I map an application that doesn't have any unit tests?
If the application you want to map doesn’t have unit tests, you have two options:
- [Browser extension](#browser-extension)
- [Write your own tests](#write-your-own-tests)

### Browser Extension
Using the [browser extension](https://app.land/setup/browserextension) is best for someone who wants to analyze a particular scenario and see the sequence of steps and data flow using the AppLand sequence diagram. The browser extension is easy to set up and use, but currently only creates a scenario to view in [App.Land](https://app.land/). It will not generate an `appmap.json` file to download.

### Write your own tests
Writing unit tests for a project that doesn't currently have them will obviously take more work and require a greater understanding of the application's core architecture. This would be best for someone who knows the application well and wants to demonstrate how AppMaps would benefit the development process. The biggest advantage over the browser extension is that it will generate `appmap.json` files. This is key when you either don't want to host your application on [App.Land](https://app.land/) or when you want to use the AppMaps with other [open source projects](https://appland.org/code-gallery/).

For a web application, `Cucumber` is the ideal testing framework because of how easily and quickly you can write unit tests that will interact with many different components. Simply write the cucumber test(s), add the [cucumber dependency](https://github.com/applandinc/appmap-ruby#cucumber) and you should be good to go. In some cases this may still not be enough, in which case you'll have to modify `hooks.rb` to look like this:
```ruby
require 'faraday'
require 'json'

if AppMap::Cucumber.enabled?
  Around('not @appmap-disable') do |scenario, block|
    begin
      # the url should be a dev environment, never do this in production
      api_url = 'localhost:3000/_appmap/record'

      # use 'scenario' to create a meaningful name for the AppMap
      appmap_json = 'tmp/appmap/cucumber/%s-remote.appmap.json' % 
                    scenario.name.gsub(' ', '_')

      response = Faraday.post api_url
      puts response.status # optional

      appmap = AppMap.record do
        block.call
      end
    ensure

      response = Faraday.delete api_url
      puts response.status # optional

      File.open(appmap_json, 'w+') do |file|
        file.write response.body
      end
    end
end
```
This modified code block simply wraps the test in an AppMap API recording session and writes the result.

## I've read through the FAQ and still haven't answered my question
Have you gone through:
- [appmap-ruby README](https://github.com/applandinc/appmap-ruby)
- [setup docs on app.land](https://app.land/setup/ruby_client)

and still haven't found an answer to your question? Then come join us on [Discord](https://discord.com/channels/766016904056930325/766379674435452948) and get help from the AppLand community!















