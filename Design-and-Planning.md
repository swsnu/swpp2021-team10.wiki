# Design and Planning   
Project Name : 'Connectoon'   
Rev.1.0. 2021-10-23 initial version   
Rev.1.1. 2021-11-09 changes on id & classname & tag names of frontend design   
Rev.1.2. 2021-11-10 changes on tags & /works/search backend api design  
Rev.1.3. 2021-11-11 changes on classname of frontend design, changes on /works/id & /works/main backend api  
Rev.1.4. 2021-11-13 adding on API - users email & username duplication check & works & tags  
Rev.1.5. 2021-11-13 changes on redundant callbacks of components   
Rev.1.6. 2021-11-17 changes on sprint manager table  
Rev.1.7. 2021-11-20 a change on API - get & post works/id/reviews/.  
Rev.1.8. 2021-11-22 changes on API - change 'image' to 'picture' in every api and 'user' to 'author' in review   
Rev.1.9. 2021-11-27 remove redundant callbacks, a change on API - post reviews/board/, post reviews/:id/like/, post reviews/:id/unlike/.  
Rev.1.10. 2021-12-02 a change on API - users/login/.   
Rev.1.11. 2021-12-14 reflect changes of callbacks and features of frontend components during development  
Rev.2.0. 2021-12-18 apply changes on API 
   
## Members   
김경서, 박재현, 이승민, 허수현   
   
## System Architecture   
![](https://user-images.githubusercontent.com/48858912/146626116-45910447-af70-4e72-9f04-bf455b6b2a77.jpg)   
   
## Model   
![](https://user-images.githubusercontent.com/48858912/146625561-0cb5f07f-932b-46e9-b67f-5922c70f5f4d.jpg)   
   
This is the structure of Django models the service will use.   
   
## View   
The UI of our project is as below.   
|\<Main page\>|\<Recommendation Page\>|
|:---:|:---:|
|![](https://ifh.cc/g/s2aUHE.jpg)|![](https://ifh.cc/g/h2nijU.png)|
|**\<Work detail page before reviewed\>**|**\<Work detail page after reviewed\>**|
|![](https://ifh.cc/g/zsgwKZ.jpg)|![](https://ifh.cc/g/tybL7R.png)|
|**\<Board page\>**|**\<Search page\>**|
|![](https://ifh.cc/g/rDSS5w.jpg)|![](https://ifh.cc/g/FjyFW7.jpg)|
|**\<Login page\>**|**\<Register page\>**|
|![](https://ifh.cc/g/iWOznd.jpg)|![](https://ifh.cc/g/DdmNdb.jpg)|
|**\<Mypage\>**|**\<Mypage Account Settings page\>**|
|![](https://ifh.cc/g/gzwNM0.jpg)|![](https://ifh.cc/g/UKceqi.jpg)|
|**\<Myreviews page\>**|
|![](https://ifh.cc/g/a0PdlZ.jpg)|   
   
Below is the interface for view design.   
![](https://ifh.cc/g/wyaIth.png)   
   
## The functionality
In every page, there is a navigation bar with ‘Connectoon’, ‘Recommendation’, ‘Board’, ‘Search’, ‘Quick Search box’, and ‘Login’ or ‘username’.   
- ‘Connectoon’ Link redirects to Main page   
- ‘Recommendation’ Link redirects to Custom recommendation page   
- ‘Board’ Link redirects to Board page   
- ‘Search’ Link redirects to Search page   
- ‘Quick Search box’ redirects to Search page when it gets input   
- ‘Login’ redirects to Login page   
- ‘username’ toggles down toggle bar. On toggle bar, there are ‘My Page’, ‘My Reviews’, ‘Logout’ buttons.    
- ’My Page’ redirects to Mypage   
- 'User Page' redirects to Userpage
- ’My Reviews’ redirects to My reviews page   
- ’Logout’ makes user log out, and redirects to Main page   
   
   
#### 1. Main page('/')   
- Show most reviewed works, top-rated works   
- When user clicks the work, it redirects to its work detail page   
   
#### 2. Work detail page('/works/:id')   
- Show WorkInfo: thumbnail, title, artist, created year, work description, webtoon link, and tags   
- If the user did not write the review,   
ㅤㅤ- Show ‘Write Review’ where user can write title, content, and scores.   
ㅤㅤㅤㅤ- The ‘confirm-button’ is disabled when at least one of the input is empty   
ㅤㅤㅤㅤ- When the user clicks ‘confirm-button’, the user’s review is uploaded   
- If the user wrote the review, show   
ㅤㅤ- By clicking edit/delete-button, user can change the review   
- Show Number of reviews, average score of reviews, and the list of ‘Detail Review’ of other users   
ㅤㅤ- The user can click like-button to any review he/she likes   
ㅤㅤ- The user can cancel the “Like” by clicking the like-button again   
   
#### 3. Search page('/search')   
- Show the input field at the top and output field at the bottom   
- Input Field:   
ㅤㅤ- The user can type in title/author in the title-or-artist input   
ㅤㅤ- The user can use GenreSearchWindow to search for the genre   
ㅤㅤㅤㅤ- The GenreTag related to the clicked GenreTag will pop up below the input box   
ㅤㅤ- The result is shown in the output field.   
   
- Output Field:   
ㅤㅤ- The user can see the result of each input: title match result, author match result, and genre match result of WorksRows will be shown below.   
   
#### 4. Custom recommendation page(‘/recommendation’)   
- Show genre-based recommendation and review-based recommendation work lists if logged in   
- Redirect to Login page if not logged in   
   
#### 5. Board page('/board')   
- Show BoardReview of recently added reviews which have Likes more than 10   
- When the user clicks the review, the user is redirected to its corresponding work page   
- The user can change the review by edit/delete-button, if he/she wrote the review
   
#### 6. Login('/login')   
- Show input boxes of email and password   
- If the information is right and user clicks the login-submit-button, it redirects to main page   
- If the user clicks register-link, user is redirected to Register page   
   
#### 7. Register page('/register)   
- Show username, email address, new password, password check inputs   
- Show image and image-add button which shows new popup to add image   
- Show input of favorite genre and ‘genre search window’   
- The user clicks submit button   
ㅤㅤ- If email & username dups are checked, inputs are not empty and pw is checked, user is registered   
ㅤㅤ- Else, alert pops up and says the reason user cannot register   
   
#### 8. Mypage('/mypage')   
- Show user’s profile image, username, email, and favorite genre tags   
- Account Setting button redirects to Account setting page   
- Shows works row of works that user has reviewed   

#### 9. Userpage('/users/:id')   
- Show other user's profile image, username, email, and favorite genre tags   
   
#### 10. Account setting page ('/mypage/account_settings')   
- Show username in input box   
- Show new password, password check inputs   
- Show image and image-add button which shows new popup to add image   
- Show input of favorite genre and ‘genre search window’   
- The user clicks submit button   
ㅤㅤ- If username dup is checked, inputs are not empty and pw is checked, user is registered   
ㅤㅤ- Else, alert pops up and says the reason user cannot modify the user data   
   
#### 11. My reviews page('/myreviews')   
- Show my boardReview of reviews user wrote   
- When the user clicks the review, the user is redirected to its corresponding work page   
- The user can edit/delete any reviews   
   
## Controller   
Below is the controller design.   
   
![](https://ifh.cc/g/1PrABf.png)   
![](https://ifh.cc/g/szHSq5.png)   
   
## Design Details   
### Frontend Design   
#### Frontend Components   
There are components and subcomponents. In the below diagram, each JSX tag specification is in a form of {id} : {component name} for normal html elements in each Component and NavBar Subcomponent. On the other hand, it is in a form of {classname} : {component name} for the rest of Subcomponents in other (sub)component and normal html elements in each Subcomponent, since subcomponents can be reused many times in same page.   
   
![](https://user-images.githubusercontent.com/48858912/146627479-c7ba2c82-f7c1-43d9-9d0c-b325adf64346.jpg)   
   
#### Frontend Relations   
![](https://user-images.githubusercontent.com/48858912/146627483-cc952018-13f4-4321-bc09-82fd8be9a1a5.jpg)   
   
#### Frontend Algorithms   
#### Components   
#### 1. App      
- link(/main): Redirect to "Main" page   
- link(/recommendation): Redirect to "Recommendation" page   
- link(/board): Redirect to "Board" page   
- link(/search): Redirect to "Search" page   
- onClickSearchGlass(), onKeyPress(): Redirect to “Search” page with text in search-input.   
- onClickLogin(): Redirect to “Login” page.   
- onClickUsername(): Show a dropdown component.   
- onClickMyReviews(): Redirect to “My Reviews” page.   
- onClickMyPage(): Redirect to “MyPage” page.   
- onClickLogout(): Logout the current logged in user and redirect to “Main” page.   
   
#### 2. Main   
- onClickWork(): Redirect to “Work Detail” page of clicked work.  
- onClickMore(): Show more works of specific topic when 'more' button is clicked.   
   
#### 3. Search    
- onSearch(): Request search result with text inputs and genre inputs.   
- onAddTag(): Add genre tag into search filter.   
- onDeleteTag(): Remove genre tag from search filter.   
- onClickWork(): Redirect to “Work Detail” page of clicked work.   
- onClickMore(): Show more works of searching topic when 'more' button is clicked.   
   
#### 4. WorkDetail     
- onClickTag(): Redirect to “Search” page and add clicked tag into search filter.   
- onClickReviewConfirm(): Post review input from WriteReview component.   
- onClickDeleteReview(): Delete the review that user wrote.   
- onClickSaveReview(): Save changes on the review that user wrote.  
   
#### 5. Board   
- onClickReview(): Redirect to “Work Detail” page of the work of clicked review.   
- onClickDeleteReview(): Delete the review that user wrote.   
- onClickSaveReview(): Save changes on the review that user wrote.  
   
#### 6. Recommendation   
- onClickWork(): Redirect to “Work Detail” page of clicked work.   
- onClickMore(): Show more works of recommendation topic when 'more' button is clicked.   
   
#### 7. Login   
- link(/register): Redirect to "Register" page   
- onClickSubmit(): Submit inputs of login-email-input and login-password-input.   
   
#### 8. Register   
- checkPasswordAccord(): Check if two password inputs accord to each other.    
- checkEmailDup(): Check if input in register-email-input is duplicated with others.   
- onCheckUsernameDup(): Check if input in register-username-input is duplicated with others.   
- onAddTag(): Add genre tag into search filter.   
- onDeleteTag(): Remove genre tag from search filter.   
- submitRegisterData(): Submit new user object.   
   
#### 9. My Reviews   
- onClickReview(): Redirect to “Work Detail” page of the work of clicked review.   
- onClickDeleteReview(): Delete the review.   
- onClickSaveReview(): Save changes on the review.  
   
#### 10. Mypage   
- onClickAccountSettings(): Redirect to “Account Settings” page.   
- onClickTag(): Redirect to “Search” page and add clicked tag into search filter.   
- onClickWork(): Redirect to “Work Detail” page of clicked work.   
- onClickMore(): Show more works that user wrote when 'more' button is clicked.   

#### 11. Userpage   
- onClickTag(): Redirect to “Search” page and add clicked tag into search filter.   
   
#### 11. AccountSettings   
- checkPasswordAccord(): Check if two password inputs accord to each other.    
- onCheckUsernameDup(): Check if input in setting-username-input is duplicated with others.   
- onAddTag(): Add genre tag into search filter.   
- onDeleteTag(): Remove genre tag from search filter.   
- submitRegisterData(): Submit edited user object.   
   
   
#### Subcomponents   
#### 1. NavBar   
- link(/main): Redirect to "Main" page   
- link(/recommendation): Redirect to "Recommendation" page   
- link(/board): Redirect to "Board" page   
- link(/search): Redirect to "Search" page   
- onClickSearchGlass(), onKeyPress(): Redirect to “Search” page with text in search-input.   
- onClickLogin(): Redirect to “Login” page.   
- onClickUsername(): Show a dropdown component.   
- onClickMyReviews(): Redirect to “My Reviews” page.   
- onClickMyPage(): Redirect to “MyPage” page.   
- onClickLogout(): Logout the current logged in user and redirect to “Main” page.   
   
#### 2. Workinfo    
- onClickTagBody(): Redirect to “Search” page and add clicked tag into search filter.   
   
#### 3. WriteReview   
- onClickConfirm(): Submit inputs of WriteReview component.   
   
#### 4. DetailReview   
- onClickLike(): Increase number of ‘likes’ of clicked review.   
- onClickUnlike(): Decrease number of ‘likes’ of clicked review.   
- onClickEdit(): Show WriteReview component of clicked review.   
- onClickDelete(): Remove selected review.   
- onClickSave(): Change object of edited review with input   
- onClickBack(): Cancel editing the review.   
   
#### 5. BoardReview   
- onClickReviewLike(): Increase number of ‘likes’ of clicked review.   
- onClickUnlike(): Decrease number of ‘likes’ of clicked review.   
- onClickEdit(): Show WriteReview component of clicked review.   
- onClickDelete(): Remove selected review.   
- onClickSave(): Change object of edited review with input   
- onClickBack(): Cancel editing the review.   
   
#### 6. TagSearchWindow   
- onClickDeleteTag(): Remove genre tag from search filter.   
- onClickAddTag(): Add genre tag into search filter.   
   
## Backend Design   
### Restful APIs   
<table class="tg">
<thead>
  <tr>
    <th class="tg-0pky">Model</th>
    <th class="tg-0pky">API</th>
    <th class="tg-0pky">GET</th>
    <th class="tg-0pky">POST</th>
    <th class="tg-0pky">PUT</th>
    <th class="tg-0lax">DELETE</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-0pky" rowspan="9">User</td>
    <td class="tg-0pky">/users/login/</td>
    <td class="tg-0pky">X</td>
    <td class="tg-0pky">Log in</td>
    <td class="tg-0pky">X</td>
    <td class="tg-0lax">X</td>
  </tr>
  <tr>
    <td class="tg-0pky">/users/</td>
    <td class="tg-0pky">X</td>
    <td class="tg-0pky">Register</td>
    <td class="tg-0pky">X</td>
    <td class="tg-0lax">X</td>
  </tr>
  <tr>
    <td class="tg-0pky">/users/logout/</td>
    <td class="tg-0pky">X</td>
    <td class="tg-0pky">Log out</td>
    <td class="tg-0pky">X</td>
    <td class="tg-0lax">X</td>
  </tr>
  <tr>
    <td class="tg-0pky">/users/{user_id}/</td>
    <td class="tg-0pky">Get specific user</td>
    <td class="tg-0pky">X</td>
    <td class="tg-0pky">X</td>
    <td class="tg-0lax">X</td>
  </tr>
  <tr>
    <td class="tg-0pky">/users/me/</td>
    <td class="tg-0pky">Get session user</td>
    <td class="tg-0pky">X</td>
    <td class="tg-0pky">Update<br>user data</td>
    <td class="tg-0lax">X</td>
  </tr>
  <tr>
    <td class="tg-0pky">/users/me/reviews/</td>
    <td class="tg-0pky">Get reviews written<br>by session user</td>
    <td class="tg-0pky">X</td>
    <td class="tg-0pky">X</td>
    <td class="tg-0lax">X</td>
  </tr>
  <tr>
    <td class="tg-0lax">/users/dup/email/</td>
    <td class="tg-0lax">X</td>
    <td class="tg-0lax">Check email duplication</td>
    <td class="tg-0lax">X</td>
    <td class="tg-0lax">X</td>
  </tr>
  <tr>
    <td class="tg-0lax">/users/dup/username/</td>
    <td class="tg-0lax">X</td>
    <td class="tg-0lax">Check username duplication</td>
    <td class="tg-0lax">X</td>
    <td class="tg-0lax">X</td>
  </tr>
  <tr>
    <td class="tg-0lax">/users/me/toggle_transfer/</td>
    <td class="tg-0lax">X</td>
    <td class="tg-0lax">Toggle want_transferred</td>
    <td class="tg-0lax">X</td>
    <td class="tg-0lax">X</td>
  </tr>
  <tr>
    <td class="tg-0lax" rowspan="6">Work</td>
    <td class="tg-0lax">/works/{work_id}/</td>
    <td class="tg-0lax">Get specific work</td>
    <td class="tg-0lax">X</td>
    <td class="tg-0lax">X</td>
    <td class="tg-0lax">X</td>
  </tr>
  <tr>
    <td class="tg-0lax">/works/{work_id}/reviews/</td>
    <td class="tg-0lax">Get reviews written<br>to specific work</td>
    <td class="tg-0lax">Post review written<br>to specific work</td>
    <td class="tg-0lax">X</td>
    <td class="tg-0lax">X</td>
  </tr>
  <tr>
    <td class="tg-0lax">/works/main/</td>
    <td class="tg-0lax">Get works which will<br>be displayed at main<br>page</td>
    <td class="tg-0lax">X</td>
    <td class="tg-0lax">X</td>
    <td class="tg-0lax">X</td>
  </tr>
  <tr>
    <td class="tg-0lax">/works/recommend/</td>
    <td class="tg-0lax">Get works which will<br>be displayed at<br>recommendation<br>page (based on<br>session user)</td>
    <td class="tg-0lax">X</td>
    <td class="tg-0lax">X</td>
    <td class="tg-0lax">X</td>
  </tr>
  <tr>
    <td class="tg-0lax">/works/search/</td>
    <td class="tg-0lax">Get works based on<br>search query<br>params</td>
    <td class="tg-0lax">X</td>
    <td class="tg-0lax">X</td>
    <td class="tg-0lax">X</td>
  </tr>
  <tr>
    <td class="tg-0lax">/works/{work_id}/image/</td>
    <td class="tg-0lax">Call image transfer ML</td>
    <td class="tg-0lax">X</td>
    <td class="tg-0lax">X</td>
    <td class="tg-0lax">X</td>
  </tr>
  <tr>
    <td class="tg-0pky" rowspan="4">Review</td>
    <td class="tg-0pky">/reviews/{review_id}/</td>
    <td class="tg-0pky">Get specific review</td>
    <td class="tg-0pky">X</td>
    <td class="tg-0pky">(PATCH) Update<br>review data</td>
    <td class="tg-0lax">Delete specific<br>review</td>
  </tr>
  <tr>
    <td class="tg-0lax">/reviews/board/</td>
    <td class="tg-0lax">Get reviews which<br>will be displayed at<br>board page</td>
    <td class="tg-0lax">X</td>
    <td class="tg-0lax">X</td>
    <td class="tg-0lax">X</td>
  </tr>  
  <tr>
    <td class="tg-0lax">/reviews/{review_id}/like/</td>
    <td class="tg-0lax">X</td>
    <td class="tg-0lax">Give likes to <br>specific review</td>
    <td class="tg-0lax">X</td>
    <td class="tg-0lax">X</td>
  </tr> 
  <tr>
    <td class="tg-0lax">/reviews/{review_id}/unlike/</td>
    <td class="tg-0lax">X</td>
    <td class="tg-0lax">Cancel<br>giving likes to <br>specific review</td>
    <td class="tg-0lax">X</td>
    <td class="tg-0lax">X</td>
  </tr>
  <tr>
    <td class="tg-0lax">Tag</td>
    <td class="tg-0lax">/tags/search/</td>
    <td class="tg-0lax">Get tags based on<br>search query<br>params</td>
    <td class="tg-0lax">X</td>
    <td class="tg-0lax">X</td>
    <td class="tg-0lax">X</td>
  </tr>
</tbody>
</table>

## Endpoint

### user

- POST /users/login/
    - Request
        
        ```json
        {
        	"email" : String,
        	"password" : String
        }
        ```
        
    - Response
        - 200 OK
            
            ```json
            { // Simple User
            	"id" : Int,
            	"username" : String,
            	"email" : String,
            	"profile_picture" : String?,
                "tags" : [
            		{ // Tag
            			"id" : Int,
            			"name" : String
            		},
            	]
            }
            ```
            
- POST /users/
    - Request
        
        ```json
        {
        	"username" : String,
        	"email" : String,
        	"password" : String (8자 이상),
        	"profile_picture" : String?,
        	"tags" : List<Int>? (tag_id)
        }
        ```
        
    - Response
        - 201 Created
            
            ```json
            { // User
            	"id" : Int,
            	"username" : String,
            	"email" : String,
            	"profile_picture" : String?
            }
            ```
            
- GET /users/{user_id}/
    - Response
        - 200 OK
            
            ```json
            { // User
            	"id" : Int,
            	"username" : String,
            	"email" : String,
            	"profile_picture" : String?
            }
            ```
            
- GET /users/me/
    - Response
        - 200 OK
            
            ```json
            { // UserInfo
            	"id" : Int,
            	"username" : String,
            	"email" : String,
            	"profile_picture" : String?,
            	"tags" : [
            		{ // Tag
            			"id" : Int,
            			"name" : String
            		},
            	]
            }
            ```
            
- GET /users/me/reviews/
    - Response
        - 200 OK
            
            ```json
            reviews: [
            	{ // Review
            		"id" : Int,
            		"title" : String,
            		"content" : String,
            		"score" : String,
            		"like" : Int,
            		"work" : { // SimpleWork
            			"id" : Int,
            			"title" : String,
            			"thumbnail_picture" : String?,
            			"platform_id" : Int,
            			"year" : Int,
            			"artist" : { // Artist
            				"id" : Int,
            				"name" : String
            			}
            		},
            		"author" : { // SimpleUser
            			"id" : Int,
            			"username" : String,
            			"email" : String,
            			"profile_picture" : String
            		}
            	},
            ]
            ```
            
- PATCH /users/me/
    - Request
        
        ```json
        {
        	"username" : String?,
        	"password" : String? (8자 이상),
        	"profile_picture" : String?,
        	"tags" : List<Int>? (tag_id)
        }
        ```
        
    - Response
        - 200 OK
        
        ```json
        { // User
        	"id" : Int,
        	"username" : String,
        	"email" : String,
        	"profile_picture" : String?,
        	"tags" : [
        		{ // Tag
        			"id" : Int,
        			"name" : String
        		},
        	]
        }
        ```
        
- POST /users/dup/email/
    - Request
        
        ```json
        {
        	"email" : String
        }
        ```
        
    - Response
        - 204 No Content
        - 400 Bad Request
- POST /users/dup/username/
    - Request
        
        ```json
        {
        	"username" : String
        }
        ```
        
    - Response
        - 204 No Content
        - 400 Bad Request

### work

- GET /works/{work_id}/
    - Response
        - 200 OK
            
            ```json
            { // Work
            	"id" : Int,
            	"title" : String,
            	"description" : String,
            	"link" : String,
            	"thumbnail_picture" : String,
            	"platform_id" : Int,
            	"year" : Int,
            	"score_avg" : Float,
            	"tags" : String[], // tag names
            	"artists" : String[], // artist names
            }
            ```
            
- GET /works/{work_id}/reviews/
    - Response
        - 200 OK
            
            ```json
            {
            	reviews : [
            		{ // Review
            			"id" : Int,
            			"title" : String,
            			"content" : String,
            			"score" : String,
            			"likes" : Int,
            			"work" : { // SimpleWork
            				"id" : Int,
            				"title" : String,
            				"thumbnail_picture" : String?,
            				"platform_id" : Int,
            				"year" : Int,
            				"artists" : String[] // artist names
            			},
            			"author" : { // SimpleUser
            				"id" : Int,
            				"username" : String,
            				"email" : String,
            				"profile_picture" : String
            			}
            		},
            	]
            }
            ```
            
- POST /works/{work_id}/reviews/
    - Request
        
        ```json
        {
        	"title" : String,
        	"content" : String,
        	"score" : String
        }
        ```
        
    - Response
        - 201 Created
            
            ```json
            { // Review
            	"id" : Int,
            	"title" : String,
            	"content" : String,
            	"score" : String,
            	"like" : Int,
            	"work" : { // SimpleWork
            		"id" : Int,
            		"title" : String,
            		"thumbnail_picture" : String?,
            		"platform_id" : Int,
            		"year" : Int,
            		"artists" : String[] // artist names
            	},
            	"author" : { // SimpleUser
            		"id" : Int,
            		"username" : String,
            		"email" : String,
            		"profile_picture" : String
            	}
            }
            ```
            
- GET /works/main/
    - Response
        - 200 OK
            
            ```json
            {
            	"worklists" : [
            		{ // WorkList
            			"title" : String,
            			"works" : [
            				{ // SimpleWork
            					"id" : Int,
            					"title" : String,
            					"thumbnail_picture" : String,
            					"platform_id" : Int,
            					"year" : Int,
            					"completion" : Bool,
            					"score_avg" : Float,
            					"artists" : String[], // artist names
            				},
            			]
            		},
            	]
            }
            ```
            
- GET /works/recommend/
    - Response
        - 200 OK
            
            ```json
            {
            	"worklists" : [
            		{ // WorkList
            			"works" : [
            				{ // SimpleWork
            					"id" : Int,
            					"title" : String,
            					"thumbnail_picture" : String,
            					"platform_id" : Int,
            					"year" : Int,
            					"completion" : Bool,
            					"score_avg" : Float,
            					"artists" : String[], // artist names
            				},
            			]
            		},
            		"title" : String,
            	]
            }
            ```
            
- GET /works/search/
    - Params
        
        ```json
        {
        	"q" : String,
        	"tags" : String
        }
        ```
        
    - Response
        - 200 OK
            
            ```json
            {
            	works: [
            		{ // Work
            			"id" : Int,
            			"title" : String,
            			"description" : String,
            			"link" : String,
            			"thumbnail_picture" : String,
            			"platform_id" : Int,
            			"year" : Int,
            			"score_avg" : Float,
            			"review_num" : Int,
            			"artists" : String[], // artist names
            		},
            	]
            }
            ```
               
- GET /works/{work_id}/image/
    - Response
        - 200 OK
            

### review

- GET /reviews/{review_id}/
    - Response
        - 200 OK
            
            ```json
            { // Review
            	"id" : Int,
            	"title" : String,
            	"content" : String,
            	"score" : String,
            	"like" : Int,
            	"work" : { // SimpleWork
            		"id" : Int,
            		"title" : String,
            		"thumbnail_picture" : String?,
            		"platform_id" : Int,
            		"year" : Int,
            		"artist" : { // Artist
            			"id" : Int,
            			"name" : String
            		}
            	},
            	"author" : { // SimpleUser
            		"id" : Int,
            		"username" : String,
            		"email" : String,
            		"profile_picture" : String
            	}
            }
            ```
            
- PUT /reviews/{review_id}/
    - Request
        
        ```json
        {
        	"title" : String?,
        	"content" : String?,
        	"score" : String?
        }
        ```
        
    - Response
        - 200 OK
            
            ```json
            { // Review
            	"id" : Int,
            	"title" : String,
            	"content" : String,
            	"score" : String,
            	"like" : Int,
            	"work" : { // SimpleWork
            		"id" : Int,
            		"title" : String,
            		"thumbnail_picture" : String?,
            		"platform_id" : Int,
            		"year" : Int,
            		"artist" : { // Artist
            			"id" : Int,
            			"name" : String
            		}
            	},
            	"author" : { // SimpleUser
            		"id" : Int,
            		"username" : String,
            		"email" : String,
            		"profile_picture" : String
            	}
            }
            ```
            
- DELETE /reviews/{review_id}/
    - Response
        - 204 No Content
- GET /reviews/board/
    - Response
        - 200 OK
            
            ```json
            reviews : [
            	{ // Review
            		"id" : Int,
            		"title" : String,
            		"content" : String,
            		"score" : String,
            		"like" : Int,
            		"work" : { // SimpleWork
            			"id" : Int,
            			"title" : String,
            			"thumbnail_picture" : String?,
            			"platform_id" : Int,
            			"year" : Int,
            			"artist" : { // Artist
            				"id" : Int,
            				"name" : String
            			}
            		},
            		"author" : { // SimpleUser
            			"id" : Int,
            			"username" : String,
            			"email" : String,
            			"profile_picture" : String?
            		},
            		"clickedLike": Boolean
            	},
            ]
            ```
- POST /reviews/{review_id}/like/
    - Response
        - 200 OK
            
            ```json
            reviews : [
            	{ // Review
            		"id" : Int,
            		"title" : String,
            		"content" : String,
            		"score" : String,
            		"like" : Int,
            		"work" : { // SimpleWork
            			"id" : Int,
            			"title" : String,
            			"thumbnail_picture" : String?,
            			"platform_id" : Int,
            			"year" : Int,
            			"artist" : { // Artist
            				"id" : Int,
            				"name" : String
            			}
            		},
            		"author" : { // SimpleUser
            			"id" : Int,
            			"username" : String,
            			"email" : String,
            			"profile_picture" : String?
            		},
            		"clickedLike": Boolean
            	},
            ]
            ```
- POST /reviews/{review_id}/unlike/
    - Response
        - 200 OK
            
            ```json
            reviews : [
            	{ // Review
            		"id" : Int,
            		"title" : String,
            		"content" : String,
            		"score" : String,
            		"like" : Int,
            		"work" : { // SimpleWork
            			"id" : Int,
            			"title" : String,
            			"thumbnail_picture" : String?,
            			"platform_id" : Int,
            			"year" : Int,
            			"artist" : { // Artist
            				"id" : Int,
            				"name" : String
            			}
            		},
            		"author" : { // SimpleUser
            			"id" : Int,
            			"username" : String,
            			"email" : String,
            			"profile_picture" : String?
            		},
            		"clickedLike": Boolean
            	},
            ]
            ```

### tag

- GET /tags/search/
    - Params
        
        ```json
        "tags" : String
        ```
        
    - Response
        - 200 OK
            
            ```json
            {
            	"tags" : [
            		{ // Tag
            			"id" : Int,
            			"name" : String,
            			"related": Array<Int>,
            			"prior": Boolean
            		},
            	]
            }
            ```
            

---

## Schemas

### SimpleUser

```json
{ // SimpleUser
	"id" : Int,
	"username" : String,
	"email" : String,
	"profile_picture" : String?
}
```

### User

```json
{ // User
	"id" : Int,
	"username" : String,
	"email" : String,
	"profile_picture" : String?,
	"tags" : [
		{ // Tag
			"id" : Int,
			"name" : String
		},
	]
}
```

### Artist

```json
{ // Artist
	"id" : Int,
	"name" : String
}
```

### SimpleWork

```json
{ // SimpleWork
	"id" : Int,
	"title" : String,
	"thumbnail_picture" : String,
	"platform_id" : Int,
	"year" : Int,
	"artist" : { // Artist
		"id" : Int,
		"name" : String
	}
}
```

### Work

```json
{ // Work
	"id" : Int,
	"title" : String,
	"description" : String,
	"link" : String,
	"thumbnail_image" : String,
	"platform_id" : Int,
	"year" : Int,
	"score_sum" : Int,
	"review_num" : Int,
	"tags" : [
		{ // Tag
			"id" : Int,
			"name" : String
		},
	],
	"artist" : { // Artist
		"id" : Int,
		"name" : String
	}
}
```

### WorkList

```json
{ // WorkList
	"title" : String,
	"works" : [
		{ // SimpleWork
			"id" : Int,
			"title" : String,
			"thumbnail_picture" : String?,
			"platform_id" : Int,
			"year" : Int,
			"artist" : { // Artist
				"id" : Int,
				"name" : String
			}
		},
	]
}
```

### Review

```json
{ // Review
	"id" : Int,
	"title" : String,
	"content" : String,
	"score" : String,
	"like" : Int,
	"work" : { // SimpleWork
		"id" : Int,
		"title" : String,
		"thumbnail_picture" : String?,
		"platform_id" : Int,
		"year" : Int,
		"artist" : { // Artist
			"id" : Int,
			"name" : String
		}
	},
	"user" : { // SimpleUser
		"id" : Int,
		"username" : String,
		"email" : String,
		"profile_picture" : String
	}
}
```

### Tag

```json
{ // Tag
	"id" : Int,
	"name" : String,
	"relates" : Tag[],
	"prior": Boolean
}
```


## Implementation plan
                 
<table>
<thead>
  <tr>
    <th>Sprint<br>Manager</th>
    <th>Page</th>
    <th>Feature</th>
    <th>Difficulties<br>(1-5)</th>
    <th>Time<br>(min)</th>
    <th>Person</th>
    <th>Challenge</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="4">2</td>
    <td>-</td>
    <td>Complete backend base settings. (models, urls, etc.)</td>
    <td>5</td>
    <td>200</td>
    <td>허수현, 이승민</td>
    <td></td>
  </tr>
  <tr>
    <td>-</td>
    <td>Complete frontend base settings.<br>(dir settings, redux, etc.)</td>
    <td>5</td>
    <td>200</td>
    <td>김경서, 박재현</td>
    <td></td>
  </tr>
  <tr>
    <td>App</td>
    <td>Each link  in nav bar redirect to each page (ex: Main =&gt; Main page)</td>
    <td>4</td>
    <td>160</td>
    <td>김경서</td>
    <td></td>
  </tr>
  <tr>
    <td>Main</td>
    <td>See recommended webtoons with comprehensive filter</td>
    <td>3</td>
    <td>120</td>
    <td>김경서</td>
    <td> </td>
  </tr>
  <tr>
    <td rowspan="8">3</td>
    <td>Register</td>
    <td>Register and redirect to Login page</td>
    <td>4</td>
    <td>160</td>
    <td>이승민</td>
    <td> Upload photo</td>
  </tr>
  <tr>
    <td>Login</td>
    <td>Log in and redirect to Main page</td>
    <td>2</td>
    <td>80</td>
    <td>이승민</td>
    <td></td>
  </tr>
  <tr>
    <td>Work detail</td>
    <td>Show work detail</td>
    <td>3</td>
    <td>120</td>
    <td>김경서</td>
    <td> </td>
  </tr>
  <tr>
    <td>Work detail</td>
    <td>Redirect to the webpage of webtoon</td>
    <td>1</td>
    <td>40</td>
    <td>김경서</td>
    <td> </td>
  </tr>
  <tr>
    <td>Work detail</td>
    <td>Add Review to work</td>
    <td>2</td>
    <td>80</td>
    <td>김경서</td>
    <td> </td>
  </tr>
  <tr>
    <td>Search </td>
    <td>Search in "Search" page </td>
    <td>5</td>
    <td>200</td>
    <td>박재현</td>
    <td> </td>
  </tr>
  <tr>
    <td>Board</td>
    <td>Show recommendation board</td>
    <td>4</td>
    <td>160</td>
    <td>허수현</td>
    <td> </td>
  </tr>
  <tr>
    <td>App</td>
    <td>User Info dropdown in nav bar</td>
    <td>2</td>
    <td>80</td>
    <td>김경서</td>
    <td>Show or hide dropdown when user moves cursor</td>
  </tr>
  <tr>
    <td rowspan="9">4</td>
    <td>My Reviews</td>
    <td>See reviews that user wrote </td>
    <td>3</td>
    <td>120</td>
    <td>허수현</td>
    <td></td>
  </tr>
  <tr>
    <td>Recommendation</td>
    <td>See recommended webtoons with user-based filter</td>
    <td>4</td>
    <td>160</td>
    <td>박재현</td>
    <td></td>
  </tr>
  <tr>
    <td> App</td>
    <td>Search with search box in nav bar</td>
    <td>3</td>
    <td>120</td>
    <td>박재현</td>
    <td> </td>
  </tr>
  <tr>
    <td>My Reviews, Work Detail</td>
    <td>Modify review </td>
    <td>2</td>
    <td>80</td>
    <td>김경서</td>
    <td></td>
  </tr>
  <tr>
    <td> My Page</td>
    <td>See My Account information</td>
    <td>3</td>
    <td>120</td>
    <td>이승민</td>
    <td></td>
  </tr>
  <tr>
    <td> Account Setting</td>
    <td>Change user data</td>
    <td>4</td>
    <td>160</td>
    <td>이승민</td>
    <td> Upload photo</td>
  </tr>
  <tr>
    <td>My Reviews, Work Detail</td>
    <td>Delete review</td>
    <td>1</td>
    <td>40</td>
    <td>김경서</td>
    <td></td>
  </tr>
  <tr>
    <td>Work Detail, Board</td>
    <td>Give 'Likes' to review</td>
    <td>1</td>
    <td>40</td>
    <td>허수현</td>
    <td></td>
  </tr>
  <tr>
    <td>Work Detail, Board</td>
    <td>Cancel 'Likes' to review</td>
    <td>1</td>
    <td>40</td>
    <td>허수현</td>
    <td></td>
  </tr>
</tbody>
</table>
   
## Testing plan   
### Unit testing   
We will use React-enzyme as a test tool for frontend unit testing. Because we implemented the frontend design with React, it will automatically test each unit and show all coverage. Also, we will use Python unit testing tool to test backend, Django for the same reason. Our test coverage goal is 90%.   
### Functional testing   
We will use React-enzyme for frontend functional testing and Python testing for backend, including mocking data. In sprint 2, we will test API about Webtoon images, searching. In sprint 3, we will test about register/login, work filtering and in sprint 4, we will test about giving likes, adding or modifying reviews by mocking.   
### Acceptance & Integration testing   
We will use Cucumber for acceptance testing for user stories, and travis CI for integration testing. All user stories written in Sprint 1 must be tested, and we will check them with Travis CI.   






