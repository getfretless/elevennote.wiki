```shell
$ rails new elevennote -d postgresql
$ cd elevennote
$ atom Gemfile
```

Add ruby to the `Gemfile` and check the Rails version.

```ruby
ruby '2.1.2'
gem 'rails', '4.1.7'
```

```shell
$ touch .ruby-version
$ atom .ruby-version
```

Add version number to file

```
2.1.4
```

You need to re-navigate to the current directory in order for RVM to use the Ruby specified in `.ruby-version`.

```shell
$ cd .
```

Create the database.

```shell
$ bundle exec rake db:create
```

Fire up the server in a new tab, and check it in a browser.

```shell
$ bundle exec rails server
```

Now check out `http://localhost:3000` in a browser, and you should see a default Rails page.

Commit.

```shell
$ git init
$ git add .
$ git commit -m "Init"
```

Now that we've committed our basic, empty project, let's add a few gems that will make our lives easier.

_Gemfile_
```ruby
gem 'bootstrap-sass'
gem 'bcrypt', '~> 3.1.7'
group :development do
  gem 'spring'
  gem 'quiet_assets'
  gem 'better_errors'
end

group :development, :test do
  gem 'pry-rails'
end

group :staging, :production do
  gem 'rails_12factor'
end
```

Let's run Bundler to get these gems installed.

```shell
$ bundle
```

In order to actually use Bootstrap's styles, we'll need to include its stylesheets in `app/assets/stylesheets/application.css`.

_app/assets/stylesheets/application.css_
```
@import "bootstrap-sprockets";
@import "bootstrap";
```

Rename `application.css` from `.css` to `.css.scss`.

```shell
$ git mv app/assets/stylesheets/application.css app/assets/stylesheets/application.css.scss
```

Since we re-ran Bundler, restart your server and refresh the app in your web browser. If nothing appears to have broken, let's review our changes and make another commit.

```shell
$ git status
$ git diff
$ git add --all
$ git commit -m "Add Bootstrap, Rails 12factor, and Pry."
```
