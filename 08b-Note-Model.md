## Solution

_app/models/note.rb_
```ruby
class Note < ActiveRecord::Base
  belongs_to :user
end
```

_app/models/user.rb_
```ruby
class User < ActiveRecord::Base
  has_secure_password
  has_many :notes
  validates :password, length: { :minimum => 8 }
end
```

```shell
bin/rails g migration create_notes
```

```ruby
class CreateNotes < ActiveRecord::Migration
  def change
    create_table :notes do |t|
      t.string :title
      t.string :body_html
      t.string :body_text
      t.references :user, index:true
      t.timestamps
    end
  end
end
```

```shell
bin/rake db:migrate
```

Commit.

```shell
$ git add .
$ git commit -m "Add Note model"
```
