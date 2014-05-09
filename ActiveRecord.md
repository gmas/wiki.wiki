#### first_or_initialize
Used to find or create a record if missing   
`GroupMember.where(:member_id => 4, :group_id => 7).first_or_initialize`

#### merge scope of joined model
````ruby
# in User class:
scope :not_banned, ... 
# in class that has_* User:
scope :not_orphaned,
   joins(:user).merge(User.not_banned).includes(:user)
```