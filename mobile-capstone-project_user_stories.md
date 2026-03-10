# User Stories

1. Account Registration
Title: As a new user, I want to register with my email and password so that I can create a secure personal account. 
Acceptance Criteria:
  1 System must provide fields for username, email, and password.
  2 Password must be masked for security.
  3 Clicking the "Sign Up" button redirects the user to the Login or Home page. 
Story Points: 52.

2 User Login
Title: As a registered user, I want to log in with my credentials so that I can access my personal data. 
Acceptance Criteria:
  1 User can input email and password. 
  2 System validates credentials against the database. 
  3 Successful login grants access to the dashboard. 
Story Points: 33. 

3 Error Feedback
Title: As a user, I want to receive clear error messages so that I know why my login or signup attempt failed. 
Acceptance Criteria:
  1 Error message appears if fields are left blank. 
  2 Incorrect password triggers a "Login Unsuccessful" message. 
  3 Screen captures for signup_error.png and login_error.png are generated. 
Story Points: 24. 

4 Dashboard Overview (Home Screen)
Title: As a user, I want to view an overview of my data on the home screen so that I can monitor my progress at a glance. 
Acceptance Criteria:
  1 The home screen must feature a clear logo in the app header. 
  2 Key metrics (like progress or items) must be visible. 
  3 Layout must be clean and responsive. 
Story Points: 55. 

5 Detailed Item View
Title: As a user, I want to view detailed information on a selected item so that I can make informed decisions. 
Acceptance Criteria:
  1 Selecting an item from the home screen triggers a navigation event. 
  2 The detail screen displays item images, specifications, and reviews. 
  3 Navigation back to the home screen is easily accessible. 
Story Points: 56. 

6 Data Persistence
Title: As a user, I want my login state and preferences to persist across sessions so that I don't need to re-enter details every time. 
Acceptance Criteria:
  1 User remains logged in even after closing the app. 
  2 Preferences like "Dark Mode" are saved to local storage. 
  3 Data must be verifiable in the app's persistence storage. 
Story Points: 87. 

7 External API Integration
Title: As a user, I want to view real-time updates fetched from an API so that I have access to the most current information. 
Acceptance Criteria:
  1 App successfully fetches data from an external URL. 
  2 Fetched data is rendered clearly in the UI. 
  3 A loading state is shown while fetching.
Story Points: 88. 

8 Settings Menu Navigation
Title: As a user, I want to access a settings menu from any screen so that I can adjust my preferences conveniently. 
Acceptance Criteria:
  1 A settings icon is visible in the app navigation. 
  2 Menu items are categorized (e.g., Profile, Notifications). 
  3 Clicking a menu item opens the corresponding settings page. 
Story Points: 39. 

9. Settings Screen
Title: As a user, I want to enable dark mode in the settings screen so that I can reduce eye strain during nighttime usage.
Acceptance Criteria:
  1 The app offers a toggle for dark mode under an "Appearance" section.
  2 Notification preferences can be adjusted.
  3 Users can update their email and password for security.
Story Points: 5

9 System Notifications
Title: As a user, I want to receive timely notifications so that I am informed about important updates. 
Acceptance Criteria:
  1 User can configure which alerts they receive. 
  2 Test notifications can be triggered successfully. 
  3 Notifications must be visible on the mobile screen even when the app is minimized. 
Story Points: 5
