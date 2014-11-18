## JSON API

We want to be able to get at our notes programmatically, say, through a mobile app, or to integrate with someone else's app. Rails gives you all the pieces you need to do that with a minimum of pain.

Because Rails encourages use of a RESTful pattern for resource-based controllers with standardized CRUD actions, it makes it easy to accept & return JSON, or even XML.

If you take a look back at the scaffolded `chirps_controller.rb` in [ElevenPeeps](http://github.com/getfretless/elevenpeeps), you'll notice that each of the RESTful actions has a `respond_to` block and some have `.json.jbuilder` views. If we were to make requests to say, [http://localhost:3000/chirps.json](http://localhost:3000/chirps.json), you should see a JSON response in your browser.

If viewing JSON with your web browser is something you do often, try installing [JSON Formatter](https://chrome.google.com/webstore/detail/bcjindcccaagfpapjjmafapmmgkkhgoa) if you are using Chrome for your web browser.

Let's take a look at the source in elevenpeeps for a minute to see what it is doing.

This is a pretty great feature (being able to have different responses to the same controller action/route), but if you need to have a standardized interface for 3rd-party integrations, then it is best to not have API code intermixed with our web application code.

As we go through our codebase to make future changes and enhancements, it becomes hard to keep ourselves from breaking or changing our API, or, if we can manage to make sure we never break that API (through automated tests), then we can end up with little islands of code we don't like that *have* to be there to avoid breaking the API.

Let's add a new controller *just* for the api, and since we want this to have a similar RESTful structure as the rest of our app, let's namespace it under `/api`, so `/api/notes.json` is a different action than the normal route `notes#index`.

Additionally, let's namespace it under a version number, so if we have to change this API in the future, we don't break backwards compatibility with clients that have done integrations against your older versions of the API.

Create a new route in `config/routes.rb`:
```ruby
namespace :api do
  namespace :v1 do
    resources :notes
  end
end
```

Let's add a custom inflector, since I know that Rails is going to inflect the word `api` to `Api` instead of `API`:
_config/initialisers/inflections.rb_
```ruby
inflect.acronym 'API'
```

Add the necessary folders and files to get a file at `app/controllers/api/v1/notes_controller.rb` with a basic `index` action that responds to `.json`:
```ruby
class API::V1::NotesController < ApplicationController
  def index
    @notes = Note.all
    respond_to do |format|
      format.json do
        render json: @notes.to_json
      end
    end
  end
end
```

The `to_json` method can be called on any ActiveRecord model or relation, and we just called it on a relation, to return a collection of JSON hashes inside an array.

This will also allow you to get a response from `/api/v1/notes` in addtion to `/api/v1/notes.json`.

However, because this is an API that we don't want to change, this is not a good thing to do.

Because of the `@notes.to_json` conversion that is happening, will take all column names and render them out in the response JSON objects. What if we added a migration to add, remove, or rename a column? Then the JSON output could change, which may break applications that are consuming that API.

Rails now ships by default with a gem named `jbuilder`, which makes it easier to map Ruby objects to thier JSON representation in a way, that even if we update the model, the JSON "views" won't change.

Let's add a `jbuilder` view for `api/v1#index` in `app/views/api/v1/notes/index.json.jbuilder`:
```ruby
json.array!(@notes) do |note|
  json.extract! note, :id, :title, :body_text, :body_html, :created_at, :updated_at
  json.url api_v1_note_url(note, format: :json)
end
```

Note the `json.extract!` takes the `note` object, and an array of symbols that correspond to the columns we want to display. If those columns do change, then the json may not have a value for that anymore, but it will still include the JSON key in the response with that name.

Also note the custom attribute `json.url` that I set up to link to the `_url` path for this object. This is a technique used for "disoverable" API's (sometimes called HyperMedia). This lets an API consumer load some data, and have it apparent of where you can go to get more information.

Now that the view is in place, we can remove the `render json: @notes.to_json` block to look like this:
```ruby
def index
  @notes = Note.all
  respond_to do |format|
    format.json
  end
end
```

or the shorter:
```ruby
def index
  @notes = Note.all
  respond_to :json
end
```

And our JSON should look really nice.

LAB: Like the `index` method, make a `show` method for the `api/v1/notes_controller` with a reasonable `.jbuilder` template.

SOLUTION:
_app/controllers/api/v1/notes_controller.rb_
```ruby
class API::V1::NotesController < ApplicationController

  def index
    @notes = Note.all
    respond_to :json
  end

  def show
    @note = Note.find params[:id]
    respond_to :json
  end

end
```

_app/views/api/v1/notes/show.json.jbuilder_
```ruby
json.extract! @note, :id, :title, :body_text, :body_html, :created_at, :updated_at
```

We can save ourselves from typing `respond_to :json` in every single action (since this is a JSON API...) by setting the default to 'json' like this:
```ruby
namespace :api, defaults: { format: 'json' } do
  namespace :v1 do
    resources :notes
  end
end
```

And now you can remove all `respond_to :json` calls in the api controllers.

If we load this up in the browser at `localhost:3000/api/v1/notes.json` we should see our note data, as well as an url that we can click (or consume with the API) to get to the data for each note.

## API authorization

Now that we've got that working, we need to scope the notes to the currently logged_in user.

Like we did yesterday when we built our own auth system, we want to build a method that we call in a `before_action` to check for a `current_user`, but since this is a JSON API, we can't expect to be able to save a session cookie, so we will use a `token` in its place.

Let's create a migration with `bin/rails g migration add_api_key_to_user`:
```ruby
class AddAPIKeyToUser < ActiveRecord::Migration
  def change
    add_column :users, :api_key, :string
  end
end
```

Let's for the moment assume that a user's API token is just a longish string of random stuff, kind of like a password. We've seen that `has_secure_password` creates a longish digest that looks kind of like that sort of thing.

Let's use `BCrypt` to encrypt something, because encryption is cool.
(By the way, BCrypt encryption isn't *reversible* encryption, it just creates a complex *digest* of whatever you pass it, and if you pass it the same thing twice, the digests will match, but there's no way to get the password back from the digest, unless you try all possible letter combinations to make a successfull match, which could take a very long time)

Because I don't really want to bother someone with a "setting your API key screen" right now, let's make a `before_create` action on our `User` model to set a BCrypt digest as the api key:

_app/models/user.rb_
```ruby
before_create :generate_api_key

private

def generate_api_key
  self.api_key = BCrypt::Password.create(password_digest)
end
```

Whoa, what are you doing here? I'm taking the `password_digest` (which is already a long BCrypt-generated string), and using it as the seed for a new BCrypt key, and setting it on the user when they sign up.

Now I need a way to authorize, and a way to get `current_user` in the scope of a JSON request.

We could add this to our `ApplicationController`, but then we'd be mixing our API chocolate into the main apps peanut butter, so let's make a new base controller for just the API.

_app/controllers/api/v1/api_controller.rb_
```ruby
class API::APIController < ApplicationController
  skip_before_action :verify_authenticity_token

  protected

  def authorize_api_key
    unless current_api_user.present?
      render nothing: true, status: :unauthorized
    end
  end

  private

  def current_api_user
    @current_api_user ||= User.find_by(api_key: params[:api_key]) if params[:api_key]
  end
end
```

This is going to inherit from our main ApplicationController (which, in turn, inherits from `ActionController::Base`). We could have inherited from `ActionController::Base` instead here, too, but this way we could potentially have access to any application-wide helpers we may add in the future.

We're also turning of CSRF protection for all of the API here, because it's tough to send that form authenticity token to the consumer, and have them send it back (it is doable, but outside the scope of this example).

Let's go back to our api notes_controller and change it to inherit from api_controller and check for api key on every response:
_app/controllers/api/v1/notes_controller.rb_
```
class API::V1::NotesController < API::APIController

  before_action :authorize_api_key
```

And scope all the queries for notes to the `current_api_user`:
_app/controllers/api/v1/notes_controller.rb_
```ruby
def index
  @notes = current_api_user.notes.all
end

def show
  @note = current_api_user.notes.find params[:id]
end
```

Now, if we've wired everything together correctly, we should be able to see our stuff if we pass `params[:api_key]` to all our requests.

(Many API's actually have you send the API key in a HTTP header, but let's keep things simple today).

Let's get the api_key for a user in our app, and pass that along in the request like this:

```
http://localhost:3000/api/v1/notes?api_key=some_long_api_key
```

Huzzah! (or not?!?)

We also want to be able to create notes from the API, so let's implement that action, too.
_app/controllers/api/v1/notes_controller.rb_
```ruby
def create
  note = current_api_user.notes.build note_params
  if note.save
    redirect_to api_v1_note_path(note)
  else
    render json: note.errors, status: :unprocessable_entity
  end
end
```

I'm not going to try this just yet, but create an integration that will.

## API Integration

Back in `Elevennit`, wouldn't it be nice if we could click a button, and have a post show up in our `ElevenNote`?

Let's implement a class using `HTTParty` to consume and post to the API in the Elevennit application.

First, let's add a valid API key and API base URL to `secrets.yml`
_elevennit/config/secrets.yml_
```yaml
development:
  secret_key_base: somereallylongstringthatisalreadythere
  elevennote_api_base: localhost:3000/api/v1/
  elevennote_api_key: $2a$10$longishapikey
```

Since this file in in `config`, we'll need to restart our server or console to access it.
Additionally, you may also need to run `spring stop` to get the config to reload.

_elevennit/app/models/eleven_note.rb_
```ruby
class ElevenNote
  include HTTParty
  include Singleton

  API_BASE = Rails.application.secrets.elevennote_api_base
  API_KEY = Rails.application.secrets['elevennote_api_key']

  base_uri API_BASE

  # ElevenNote.find(note_id)
  def self.find(id)
    get "/notes/#{id}?api_key=#{API_KEY}"
  end

  # post = Post.first
  # ElevenNote.create_from(post)
  def self.create_from(post)
    content = post.link.presence || post.body
    post "/notes",
      body: {
        api_key: API_KEY,
        note: {
          title: post.title,
          body_html: content
        }
      }
  end
end
```

In this class, we load the configuration from `secrets.yml`, and implement a class-method to find a note that the API key is authorized to access, and return it's JSON response as a Ruby Hash.

We've also implemented a method to send a POST request to ElevenNote's `API::V1::NotesController#create` action, also, returning the JSON response for the note created.

You may also note that this class (which I've added to `app/models` does not inherit from ActiveRecord::Base. This is because it doesn't need any of the methods or functionality that it would inherit from that class. This does not interact directly with a database table in this app. This is sometimes called a "Plain Ol' Ruby Object" or `PORO` class.

If we load up our console for `Elevennit`, we should be able to access some notes we own:
```ruby
[1] pry(main)> ElevenNote.find(1)
=> {"id"=>1,
 "title"=>"Awesome new note",
 "body_text"=>nil,
 "body_html"=>"fooooooo",
 "created_at"=>"2014-11-11T22:06:17.688Z",
 "updated_at"=>"2014-11-11T22:07:29.246Z"}
[2] pry(main)>
```

And create a new one!
```ruby
[2] pry(main)> post = Post.last
  Post Load (1.8ms)  SELECT  "posts".* FROM "posts"   ORDER BY updated_at ASC LIMIT 1
  Category Load (6.5ms)  SELECT "categories".* FROM "categories"  WHERE "categories"."id" IN (1)  ORDER BY "categories"."name" ASC
=> #<Post id: 1, title: "TIL there is something going on", link: "http://google.com", body: nil, created_at: "2014-11-13 15:27:23", updated_at: "2014-11-13 15:27:23", post_type: 0, category_id: 1, user_id: nil>
[3] pry(main)> ElevenNote.create_from(post)
=> {"id"=>9,
 "title"=>"TIL there is something going on",
 "body_text"=>"http://google.com",
 "body_html"=>"http://google.com",
 "created_at"=>"2014-11-18T20:03:53.590Z",
 "updated_at"=>"2014-11-18T20:03:53.590Z"}
```

If you flip back over to ElevenNote, you should see a new note created with the contents of the Elevennit post we just loaded.

LAB: Create a button in Elevennit to "Save to ElevenNote"
