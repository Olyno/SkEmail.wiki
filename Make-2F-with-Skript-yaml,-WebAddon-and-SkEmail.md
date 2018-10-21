Here is one method you can use to make a two-factor system:

1) Code the user's login interface in html and css, putting everything in a "form", like:
```html
<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8" />
	<meta http-equiv="X-UA-Compatible" content="IE=edge">
	<title>My Website</title>
	<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/bulma/0.7.2/css/bulma.min.css">
	<script defer src="https://use.fontawesome.com/releases/v5.1.0/js/all.js"></script>
	<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.3.1/jquery.min.js"></script>
	<meta name="viewport" content="width=device-width, initial-scale=1">
</head>
<body>

<form action="/login" method="post" class="has-text-centered ltr"><br>
	<label class="label-title label">Login</label>
	<div class="field">
		<label class="label" for="login-username">Username</label>
		<div class="columns">
			<div class="column is-4 container">
				<div class="control has-icons-left">
					<input class="input is-rounded column-5" id="login-username" type="text" name="login-username" placeholder="Login">
					<span class="icon is-left">
						<i class="fas fa-user"></i>
					</span>
				</div>
			</div>
		</div>	
				
	</div>
	<div class="field">
		<label class="label" for="login-password">Password</label>
		<div class="columns">
			<div class="column is-4 container">
				<div class="control has-icons-left">
					<input class="input is-rounded" id="login-password" type="password" name="login-password" placeholder="Password">
					<span class="icon is-left">
						<i class="fas fa-lock"></i>
					</span>
				</div>
			</div>
		</div>
				
	</div>
	<div class="field">
		<button class="button is-link submit">Login</button>
	</div>
</form>
</body>
</html>
```

and save this content in a html file in "plugin/Skript/scripts" with name "login".

2) After that, code the login's back end:
```vb
open a web server on port 8080:
	get /login: #When user is on the page mywebsite/login
		if {users::%ip of event-request%} is not set: #We check if user is already connected
			send back file contents of "plugin/Skript/scripts/login.html" #If false, we show him the page
		else:
			redirect event-response to "/" #Else we redirect him to the home page

	post /login: #When user click on "login"
		set {_login::user} to event.getRequest().queryParams("login-username") #We get the username of the user
		set {_login::pass} to event.getRequest().queryParams("login-password") #We get the password of the user
		if file "plugins/Skript/scripts/%{_login::user}%.yml" exists: #We check if this user exists
			load yaml "plugins/Skript/scripts/%{_login::user}%.yml" as "plugins/Skript/scripts/%{_login::user}%.yml" #We reload the yaml
			set {_password} to yaml value "Password" from "plugins/Skript/scripts/%{_login::user}%.yml" #We get the current password of this user
			if {_password} is {_login::pass} #If both passwords are the same
				set {_ip::*} to yaml list "Ip" from "plugins/Skript/scripts/%{_user}%.yml" #We get all ip from the user's login
				loop {_ip::*}: #We check the current ip
					loop-value is ip of event-request #If the current ip is a ip already registered
					set {_ok} to true #We validate easily the login

				if {_ok} is true: #If connection is Ok:
					set {users::%ip of event-request%} to {_login::user} #We register his name as this ip
					redirect event-response to "/" #We redirect user to home page
				
				else:
					set {_email} to yaml value "Email" from "plugins/Skript/scripts/%{_login::user}%.yml" #We get the current email of this user
					set {_choices} to "abcdefghijklmnopqrstuvwxyz123456789" #We enter all possibilities to make a code
					set {_choices::*} to {_choices} split at "" #We split them
					loop 15 times: #We will get only 15 char for the code
						set {_random} to random element out of {_choices::*} #We get a random char
						set {_code} to "%{_code}%%{_random}%" #We get last code + new char
					make new email: #We create a new mail
						set subject of email to "MyWebsite - New connection" #We set the subject of the email
						set body of email to "Hey! A new ip (%ip of event-request%) wants to login. Do you accept it? Click <a href=""mywebsite/login/%{_login::user}%/%{_code}%"">here</a>" #We set the body/content of the email
						set receiver to {_email} #We set the receiver of the email
					send last email #We send the email
					set {users::%ip of event-request%} to {_code} #We register the code
					send back "A email has been sent, click on the link to login" #We explain to the user

			else:
				send back "Password incorrect" #Else we show him an error
				
		else:
			send back "Error login" #Else we show him an error

	get /login/%{_user}%/%{_code}%: #Validation's link
		if {_code} is {users::%ip of event-request%}: #If the code is the same that the code generated
			add ip of event-request to yaml list "Ip" from "plugins/Skript/scripts/%{_user}%.yml" #We add the new ip
			save yaml "plugins/Skript/scripts/%{_user}%.yml" #We save all changes
			set {users::%ip of event-request%} to {_user} #We login the user as this ip
			send back "You're now login!" #We show login message!
		else:
			clear {users::%ip of event-request%} #We clear the code
			send back "Wrong code, you must to relogin." #We ask to the user to relogin (more security)
			
```

Tada, you made a 2F with skript-yaml, webaddon and skemail!