# Getting started with Selenium web testing using SpecFlow

Below you find a number of screencasts showing capabilities of this extension to get started.

### Install the extension, create a project and run your first test
Shows you how to get the extension, create a solution for web testing and test the sample website.

<video poster="https://github.com/triplebeta/SpecByExampleExtension/wiki/img/GettingStartedVideo1.PNG" width="320" height="180">
  <source src="tutorials/SpecByExample-GettingStarted.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

This video shows how to:
- Install the extension
- Create your first test solution
- Generate SpecFlow Steps to test the homepage of the sample website
- Put the Chrome webdriver in the right place to start the test
- Run the SpecFlow test from the Test Explorer

The wizard can create a feature file for you to get you started. In general this will not be all that useful as writing the features is the part that requires human intelligence :)
To get started, however, it creates a simple test feature containing 1 scenario:
<p><img src="https://github.com/triplebeta/SpecByExampleExtension/wiki/img/SampleFeatureFile.png"></p>

It uses the [SpecByExample Sample Website](http://specbyexamplesamplewebsite.azurewebsites.net/) to show how you can easily create a SpecFlow test that executes a scenario like a visitor on the website.

Initially this scenario will fail. This makes sense since the first link on the page is the Home link, which does not take you to a different url.


### Coming soon
Screencasts for more advanced scenarios will be added:
- Test a login to a website
- Improve your model
- Update code generation templates
- Advanced: Add your custom control