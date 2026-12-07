# Login investigation

## Password-box attack

Write after each label. For "Input tested," copy exactly what you typed in the password box. For "First flag," copy the whole `CTF{...}` message, including the braces.

Input tested:
username: bob
password: ' OR '1'='1

Why it worked:
The OR condition is always true because 1 equals 1, so the password boolean will return true. 

First flag:

CTF{single_quotes_are_a_skeleton_key}

## Admin attack

Paste just the username on the empty line between the triple backticks.

```text
admin'--

```

Why it worked:
The quote closes the username string, and -- comments out the password condition. 

Admin flag:
CTF{a_dash_dash_walked_past_the_password}

## Repair

What changed in ctf_target.py, and why does it stop both attacks?
