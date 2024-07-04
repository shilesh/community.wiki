Welcome to the community wiki!

# Models
* members 
 > [ id, name(string), mobile(string, uniq), blood_group(string) ] -> All mandatory except blood_group
* family_members 
 > [ id, name(string), mobile(string), blood_group(string) ] -> All mandatory except blood_group, mobile no can repeat, parent's
* addresses 
 > [id, member_id, type, permanent, communication, permanent_zip, communication_zip] -> member_id is either of member OR family member
* locations 
 > [id, member_id, type, lat, lng] -> member_id is either of member OR family member, lat, lng from communication address
* admins 
 > [ id, name, mobile, password_digest ]


