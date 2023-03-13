We divide our implementation in Containers and Components. Containers are separate, full views for a particular feature that are displayed somewhat standalone, whereas Components can be components of a page that are used to be combined to a full view. For example, the user search page is designed to consist of different components, whereas smaller views like the Sign up view, that are linked from the main view, are treated as containers.

# Containers:
## Sign Up/Sign In view
`PasswordStr.js` contains the password and email check logic.
`SignUpContainer.js` contains the backend connection and calls the password and email checks for the signup form. Uses `SignUpForm.js`.
`SignUpForm.js` mostly contains the HTML for the sign up view.
`setupTests.test.js` unit tests the password check functions.
This view can both display the sign up and the sign in view, since they only differ for the password repeat field. We decided for this to not implement duplicated code.
## Landlord Overview
## Landlord Listings Detail View

# Components:
## Listings View
## Listings Details View
## Header/Search Bar View