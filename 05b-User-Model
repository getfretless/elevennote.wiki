## Solution

```shell
bin/rails g migration create_users
```

```ruby
class CreateUsers < ActiveRecord::Migration
  def change
    create_table :users do |t|
      t.string :username
      t.string :name
      t.string :password_digest
      t.timestamps
    end
  end
end
```

```ruby
class User < ActiveRecord::Base
  has_secure_password
end
```

## Extra

Add a validation to make sure the password is at least 8 characters.

```ruby
class User < ActiveRecord::Base
  has_secure_password
  validates :password, length: { minimum: 8 }
end
```

## Create the `users` table.

Migrate the database to create the new table.

```shell
bin/rake db:migrate
```
