##### Sign-in

```gdscript
play_games_services.signIn()

# Callbacks:
func _on_sign_in_success(userProfile_json: String) -> void:
	var userProfile = parse_json(userProfile_json)

	# The returned JSON contains an object of userProfile info.
	# Use the following keys to access the fields
		userProfile["displayName"] # The user's display name
		userProfile["email"] # The user's email
		userProfile["token"] # User token for backend use
		userProfile["id"] # The user's id

func _on_sign_in_failed(error_code: int) -> void:
	pass

```
##### Sign out
```gdscript
play_games_services.signOut()

# Callbacks:
func _on_sign_out_success():
	pass

func _on_sign_out_failed():
	pass
```
##### Check if signed in
```gdscript
var is_signed_in: bool = play_games_services.isSignedIn()
```