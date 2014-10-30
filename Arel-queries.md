## Arel 

    users=User.arel_table
    User.where(users[:name].matches("%#{user_name}%"))


