Dhammapuja uses a custom build of jQuery.

***


To build:

First:
 + Install [Git](https://git-scm.com/downloads) ([Guided Git installation](http://thejackalofjavascript.com/git-and-github-for-beginners/))
 + Install [Node](https://nodejs.org/en/) ([Guided Node installation](http://thejackalofjavascript.com/hello-node/))
 + Install [Grunt](https://gruntjs.com/getting-started) ([Guided Grunt installation](http://thejackalofjavascript.com/grunt-js-tutorial/))

Second: 
 + Clone the jQuery git repo onto your local machine by running: `git clone https://github.com/jquery/jquery.git`

Third:
 + `cd` into the jquery folder and install the development dependencies by running: `cd jquery && npm install`

Fourth: 
 + Build the the custom jQuery by running: `grunt custom:-ajax,-ajax/xhr,-ajax/script,-ajax/jsonp,-deprecated`

Fifth:
 + This will output the custom jquery file into the `dist` directory.

***

Exclude:

- ajax
- ajax/xhr
- ajax/script
- ajax/jsonp
- deprecated


Include:

- css
- css/showHide
- dimensions
- effects
- event
- event/alias
- event/focusin
- event/trigger
- offset
- wrap
- core/ready
- deferred
- exports/global
- exports/amd
- sizzle

***

Instructions derived from <http://thejackalofjavascript.com/custom-build-jquery/>

