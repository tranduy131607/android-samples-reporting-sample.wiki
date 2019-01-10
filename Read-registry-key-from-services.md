'*) Read registry value by key from window services
			https://www.techcoil.com/blog/how-to-retrieve-the-username-of-the-user-who-logged-onto-windows-from-windows-service/
			1. Get user name of current login user
				https://stackoverflow.com/questions/5218778/how-do-i-get-the-currently-logged-username-from-a-windows-service-in-net
			2. Convert username to SID
				https://stackoverflow.com/questions/1040623/convert-a-username-to-a-sid-string-in-c-net
				https://stackoverflow.com/questions/33777618/c-sharp-access-registry-of-another-user
			3. Foreach RegistryKey from HKEY_USERS(using UserSID)
				GET registry value by Name 