## Fonts

Let's add another [Font-Awesome](http://fortawesome.github.io/Font-Awesome) in our project, for some fancy icons.

Add a new gem to the `Gemfile` and run `bundle`:
```ruby
gem 'font-awesome-sass'
```

Then add a new stylesheet called `fonts.css.scss`. In addition to Font Awesome, this will import a couple of Google Fonts.
```css
@import "font-awesome-sprockets";
@import "font-awesome";
@import url(http://fonts.googleapis.com/css?family=Merriweather:400,300,300italic|Oxygen:400,300,700);
```

Commit.

```shell
$ git add .
$ git commit -m "Add Font Awesome and Google font CSS."
```
