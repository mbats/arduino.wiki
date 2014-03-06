## How you can help
Arduino Designer is an open source project and everyone is encouraged to get involved! There are lots of ways you can contribute:
* join the [community](https://github.com/mbats/arduino/wiki/Get-involved#report-bugs)
* find and [report](https://github.com/mbats/arduino/issues) bugs
* write tests for bugs
* [improve the documentation](https://github.com/mbats/arduino/wiki/Get-involved#contribute-to-documentation)
* [add new features](https://github.com/mbats/arduino/wiki/Get-involved#contribute-to-the-code)
* [fix bugs](https://github.com/mbats/arduino/wiki/Get-involved#contribute-to-the-code)
* contact me and give me feedback by [email](mailto:melanie.bats@obeo.fr), by [twitter](https://twitter.com/melaniebats), by [G+](https://plus.google.com/u/0/+MélanieBats).

### Report bugs
Arduino Designer uses GitHub to [track issues](https://github.com/mbats/arduino/issues). Bug reports are really important, so please report any issues you have. When you report bugs, make sure you include lots of detail, reproducible tests, example code or anything else you think might help!

### Contribute to the code
Arduino Designer's code and documentation is hosted on Github. It's easy to get the code and build Arduino Designer from source. Just clone our repository, make your changes and send us a [pull-request](https://help.github.com/articles/using-pull-requests).

### Contribute to documentation
Manually create a fork of the Arduino Designer wiki on your Github account:
* Create a new repository on your github account. Let's call it "arduino-Wiki".
* Clone the Arduino Designer wiki repo to your local machine somewhere:
`git clone https://github.com/mbats/arduino.wiki.git`
* Remove the original "origin" remote and add your github repo as new "origin"
`git remote rm origin` and `git remote add origin git://github.com/<YOUR_USERNAME>/arduino-Wiki.git`
* Make your proposed changes locally, then push them to your github account:
`git push -u origin master` ('-u origin master' only required the first time; afterwards just do git push)
* Submit a ticket to the official Arduino Designer [issue tracker](https://github.com/mbats/arduino/issues) requesting us to review your changes and merge them in. Please be sure to include a link to your repo and describe what you've changed.