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

Now this will set the correct headers, however, some JavaScript clients will perform a "preflight" of the request with the `OPTIONS` HTTP method (which is usually not used in a normal Rails project).

Rails' RESTful route declarations (like `resources :users`), won't create route entries for OPTIONS method requests, so we need to either add them to each resource that can be accessed or, since this is an API, write a blanket route to cover everything under `/api/`. Add this line to the `routes.rb` file:

_config/routes.rb_

```ruby
  match '/api/*path' => 'api/api#preflight', via: [:options]
```

And add a public method to `api_controller.rb` to serve a 200 response, no matter what. Our app doesn't really need or support OPTIONS, but we need to conform to the spec. Since we don't actually need the body of the response, just a message saying "we got your message ok".

_app/controllers/api/api_controller.rb_

```ruby
  def preflight
    head :ok
  end
```

Now, you should be able to access the API over Ajax with something like:

```javascript
$.get('http://yoursite.com/api/v1/notes.json?api_key=' + my_key +, function(data) {
  console.log(data);
});
```
