# Notes

Let's add RESTful routes for notes.

_config/routes.rb_
```ruby
resources :notes
```

Create `NotesController` with `new` and `edit` actions.

_app/controllers/notes_controller.rb_
```ruby
class NotesController < ApplicationController
  def new
    @note = Note.new
  end

  def edit
    @note = Note.find params[:id]
  end
```

Create the views for `new` and `edit`, each rendering a form partial.

_app/views/notes/new.html.erb_ and _app/views/notes/edit.html.erb_
```erb
<%= render 'form' %>
```

The form partial needs to include a text field for `title` and a textarea for `body_html`.

_app/views/notes/_form.html.erb_
```erb
<%= form_for @note do |f| %>
  <p>
    <%= f.text_field :title %>
  </p>
  <p>
    <%= f.text_area :body_html %>
  </p>
  <div class="form-actions">
    <%= f.submit class: 'btn btn-default' %>
  </div>
<% end %>
```

Add `create` and `update` actions to the controller, once again using locale-based flash messages.

_app/controller/notes_controller.rb_
```ruby
def create
  @note = Note.new note_params
  if @note.save
    flash.now[:notice] = t('note.flash.create.success')
    render :edit
  else
    flash.now[:alert] = t('note.flash.create.failure')
    render :new
  end
end

def update
  @note = Note.find params[:id]
  if @note.update note_params
    flash.now[:notice] = t('note.flash.update.success')
  else
    flash.now[:alert] = t('note.flash.update.failure')
  end
  render :edit
end
```

_config/locales/en.yml_
```yaml
note:
    flash:
      create:
        success: "Your note has been created!"
        failure: "There was a problem creating your note."
      update:
        success: "Saved!"
        failure: "There was a problem saving your changes."
```

Can you create and update notes if you browse directly to the `new` and `edit` paths? Commit!

```shell
$ git add .
$ git commit -m "Create and update notes."
```
