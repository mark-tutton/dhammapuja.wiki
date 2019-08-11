+ Dependencies 
  + Building
    + [Node.js](https://docs.npmjs.com/getting-started/installing-node)
    + [Gulp.js](https://gulpjs.com/)
    + [Jekyll](https://jekyllrb.com/docs/installation/)
    + [Bundler](https://bundler.io/)

  + Site Specific
    + [jQuery](https://github.com/job-talk/dhammapuja/wiki/jQuery)
    + [Materialize](https://github.com/job-talk/dhammapuja/wiki/Materialize)


Requires:
- [Node](https://nodejs.org/en/)  
  - NPM (included with Node.js)   
    - `npm install`

- [RVM](https://rvm.io/rvm/install)  
  - bundler `gem install bundler`
    - `bundle install`

Dev scripts:
- `gulp` (launches jekyll server, browsersync, and compiles SASS & javascript)
- `gulp build` (compiles jekyll, SASS, javascript, uglifies scripts and styles, purifyCSS, and criticalCSS)
