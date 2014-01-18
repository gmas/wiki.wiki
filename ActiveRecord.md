### first_or_initialize
Used to find or create a record if missing   
`GroupMember.where(:member_id => 4, :group_id => 7).first_or_initialize`