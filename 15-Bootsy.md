```erb
<%= form_for @note do |f| %>
  <p>
    <%= f.text_field :title %>
  </p>
  <p>
    <%= f.bootsy_area :body_html, editor_options: { image: false, html: true } %>
  </p>
  <div class="form-actions">
    <%= f.submit class: 'btn btn-default' %>
  </div>
<% end %>
```


```ruby
Bootsy.setup do |config|
  # Default editor options
  # You can override them locally by passing an editor_options hash to bootsy_area
  config.editor_options = {
    font_styles: false,
    emphasis: true,
    lists: true,
    html: true,
    link: true,
    image: false,
    color: false
  }
```

```erb
<%= f.bootsy_area :body_html %>
```

Placeholder and autofocus

```erb
<%= form_for @note do |f| %>
  <p>
    <%= f.text_field :title, placeholder: 'Title your note', autofocus: title_autofocus?(f.object) %>
  </p>
  <p>
    <%= f.bootsy_area :body_html, placeholder: 'Just start typing...' %>
  </p>
  <div class="form-actions">
    <%= f.submit class: 'btn btn-default' %>
  </div>
<% end %>
```
