Authors: Alanna Ivey, Lucas Hayes

---

## Purpose

Creating an account lets a customer sign in to RhytmiQ and use account-specific features. The reviewed prototype automatically assigns newly registered users the **Customer** role. An account is not required for ordinary song searching or guest requests, but the optional Priority Boost checkout is designed for registered customers.

##
<img width="1202" height="1060" alt="image" src="https://github.com/user-attachments/assets/3fd70a02-081f-47ed-b95a-fc952789bd09" />

Registration form, successful registration/dashboard, and venue selection screen. Do not include real passwords.


## Registration Steps

1. Open the website and choose **Create an Account** from the login page or navigation.
2. Enter a username, password, and password confirmation.
3. Submit the registration form.
4. If the information is valid, the account is created and the user is signed in.
5. The user is directed to the dashboard; select a venue to continue.
6. Navigate to the venue's Song Search page to explore and request music.

## Registration Checks

- The username must be available.
- Password and confirmation must match and satisfy the active Django validation rules.
- Invalid form input should be corrected before resubmission.
- Self-registered customers are assigned the **Customer** role, not the Staff or Owner role.

## After Registration

The user may select a venue, search for a song, submit a standard request, and check the request status. Only a request associated with that registered account can be considered for the existing priority checkout prototype after approval and queue placement.


---

[Login Page](https://github.com/jametel/f26-team-blue/wiki/Interface:-Login-page) | [Song Search](https://github.com/jametel/f26-team-blue/wiki/Interface:-Song-Search) | [Payment Process](https://github.com/jametel/f26-team-blue/wiki/Process:-Payment)
