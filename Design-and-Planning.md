Design and Planning
Project Name : 'Connectoon'
Rev.1.0. 2021-10-23 initial version
Members
김경서, 박재현, 이승민, 허수현

System Architecture
![](https://ifh.cc/g/iuLQ7u.png)

Model
![](https://ifh.cc/g/o6q6x7.jpg)

This is the structure of Django models the service will use.

View
The UI of our project is as below.

|![](https://ifh.cc/g/C3a4bZ.jpg)|![](https://ifh.cc/g/2pnXt0.png)|
|<Main page>|<Recommendation Page>|


<Work detail page before reviewed>
<Work detail page after reviewed>


<Board page>
<Search page>


<Login page
<Register page>


<Mypage>
<Mypage Account Settings page>



<Myreviews page>





Below is the interface for view design.



The functionality

In every page, there is a navigation bar with ‘Connectoon’, ‘Recommendation’, ‘Board’, ‘Search’, ‘Quick Search box’, and ‘Login’ or ‘username’.
-‘Connectoon’ Link redirects to Main page
-‘Recommendation’ Link redirects to Custom recommendation page
-‘Board’ Link redirects to Recommendation board page
-‘Search’ Link redirects to Search page
-‘Quick Search box’ redirects to Search page when it gets input
-‘Login’ redirects to Login page
-‘username’ toggles down toggle bar. On toggle bar, there are ‘My Page’, ‘My Reviews’, ‘Logout’ buttons. 
-’My Page’ redirects to Mypage
-’My Reviews’ redirects to My reviews page
-’Logout’ makes user log out, and redirects to Main page
 
Main page('/')
-Show most reviewed works, top-rated works
-When user clicks the work, it redirects to its work detail page
 
Work detail page('/works/:id')
-Show WorkInfo: thumbnail, title, artist, created year, work description, webtoon link, and tags
-If the user did not write the review,
-Show ‘Write Review’ where user can write title, content, and scores.
-The ‘confirm-button’ is disabled when at least one of the input is empty
-When the user clicks ‘confirm-button’, the user’s review is uploaded
-If the user wrote the review, show 
   -By clicking Edit/Delete button, user can change the review
-Show Number of reviews, average score of reviews, and the list of ‘Detail Review’ of other users 
 -The user can click like-button to any review he/she likes
 -The user can cancel the “Like” by clicking the like-button again
 
Search page('/search')
-Show the input field at the top and output field at the bottom
-Input Field:
   -The user can type in title/author in the title-or-artist input
   -The user can use GenreSearchWindow to search for the genre
            -The GenreTag related to the clicked GenreTag will pop up below the input box
   -The result is shown in the output field.

-Output Field:
   -The user can see the result of each input: title match result, author match result, and genre match result of WorksRows will be shown below.
 
Custom recommendation page(‘/recommendation’)
-Show genre-based recommendation WorksRow if logged in
-Redirect to Login page if not logged in
 
Recommendation board page('/board')
-Show BoardReview of recently added reviews which have Likes more than 10
   -When the user clicks see-more-button, the user can see the remaining content
   -When the user clicks the review, the user is redirected to its corresponding work page


Login('/login')
-Show input boxes of email and password
-If the information is right and user clicks the login-submit-button, it redirects to main page
-If the user clicks register-link, user is redirected to Register page

Register page('/register)
-Show username, email address, new password, password check inputs
-Show image and image-add button which shows new popup to add image
-Show input of favorite genre and ‘genre search window’
-The user clicks submit button
   -If dup checked, inputs are not empty and pw checked, user is registered
  -Else, alert pops up and says the reason user cannot register

Mypage('/mypage')
-Show user’s profile image, username, email, and favorite genre tags
-Account Setting button redirects to Account setting page
-Shows works row of works reviewed

Account setting page ('/mypage/account_settings')
-Show username in input box
-Show new password, password check inputs
-Show image and image-add button which shows new popup to add image
-Show input of favorite genre and ‘genre search window’
-The user clicks submit button
   -If dup checked, inputs are not empty and pw checked, user is registered
  -Else, alert pops up and says the reason user cannot register

My reviews page('/mypage/my_reviews')
-Show my boardReview of reviews user wrote
-User can edit/delete any reviews

Controller
Below is the controller design.




Design Details
Frontend Design
Frontend Components
There are components and subcomponents. In the below diagram, each JSX tag specification is in a form of {id} : {component name} for components and NavBar in subcomponents, and {classname} : {component name} for the rest of subcomponents since subcomponents can be reused many times in same page.

Frontend Relations


Frontend Algorithms
Components
1. App
- onClickMain(): Redirect to “Main” page.
- onTriggerSearch(): Redirect to “Search” page with text in search-input.
- onClickLogin(): Redirect to “Login” page.
- onClickUsername(): Show a dropdown component.
- onClickMyReviews(): Redirect to “My Reviews” page.
- onClickMyPage(): Redirect to “MyPage” page.
- onClickLogout(): Logout the current logged in user and redirect to “Main” page.

2. Main
-onClickWork(): Redirect to “Work Detail” page of clicked work.
-onClickWorksMore(): Show more work list if the user wants

3. Search
- onChangeTitleArtist(): Change TitleArtist value of store to text of search-title-artist-input.
- onChangeGenre(): Change Genre value of store to tags in search-genre-search-window.
- onClickTagAdd(): Add genre tag into search filter.
- onClickTagDelete(): Remove genre tag from search filter.
- onClickWork(): Redirect to “Work Detail” page of clicked work.
- onClickWorksMore(): Show more works result.

4. WorkDetail
- onClickLink(): Redirect to webtoon page.
- onClickTag(): Redirect to “Search” page and add clicked tag into search filter.
- onClickReviewConfirm(): Submit inputs of WriteReview component.
- onClickReviewMore(): Show DetailReview component of clicked review.
- onClickReviewLike(): Increase number of ‘likes’ of clicked review.
- onClickReviewEdit(): Show WriteReview component of clicked review.
- onClickReviewDelete(): Remove selected review.
- onClickReviewSave(): Change object of edited review with input
- onClickReviewBack(): Cancel editing the review.
- onScrollWorkDetail(): Scroll the window.

5. Board
- onClickWork(): Redirect to “Work Detail” page of clicked work.
- onClickReviewMore(): Show DetailReview component of clicked review.
- onClickReviewLike(): Increase number of ‘likes’ of clicked review.
- onScrollBoard(): Scroll the window.

6. Recommendation
- onClickWork(): Redirect to “Work Detail” page of clicked work.
- onClickWorksMore(): Show more recommended works.

7. Login
- onClickRegister(): Redirect to “Register” page.
- onClickSubmit(): Submit inputs of login-email-input and login-password-input.

8. Register
- onClickProfile(): Change register-profile-img.
- onClickUsernameDuplicateCheck(): Check if input in register-username-input is duplicated with others.
- onChangePassword(): Change password in store to register-password-input.
- onChangePasswordCheck(): Change password-check in store to register-password-check-input.
- onChangeGenre(): Show GenreSearchWindow component.
- onClickTagAdd(): Add genre tag into search filter.
- onClickTagDelete(): Remove genre tag from search filter.
- onClickSubmit(): Submit new user object.

9. My Reviews
- onClickWork(): Redirect to “Work Detail” page of clicked work.
- onClickReviewMore(): Show DetailReview component of clicked review.
- onClickReviewLike(): Increase number of ‘likes’ of clicked review.
- onClickReviewEdit(): Show WriteReview component of clicked review.
- onClickReviewDelete(): Remove selected review.
- onClickReviewSave(): Change object of edited review with input
- onClickReviewBack(): Cancel editing the review.

10. Mypage
- onClickTag(): Redirect to “Search” page and add clicked tag into search filter.
- onClickWork(): Redirect to “Work Detail” page of clicked work.
- onClickAccountSettings(): Redirect to “Account Settings” page.

11. AccountSettings 
- onClickProfile(): Change setting-profile-img.
- onChangePassword(): Change password in store to register-password-input.
- onChangePasswordCheck(): Change password-check in store to register-password-check-input.
- onChangeGenre(): Show GenreSearchWindow component.
- onClickTagAdd(): Add genre tag into search filter.
- onClickTagDelete(): Remove genre tag from search filter.

Subcomponents
1. NavBar
- onClickMain(): Redirect to “Main” page.
- onTriggerSearch(): Redirect to “Search” page with text in search-input.
- onClickLogin(): Redirect to “Login” page.
- onClickUsername(): Show a dropdown component.
- onClickMyReviews(): Redirect to “My Reviews” page.
- onClickMyPage(): Redirect to “MyPage” page.
- onClickLogout(): Logout the current logged in user and redirect to “Main” page.

2. WorkObject
- onClickWork(): Redirect to “Work Detail” page of clicked work.

3. WorkList
- onClickWork(): Redirect to “Work Detail” page of clicked work.
- onClickWorksMore(): Show more works.

4. Workinfo
- onClickLink(): Redirect to webtoon page.
- onClickTag(): Redirect to “Search” page and add clicked tag into search filter.

5. WriteReview
- onClickReviewConfirm(): Submit inputs of WriteReview component.

6. DetailReview
- onClickReviewMore(): Show DetailReview component of clicked review.
- onClickReviewLike(): Increase number of ‘likes’ of clicked review.
- onClickReviewEdit(): Show WriteReview component of clicked review.
- onClickReviewDelete(): Remove selected review.
- onClickReviewSave(): Change object of edited review with input
- onClickReviewBack(): Cancel editing the review.

7. BoardReview
- onClickWork(): Redirect to “Work Detail” page of clicked work.
- onClickReviewMore(): Show DetailReview component of clicked review.
- onClickReviewLike(): Increase number of ‘likes’ of clicked review.
- onClickReviewEdit(): Show WriteReview component of clicked review.
- onClickReviewDelete(): Remove selected review.
- onClickReviewSave(): Change object of edited review with input
- onClickReviewBack(): Cancel editing the review.

8. GenreSearchWindow
- onClickTagDelete(): Remove genre tag from search filter.
- onClickTagAdd(): Add genre tag into search filter.
- onChangeGenre(): Show GenreSearchWindow component.
Backend Design
Restful APIs

Model
API
GET
POST
PUT(PATCH)
DELETE
User
/users/login/
X
Log in
X
X
/users/
X
Register
X
X
/users/{user_id}/
Get specific user
X
X
X
/users/me/
Get session user
X
(PATCH) Update user data
X
/users/me/reviews/
Get reviews written by session user
X
X
X
Work
/works/{work_id}/
Get specific work
X
X
X
/works/{work_id}/reviews/
Get reviews wrtten to specific work
Create new review to specific work
X
X
/works/main/
Get works which will be displayed at main page
X
X
X
/works/recommend/
Get works which will be displayed at recommendation page (based on session user)
X
X
X
/works/search/
Get works based on search query params
X
X
X
Review
/reviews/{review_id}/
Get specific review
X
(PATCH) Update review data
Delete specific review
/reviews/board/
Get reviews which will be displayed at board page
X
X
X
Tag
/tags/search/
Get tags based on search query params
X
X
X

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
            	"profile_image" : String?
            }
            ```
            
- POST /users/
    - Request
        
        ```json
        {
        	"username" : String,
        	"email" : String,
        	"password" : String (8자 이상),
        	"profile_image" : String?,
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
            	"profile_image" : String?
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
            	"profile_image" : String?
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
            	"profile_image" : String?,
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
            			"thumbnail_image" : String?,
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
            			"profile_image" : String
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
        	"profile_image" : String?,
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
        	"profile_image" : String?,
        	"tags" : [
        		{ // Tag
        			"id" : Int,
        			"name" : String
        		},
        	]
        }
        ```
        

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
            			"like" : Int,
            			"work" : { // SimpleWork
            				"id" : Int,
            				"title" : String,
            				"thumbnail_image" : String?,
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
            				"profile_image" : String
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
            		"thumbnail_image" : String?,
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
            		"profile_image" : String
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
            					"thumbnail_image" : String,
            					"platform_id" : Int,
            					"year" : Int,
            					"artist" : { // Artist
            						"id" : Int,
            						"name" : String
            					}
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
            			"title" : String,
            			"works" : [
            				{ // SimpleWork
            					"id" : Int,
            					"title" : String,
            					"thumbnail_image" : String,
            					"platform_id" : Int,
            					"year" : Int,
            					"artist" : { // Artist
            						"id" : Int,
            						"name" : String
            					}
            				},
            			]
            		},
            	]
            }
            ```
            
- GET /works/search/
    - Params
        
        ```json
        {
        	"q" : String,
        	"tags" : List<Int>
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
            		},
            	]
            }
            ```
            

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
            		"thumbnail_image" : String?,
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
            		"profile_image" : String
            	}
            }
            ```
            
- PATCH /reviews/{review_id}/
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
            		"thumbnail_image" : String?,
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
            		"profile_image" : String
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
            			"thumbnail_image" : String?,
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
            			"profile_image" : String
            		}
            	},
            ]
            ```
            

### tag

- GET /tags/search/
    - Params
        
        ```json
        "tags" : List<Int>
        ```
        
    - Response
        - 200 OK
            
            ```json
            {
            	"tags" : [
            		{ // Tag
            			"id" : Int,
            			"name" : String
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
	"profile_image" : String?
}
```

### User

```json
{ // User
	"id" : Int,
	"username" : String,
	"email" : String,
	"profile_image" : String?,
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
	"thumbnail_image" : String,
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
			"thumbnail_image" : String?,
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
		"thumbnail_image" : String?,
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
		"profile_image" : String
	}
}
```

### Tag

```json
{ // Tag
	"id" : Int,
	"name" : String
}
```


Implementation plan
              
Sprint
Manager
Page
Feature
Difficulties
(1-5)
Time
(min)
Person
Challenge
2
-
Complete backend base settings. (models, urls, etc.)
5
200
허수현, 이승민


-
Complete frontend base settings.
(dir settings, redux, etc.)
5
200
김경서, 박재현


App
Each link  in nav bar redirect to each page (ex: Main => Main page)
4
160
김경서


Main
See recommended webtoons with comprehensive filter
3
120
김경서
 
3
Register
Register and redirect to Login page
4
160
이승민
 Upload photo
Login
Log in and redirect to Main page
2
80
이승민


Work detail
Show work detail
3
120
김경서
 
Work detail
Redirect to the webpage of webtoon
1
40
김경서
 
Work detail
Add Review to work
2
80
김경서
 
Search 
Search in "Search" page 
5
200
박재현
 
Board
Show recommendation board
4
160
허수현
 
App
User Info dropdown in nav bar
2
80
김경서
Show or hide dropdown when user moves cursor
4
My Reviews
See reviews that user wrote 
3
120
허수현


Recommendation
See recommended webtoons with user-based filter
4
160
김경서,
박재현


 App
Search with search box in nav bar
3
120
김경서, 박재현
 
My Reviews, Work Detail
Modify review 
2
80
허수현, 김경서


 My Page
See My Account information
3
120
이승민


 Account Setting
Change user data
4
160
이승민,
박재현
 Upload photo
My Reviews, Work Detail
Delete review
1
40
허수현, 김경서


Work Detail, Board
Give 'Likes' to review
1
40
허수현, 김경서


Work Detail, Board
Cancel 'Likes' to review
1
40
허수현, 김경서



 

Testing plan
Unit testing
We will use React-enzyme as a test tool for frontend unit testing. Because we implemented the frontend design with React, it will automatically test each unit and show all coverage. Also, we will use Python unit testing tool to test backend, Django for the same reason. Our test coverage goal is 90%.
Functional testing
We will use React-enzyme for frontend functional testing and Python testing for backend, including mocking data. In sprint 2, we will test API about Webtoon images, searching. In sprint 3, we will test about register/login, work filtering and in sprint 4, we will test about giving likes, adding or modifying reviews by mocking.
Acceptance & Integration testing
We will use Cucumber for acceptance testing for user stories, and travis CI for integration testing. All user stories written in Sprint 1 must be tested, and we will check them with Travis CI.






