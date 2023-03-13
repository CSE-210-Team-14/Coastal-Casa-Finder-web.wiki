We divide our implementation in Containers and Components. Containers are separate, full views for a particular feature that are displayed somewhat standalone, whereas Components can be components of a page that are used to be combined to a full view. For example, the user search page is designed to consist of different components, whereas smaller views like the Sign up view, that are linked from the main view, are treated as containers.
# Application Code:
`App.js` is our main entry point for the website logic, that is called from `index.js`.
# Containers:
## Sign Up/Sign In view
`PasswordStr.js` contains the password and email check logic.
`SignUpContainer.js` contains the backend connection and calls the password and email checks for the signup form. Uses `SignUpForm.js`.
`SignUpForm.js` mostly contains the HTML for the sign up view.
`setupTests.test.js` unit tests the password check functions.
This view can both display the sign up and the sign in view, since they only differ for the password repeat field. We decided for this to not implement duplicated code.

## Landlord Overview
`listings.jsx` contains the overall view of the landlord including current listings and applications.
`listing.jsx` contains the component for a single listing.
`application.jsx` contains the component for a single application.

## Landlord Listings Detail View
`listingInfo.jsx` contains the HTML and details for a single listing, it is connected to `listing.jsx`.
`applicationInfo.jsx` contains the HTML and details for a single listing, it is connected to `application.jsx`.

## User Overview
`userView.jsx` contains the overall view of the user including current listings and a pane for additional details.
`userListing.jsx` contains the component for a single listing.
`UserListingIndividual.jsx` contains the HTML and the details for a single listing, connected to `userListing.jsx`.

# Components:
## Listings View
`InfoCard.tsx` contains the logic for a single cell in the listings table, which is set up in `App.js`.

## Listings Details View
`DetailCard.tsx` contains the HTML for the details listings view which is called from the main `App.js`.

## Header/Search Bar View
`Header.tsx` contains the HTML and state variables for the header including the search bar. It is called from the main `App.js`.

# CSS config:
` tailwind.confic.js` sets which modules can use the tailwind.css definitions.
