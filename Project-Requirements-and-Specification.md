**Project Abstract**

 Our platform provides overall review services on each webtoon work, and suggests customized recommendations based on user data. By gathering spreaded webtoons over various platforms and supporting detailed division in genres, users can easily search the works they want, write and share their reviews, and get consistent recommendations determined by their own review history on our platform. 

**Document Revision History**

Rev. 1.0 2021-10-16 - initial version

**Customer**

People who are interested in webtoons

- People who are interested in getting recommendation of webtoons
- People who want to write and share reviews

Webtoon creators who want to find reviews of their work

**Competitive Landscape**

Competitors are webtoon platforms and external sites which show webtoon information.

Already, several webtoon platforms provide classification with genre of work and customized recommendation function. They have good accessibility and easy UI, but the kinds of genres are not diverse and do not change. Also, customized recommendations are inconsistent and strongly related to promotion.

In addition, there are sites (for example, AndView) that collect webtoons from various platforms and provide genre-specific filtering, but they have inconvenient genre search system, and they don't have drawing-style-based recommendation feature. Also there are not much webtoons updated, and comments and scores are the main concept of the site.

On the other hand, our project implements easy-to-access and easy-to-use UIs, reviews and functions. And it improves all the above disadvantages by using systematic genre tags that, are classified in detail and related to each other. It also provides users with faster and more detailed classification than any platform or site through consistent recommendation services.

**User Stories (Acceptance Tests+Sprint)**

- Feature: See recommended webtoons with comprehensive filter in main page
    
    Actors: User
    
    Precondition: None
    
    Trigger: User accesses to main page
    
    Scenario:
    
    1. The page displays recommended webtoons by various filter
        
        ex) Most viewed works, most liked works
        
    2. If user clicks the thumbnail or title of each webtoon, the page redirects to "Work Detail" page
    
    Exceptions: None
    
    Acceptance Test:
    
    When the user accesses to Main Page without logged in
    
    Then the user should see recommended Webtoons
    
- Feature: See recommended webtoons with user-based filter in main page
    
    Actors: Logged in user
    
    Precondition: User is logged in
    
    Trigger: User accesses to main page
    
    Scenario:
    
    1. The page displays recommended webtoons by various filter (with comprehensive filter)
        
        ex) Prefered-genre based works, user-review-based works, (prefered-drawing-style based works)
        
    2. If the user clicks the thumbnail or title of each webtoon, the page redirects to "Work Detail" page
    
    Exception: None
    
    Acceptance Test:
    
    Given the user has been logged in
    
    When the user accesses to Main Page
    
    Then the user should see recommended webtoons based on user data
    
- Feature: See recommended webtoons with user-based filter in "Custom Recommendation" page
    
    Actors: Logged in user
    
    Precondition: User is logged in
    
    Trigger: User accesses to "Custom Recommendation" Page
    
    Scenario:
    
    1. The page displays recommended webtoons based on user data (compare to main page, there is no recommendation with comprehensive filter)
        
        ex) Prefered-genre based works, User-review-based works, Prefered-drawing-style based works
        
    2. If the user clicks the thumbnail or title of each webtoon, the page redirects to "Work Detail" page
    
    Exception: If the user didn't even review, save prefered genre, save prefered drawing style and etc., show there is no recommendation and guide them to review, save preference and etc.
    
    Acceptance Test:
    
    Given the user has been logged in
    
    When the user accesses to "Custom Recommendation" page
    
    Then the user should see recommended webtoons based on user data
    
- Feature: User Info dropdown in any page
    
    Actors: Logged in user
    
    Precondition: User is logged in
    
    Trigger: User clicks username which is on top right of the page
    
    Scenario:
    
    Dropdown shows various menus in simple square box vertically
    
    1. My Page
        1. If the user clicks it, the page redirects to "My Page" page
    2. My Reviews
        1. If the user clicks it, the page redirects to "My Reviews" page
    3. Logout
        1. If the user clicks it, logout user and the page redirects to main page
    
    Exception: None
    
    Acceptance test: 
    
    Given the user has been logged in
    
    When the user clicks username which is on top right of the page
    
    Then the user will see user info dropdown
    
- Feature: See My Account information in "My Page" page
    
    Actors: Logged in user
    
    Precondition: User is logged in
    
    Trigger: User clicks 'My page' in user info dropdown
    
    Scenario:
    
    1. The page displays user info
        1. User profile Image
        2. User name
        3. Favorite genres
        4. 'Account setting' button
        5. Works that user reviewed
    2. If the user clicks 'Account setting' button, the page redirects to "Account Setting" page
    
    Exception:
    
    1. If the user doesn't have profile image, show dummy image.
    2. If the user doesn't have favorite genres, show appropriate text that can guide user to set favorite genres.
    3. If the user doesn't wrote any review, show appropriate text that can guide user to review anything.
    
    Acceptance test:
    
    Given the user has been logged in
    
    When the user clicks 'My Page' in User info dropdown
    
    Then the user will see "My Page" page
    
- Feature: Change user data in "Account Setting" page
    
    Actors: Logged in user
    
    Precondition: User is logged in
    
    Trigger: User clicks 'account setting' button in "My Page" page
    
    Scenario: 
    
    1. The user changes one's username
        1. The user can check one's change username is not duplicated
    2. The user changes one's profile image
    3. The user changes one's password
        1. If the user changed one's password, user also has to fill out the password check
    4. The user changes one's favorite genre
        1. The user can add favorite genre by search and click specific genre
        2. The user can delete favorite genre by click 'X' in each genre box
    5. The user confirms one's change point by click 'confirm' button
    
    Exception:
    
    1. The user clicks 'confirm' button before checking if username is duplicated
    2. The user clicks 'confirm' button even if username is duplicated
    3. The user clicks 'confirm' button before match password and password check after changed password
    4. The user clicks 'confirm' button if password or username is blank
    
    Acceptance test:
    
    Given the user has changed elements that user want
    
    When the user clicks 'confirm' button
    
    Then the user should see "Account data changed".
    
- Feature: See reviews that user wrote in "My Reviews" page
    
    Actors: Logged in user
    
    Precondition: User is logged in
    
    Trigger: User clicks 'My Reviews' in user info dropdown
    
    Scenario:
    
    1. The page displays reviews that the user logged in he/she has wrote
    2. If the user clicks the thumbnail or title of each webtoon, the page redirects to "Work Detail" page
    
    Exception: 
    
    1. If the user don't wrote any review, show appropriate text that can guide user to review anything.
    
    Acceptance test:
    
    Given the user has been logged in
    
    When the user click 'My Review' in user info dropdown
    
    Then the user will see "My Reviews" page
    
- Feature: Modify review in "My Reviews" page
    
    Actors: Logged in user
    
    Precondition: User is logged in and in My Reviews page
    
    Trigger: User clicks edit button on specific Review
    
    Scenario:
    
    1. The page turns the fixed, unmodifiable review into modifiable input
    2. The page also shows ‘save’, ‘back’ button
    3. The user modifies the score/title/content one wants
    4. The user clicks 'save' button to save, 'back' button to go back
    
    Exception:
    
    1. User clicks 'save' button before change anything
    2. User clicks 'save' button with blank title or blank content
    3. User clicks 'back' button with one or more changes
    
    Acceptance test:
    
    Given the user has changed elements that user want
    
    When the user clicks 'confirm' button
    
    Then the user should see "Review Changed"
    
- Feature: Delete review in "My Reviews" page
    
    Actors: Logged in user
    
    Precondition: User is logged in and in "My Reviews" page
    
    Trigger: User clicks 'delete' button on specific review
    
    Scenario:
    
    1. The alert pops up "Do you really want to delete?”
    2. The user clicks “yes” in the alert
    3. The review is deleted in DB
    
    Exception: None
    
    Acceptance test:
    
    Given the user want to delete review
    
    When the user clicks 'yes' button in confirm window
    
    Then the user should see "Review Deleted"
    
- Feature: Search with top search box in any page
    
    Actors: User
    
    Precondition: None
    
    Trigger: User types text in the top search box and click a search button
    
    Scenario:
    
    feature
    
    1. The page shows two search boxes, one is title/artist search box filled with the typed text, and the other is empty genre search box.
    2. Results appear under the search boxes and tags. They will be sorted in order of popularity. First, the works whose title includes the text will be shown. And the works whose artist name contains the text will be shown under them.
    
    Exceptions: None
    
    Acceptance Test:
    
    Given the user want to search works
    
    When the user fills out the top search box on any page and click the search button
    
    Then the user should see the result fits the search condition on "Search" page
    
- Feature: Search in "Search" page
    
    Actors: User
    
    Precondition: None
    
    Trigger: User clicks the "Search"
    
    Scenario:
    
    feature
    
    1. The page shows two empty search boxes, one is for title, and the other is for genre tag. User can type text to search works. And search result under the boxes shows all works without any condition.
    2. If the user types text in the genre search box, genre tags contain the text will be shown under the box. Whenever the user clicks some genre tag, it moves to inside the genre search box. And the text will be disappeared.
    3. The user can click the delete button on each genre tag to exclude it.
    4. If there is at least one tag in the genre search box, several tags related with the tag will be shown under the box. The user can click them to add to search condition, or type new genre text to search other tags.
    5. Search results appear under the search boxes and tags. They will be sorted in order of popularity. First, the works whose title includes the text will be shown. And the works whose artist name contains the text will be shown under them. Both two results must include all clicked tags. If there is no result that satisfies this condition, nothing will be shown.
    
    Exceptions: None
    
    Acceptance Test:
    
    Given the user want to search works
    
    When the user fills out the search boxes
    
    Then the user should see the result fits search condition
    
- Feature: Register
    
    Actors: Not registered user
    
    Precondition: User is not registered, and should be at the "Log In" page. 
    
    Trigger: User clicks the 'Register' link
    
    Scenario: 
    
    1. The page displays register form, which contains email, password, and username input. 
    2. The user fills out the form, and clicks 'Submit' button. 
    3. The user account information will be created and saved in DB. 
    4. Success message "Account Created" pops up, and the page redirects to "Log In" page.
    
    Exceptions: The user doesn't fill out all information inputs. System such as backend or DB system is down. 
    
    Acceptance Test:
    
    Given that the user has filled out all the necessary inputs
    
    When the user clicks 'Submit' button
    
    Then a new user account should be created and the user should see the success message
    
- Feature: Log in
    
    Actors: Not logged in user
    
    Precondition: User is not logged in
    
    Trigger: User clicks the 'Log In' button, which is at the top right of every page. 
    
    Scenario:
    
    1. The page displays login form, which contains email and password input. 
    2. The user fills out the form, and clicks 'Submit' button. 
    3. The user is logged in, and the page redirects to main page.
    4. The user can see the text of 'Log In' button is replaced with his/her username. 
    
    Exceptions: The user doesn't fill out all necessary inputs. 
    
    Acceptance Test:
    
    Given that the user has filled out all the necessary inputs
    
    When the user clicks 'Submit' button
    
    Then a user is logged in and the user can see his/her username on the button which was 'Log In' button. 
    
- Feature: Show recommendation board in "Recommendation Board" page
    
    Actors: User
    
    Precondition: None
    
    Trigger: User clicks the “Recommendation Board”
    
    Scenario:
    
    1. The page lists a review sorted received 'Likes'
        1. Each review contains Work title, Review title, author, and the content
        2. When the number of 'Likes' is over 10, the most recent review comes to the top.
    2. If the user clicks each Review, the page redirects to "Work Detail" page
    
    Exceptions: None
    
    Acceptance Test:
    
    Given the user clicks recommendation board
    
    When the user sees the list of reviews
    
    Then the user should see it by recently sorted, when there is more than 10 'Likes'
    
- Feature: Show work detail in "Work Detail" page
    
    Actors: User
    
    Precondition: None
    
    Trigger: User clicks a work
    
    Scenario:
    
    1. The page displays Title, author, description, platform, webpage of the work, genre tags, reviews, average score, likes of the reviews
    2. The page also displays input(title, content, score) where user can write reviews and ‘confirm’ button.
    
    Exceptions: None
    
    Acceptance Test:
    
    Given the user clicks a work from any page
    
    When the user sees the information and reviews of the work
    
    Then the user should see all the information(title, author, description, platform, webpage, genre tag, reviews, average score of reviews, input format(title, content, score)).
    
- Feature: Redirect to the webpage of webtoon
    
    Actors: User
    
    Precondition: User is in the "Work Detail" page
    
    Trigger: User clicks the ‘webtoon link’ button of the "Work Detail" page
    
    Scenario:
    
    1. The user clicks ‘webtoon link’ in the "Work Detail" page.
    2. The page redirects to the webtoon link of webtoon.
    
    Exceptions: None
    
    Acceptance Test:
    
    Given the user is in the work Detail page
    
    When the user clicks ‘webtoon link’ button
    
    Then The page redirects to the webpage of the webtoon
    
- Feature: Give 'Likes' to review
    
    Actors: Logged in user
    
    Precondition: User has to be logged in
    
    Trigger: User clicks 'Like' button to a review
    
    Scenario:
    
    1. The user sees the review one likes.
    2. The user clicks the 'Like' button.
    3. The number of 'Likes' increases by one.
    
    Exceptions:
    
    1. The user already clicked 'Like' button
    2. The user clicks 'Like' button without logging in
    
    Acceptance Test
    
    Given The user sees the review one likes 
    
    When The user clicks the 'Like' button
    
    Then The number of 'Likes' increases by one
    
- Feature: Cancel 'Likes' to review
    
    Actors: Logged in user
    
    Precondition: User is logged in, the user gave 'Likes' to a review
    
    Trigger: User clicks 'Like' button to a review
    
    Scenario: 
    
    1. The user sees the review one already gave 'Like' to
    2. The user clicks the 'Like' button
    3. The number of 'Likes' decreases by one.
    
    Exceptions:
    
    1. The user did not already give 'Likes'
    2. The user clicks 'Like' button without logging in
    
    Acceptance Test
    
    Given The user sees the review one already gave 'Like' 
    
    When The user clicks the 'Like' button
    
    Then The number of 'Likes' decreases by one
    
- Feature: Add review in "Work Detail" page
    
    Actors: User
    
    Precondition: User is in the wanted “Work detail” page, the user has to be registered and logged in
    
    Trigger: (Auto) If preconditions met
    
    Scenario:
    
    1. The user write reviews of the work
    2. Confirm button is clicked
    3. The review is added in DB
    4. The review is fixed in the writing part of the review input.
    
    Exceptions:
    
    1. The user does not fill out all fields to create review
    2. The user clicks ‘confirm’ button without logging in
    
    Acceptance Test:
    
    Given the user has fill out all the required fields to create the review
    
    When the user clicks on the 'confirm' button
    
    Then the user should see “your review has been uploaded”
    
- Feature: Modify review in "Work Detail" page
    
    Actors: Logged in user
    
    Precondition: User is logged in, the user wrote review to the "Work Detail" page
    
    Trigger: User clicks 'modify' button of one’s review
    
    Scenario:
    
    1. The page turns the fixed, unmodifiable review into modifiable input
    2. The page also shows ‘save’, ‘back’ button
    3. The user modifies the score/title/content one wants
    4. The user clicks 'save' button to save, 'back' button to go back
    
    Exceptions:
    
    1. The user does not modify and save
    2. One of the input is empty
    3. The user goes back even one modified(alert)
    
    Acceptance Test
    
    Given the user wrote the review of the work, the user clicks 'Modify' button
    
    When the user modifies input, clicks 'save' or 'back' button
    
    Then the review is modified
    
- Feature: Delete Review in "Work Detail" page
    
    Actors: Logged in user
    
    Precondition: User is logged in, the user wrote review to the "Work Detail" page
    
    Trigger: User clicks 'delete' button of one’s review
    
    Scenario:
    
    1. The alert pops up "Do you really want to delete?”
    2. The user clicks “yes” in the alert
    3. The review is deleted in DB
    
    Exceptions: None
    
    Acceptance Test
    
    Given the user wrote the review of the work, the user clicks 'delete' button
    
    When the user clicks “yes” in alert
    
    Then the review is deleted
    

Sprint discussion schedule

1. Sprint 2
    
    Feature: See recommended webtoons with comprehensive filter in main page
    
    Feature: Show recommendation board in "Recommendation Board" page
    
    Feature: Show work detail in "Work Detail" page
    
    Feature: Search with top search box in any page
    
    Feature: Search in "Search" page
    
    Feature: User Info dropdown in any page
    
    Feature: Redirect to the webpage of webtoon
    
    Simple UI design
    

1. Sprint 3
    
    Feature: See My Account information in "My Page" page
    
    Feature: Change user data in "Account Setting" page
    
    Feature: Register
    
    Feature: Log in
    
    Feature: See recommended webtoons with user-based filter in main page
    
    Feature: See recommended webtoons with user-based filter in "Custom Recommendation" page
    

1. Sprint 4
    
    Feature: See reviews that user wrote in "My Reviews" page
    
    Feature: Modify review in "My Reviews" page
    
    Feature: Delete review in "My Reviews" page
    
    Feature: Give 'Likes' to review
    
    Feature: Cancel 'Likes' to review
    
    Feature: Add review in "Work Detail" page
    
    Feature: Modify review in "Work Detail" page
    
    Feature: Delete Review in "Work Detail" page
    

**User Interface Requirements**

![1.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1b5df9fc-beed-4d82-a9e8-dc3e094e1316/1.png)

![2.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/332856bb-a892-4e22-aea4-6e17e570cdc6/2.png)

![3.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/79c2c7be-e924-4d61-bf4f-2d2042fc390a/3.png)

![4.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/84301fb3-4bde-42f4-a882-b5f4b95847ff/4.png)

![5.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/74752d46-4c2b-4325-88d1-18400d767072/5.png)

![6.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/20e1d611-c18b-45ff-8fa6-f40e9072851c/6.png)

![7.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8c735950-1d5f-438a-9983-c4c51f845a9b/7.png)

![8.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/590b2486-692e-4f86-97f3-30736eaf86a1/8.png)

![9.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/581f45e9-05a8-48bd-9c30-df7dbe91438c/9.png)

![10.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/84b6530a-faaa-4c64-90b5-56ef43f5c157/10.png)

![11.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2a29c834-1f40-448d-9d5e-3de3ab807e37/11.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c0011e2c-4ed1-4dad-9c5d-de7cca96eb58/Untitled.png)