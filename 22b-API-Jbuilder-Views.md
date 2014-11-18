## Solution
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
json.user @note.user.name
```

## Default format


We can save ourselves from typing `respond_to :json` in every single action (since this is a JSON API...) by setting the default to 'json' like this:
```ruby
namespace :api, defaults: { format: 'json' } do
  namespace :v1 do
    resources :notes
  end
end
```

The default format also allows us to get a response from `/api/v1/notes` in addition to `/api/v1/notes.json`.

And now we can remove all `respond_to :json` calls in the API controllers.

If we load `localhost:3000/api/v1/notes.json` in a browser now, we should see our note data as well as a URL that we can click (or consume) to get to the data for each note.

Now is a good time to commit if everything is working as expected.
