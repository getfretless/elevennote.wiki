## Cross-Origin Requests

If we want to allow 3rd party clients to use the JSON provided via JavaScript and Ajax, we need to tell the web browsers that request through the API, that it is okay to use.

Without this client developers will get errors like `XMLHttpRequest cannot load http://yoursite.com/notes.json. No 'Access-Control-Allow-Origin' header is present on the requested resource. Origin 'http://localhost' is therefore not allowed access.`

We need to enable [CORS - Cross Origin Request Sharing], by setting a few headers.

[This is a pretty good article explaining why](http://www.nczonline.net/blog/2010/05/25/cross-domain-ajax-with-cross-origin-resource-sharing/).

Since we only need this for the API, and we want it to cover the entire API, let's add a `before_action` to `API::APIController`.

__app/controllers/api/api_controller.rb__
```ruby
class API::APIController < ApplicationController
  # ...
  before_action :set_access_control_headers
  # ...
  private
  
  def set_access_control_headers
    headers['Access-Control-Allow-Origin'] = '*'
    headers['Access-Control-Allow-Methods'] = 'POST, PUT, DELETE, GET, OPTIONS'
    headers['Access-Control-Request-Method'] = '*'
    headers['Access-Control-Allow-Headers'] = 'Origin, X-Requested-With, Content-Type, Accept, Authorization'
  end
  # ...
````

Now, you should be able to access the API over Ajax with something like:

```javascript
$.get('http://yoursite.com/api/v1/notes.json?api_key=' + my_key +, function(data) {
  console.log(data);
});
```
