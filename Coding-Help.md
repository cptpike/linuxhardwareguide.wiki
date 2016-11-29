## Directory Structure
  (explanation needed for different directories)

## Explanations:
### UID / User ID
The user ID that a user has on a WP server 

### GUID / Global User ID
Each user has a unique GUID accross all WP servers. If a user has accounts on several Frontend Servers (i.e. different UIDs) he can be identified by his GUID on all servers.

## Useful internal functions

### Function `lhg_get_scan_uploader_guid( $sid )`
Get GUID of the user who uploaded a scan of Session ID $sid

### Function `lhg_get_uid_from_guid( $guid )`

### Function `lhg_get_guid_from_wpuid_de( $uid )`

### Function `lhg_get_guid_from_wpuid_com( $uid )`

### Function `lhg_get_guid_from_uid( $uid )`

### Function `lhg_get_current_users_guids()`

### Function `lhg_get_karma( $uid )`

### Function `lhg_get_avatar_url_by_guid( $guid )`

### Function `lhg_get_userdata_guid( $guid )`


### Function `lhg_check_user_owns_hardware( $user_id, $post_id )`
check if user $user_id owns hardware $post_id
returns: true| false

### Function `lhg_get_donation_target_by_date($guid, $timestamp)`
check to whom user $guid wanted to donate his Karma points at $timestamp
For ($timestamp = now) corresponds to actual donation target
returns: integer 1 ... 

