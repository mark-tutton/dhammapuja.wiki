Dhammapuja uses a custom build of the [MaterializeCSS](https://github.com/Dogfalo/materialize) framework's javascript.

***

To build the custom javascript file:

First:
 + Clone the repo: `git clone https://github.com/Dogfalo/materialize.git`

Second: 
 + `cd` into the materialize repo and install the development dependencies: `cd materialize && npm install`

Third: 
 + Navigate to the `gruntfile.js`

Fourth:
 + Under the `concat > dist > src` task comment out the following sources: `          
          "js/modal.js",
          "js/materialbox.js",
          "js/tabs.js",
          "js/tooltip.js",
          "js/toasts.js",
          "js/scrollspy.js",
          "js/forms.js",
          "js/cards.js",
          "js/chips.js",
          "js/pushpin.js",
          "js/transitions.js",
          "js/scrollFire.js",
          "js/date_picker/picker.js",
          "js/date_picker/picker.date.js",
          "js/date_picker/picker.time.js",
          "js/character_counter.js",
          "js/carousel.js",
          "js/tapTarget.js",`