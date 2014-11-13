# Authentication

To let users log in, we'll first need some kind of "Sign up" form, so let's add a route and controller for new user registration registrations.

We'll use a `new` action in `UsersController`, but we'll specify the route, rather than using a resourceful route.

_config/routes.rb_
```ruby
get 'sign_up' => 'users#new', as: :sign_up
```

_app/views/layouts/application.html.erb_
```ruby
<header>
  <div class="well">
    ElevenNote
    <%= link_to 'Sign Up', new_user_path %>
  </div>
</header>
```
_app/controllers/users_controller.rb_
```ruby
class UsersController < ApplicationController
  def new
    @user = User.new
  end

  def create
    @user = User.new user_params
    if @user.save
      session[:user_id] = @user.id
      redirect_to root_url, notice: t('user.flash.create.success')
    else
      flash.now[:alert] = t('user.flash.create.failure')
      render :new
    end
  end

  private

  def user_params
    params.require(:user).permit(:username, :password, :password_confirmation)
  end
end
```
