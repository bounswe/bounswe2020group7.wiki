# 1. Registration Endpoint Documentation
#### BELOW YOU CAN FIND AS TEXT FORMAT, BUT FROM [**HERE**](https://github.com/bounswe/bounswe2020group7/blob/practice-app-register/practice-app/platon_api/rest_api/register/rest_api.register.register.html) A HTML FORMAT
#### DONT FORGET YOU NEED TO DONWLOAD TO VIEW HTML

___

### **DESCRIPTION**

This collection of endpoints is designed to give registration authorization. It takes necessary parameters from user and if valid it inserts into database.

#### **Endpoint /api/register**

    This script controls the registration api of PLATON_API, using django&mysql backend.
        http://localhost:8000/api/register/
        
        'GET':
            Returns a random poem using an external API as JSON
        'POST':
            Gets dictionary from body.
            JSON Format : { 'name': "",                 string, Name parameter given by user
                            'surname': "",              string, Surname parameter given by user
                            'password1': "",            string, Password1 given by user
                            'password2':"",             string, Password2 given by user to check whether Password1 is matched.
                            'e_mail':"",                string, Email parameter given by user
                            'about_me':"",              string, About me parameter given by user
                            'job_name':"",              string, one word job description
                            'forget_password_ans':"",   string, forget password answer parameter given by user
                            'field_of_study':"" }       string, field of study parameter given by user
    
* **Example Requests**
   * POST: "http://localhost:8000/api/register", content-type: "application/json"

         {
               'name' : 'burak', 'surname':'ömür', 'e_mail':'burak.omur@gmail.com', 'about_me':'a student only', 'job_name':"engineer",'forget_password_ans':"father" , 'field_of_study':"science",'password1': "123456",'password2':"123456" 
         }

   * GET: "http://localhost:8000/api/register"

         {
         }

* **Response Status Codes**
    * POST:

          HTTP_201_CREATED : If successfully inserted into database.
          HTTP_400_BAD_REQUEST : If given parameters not appropriate to insert into database.
          HTTP_403_FORBIDDEN: If some error occurred due to api/server/database.
    * GET:

          HTTP_200_OK : Supports get request and returns a random poem in body in application/json format.

#### **Endpoint /api/register/fe**

    This script controls the registration api of PLATON_API, using django&mysql backend.
        http://localhost:8000/api/register/fe
        
        'GET':
            Renders a html page that includes form and random poem.
        'POST':
            Gets dictionary from body.
            JSON Format : { 'name': "",                 string, Name parameter given by user
                            'surname': "",              string, Surname parameter given by user
                            'password1': "",            string, Password1 given by user
                            'password2':"",             string, Password2 given by user to check whether Password1 is matched.
                            'e_mail':"",                string, Email parameter given by user
                            'about_me':"",              string, About me parameter given by user
                            'job_name':"",              string, one word job description
                            'forget_password_ans':"",   string, forget password answer parameter given by user
                            'field_of_study':"" }       string, field of study parameter given by user
    
* **Using form of our known HTML it takes parameters and posts into above described endpoint.**
* **Output:**
    * Always a random poem.
    * Redirects into itself.
    * If fail to insert, it shows an error message.
___

# 2.Search Endpoint Documentation

This module makes a search in the registered users of the platform. You can give a search string and filters about the job and field of study of the user that you want to find. Also, a sorting criteria can be given as parameter. It searches and finds a list of users according to your criteria.

## Input Format

This endpoint has no POST request. So if you send a post request it will give an error. The output is the following:

    {
        "detail": "Method \"POST\" not allowed."
    }

GET request parameters:

    {   
        token = "Your token will be here!!",
        search_string = "The string that you want to search will be here",
        filter = {"job" = "job_filter", "field_of_study" = "field_of_study_filter" },
        sorting_criteria = "Sorting criteria will be here"
    }

* `token` parameter is explained in the **Authentication** part.
* `search_string` parameter can be any string that you want to search. To see all of the users give an empty string`(like search_string="" not search_string=)` as the value of this parameter. You have to give the search_string parameter.
* `filter` parameter is set of filters in the system. `job` can be any job in our system. `field_of_study` can be any string. `filter` parameter and its subparameters are not obligatory parameters. If you don' give this as a parameter system makes a search without filtering.
* `sorting_criteria`is the sorting criteria of the result list. If any parameter is given the default sorting is made according to the semantic points of the results. **name_increasing**, **name_decreasing**, **surname_increasing**, **surname_decreasing** can be given as a parameter. It sorts the result list according to the parameter given.

## Authentication

This module uses the tokens of the system for authentication. To use this endpoint, firstly register to the system with `../api/register/` endpoint and get a token using `../api/login/` endpoint. And give this token as an input to the request as:

    { 
        token = "Your token will be here!!" 
    }

## Sample Output

### Request 

> GET http://127.0.0.1:8000/api/search/?token=824514797890967718&search_string=trial&filter={"job":"student"}

### Output

    [
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        },
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        },
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        },
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        }
    ]

## Error Codes

* Token Error:

> GET http://127.0.0.1:8000/api/search/?search_string=trial&filter={"job":"student"}

    "You have to give your token"

* 3rd Party API Error:

> GET http://127.0.0.1:8000/api/search/?token=824514797890967718&search_string=trial

    "There is a problem about the 3rd party APIs that I used. Please try again!!"

* Input Error:

> GET http://127.0.0.1:8000/api/search/?token=824514797890967718&search_string=trial&filter={"job":"dent"}

    "You give your input in wrong format. Please check the API documentation for the appropriate input format!!"


    # 2.Search Endpoint Documentation

This module makes a search in the registered users of the platform. You can give a search string and filters about the job and field of study of the user that you want to find. Also, a sorting criteria can be given as parameter. It searches and finds a list of users according to your criteria.




# 3.Delete User Endpoint Documentation

This module deletes the logged in users account from the database. It returns a best seller book recommendation for the user who deleted their account.

## Input Format

This endpoint has no GET request. So if you send a get request it will give an error. The output is the following:

    {
        "detail": "Method \"GET\" not allowed."
    }

POST request parameters:

    {   
        token = "Token given by the system when you log in",
        email = "Logged in users email"
    }

* `token` parameter is explained in the **Authentication** part.
* `email` parameter is the e-mail address of yhe logged in user

## Authentication

This module uses the tokens of the system for authentication. To use this endpoint, firstly register to the system with `../api/register/` endpoint and get a token using `../api/login/` endpoint. And give this token as an input to the request as:

    { 
        token = "Token given by the system when you log in" 
    }

## Sample Output

### Request 

> POST http://127.0.0.1:8000/api/deleteuser/ -- with valid token and email

### Output

    "Not interested in research anymore? Maybe a book can help you refresh yourself.Here is a bestseller book recommendation by New York TimesWALK THE WIRE by David BaldacciThe sixth book in the Memory Man series. Decker and Jamison investigate a murder in a North Dakota town in a fracking boom."

## Error Codes

* Token Error:

> POST http://127.0.0.1:8000/api/deleteuser/ -- without token but with valid email

    "No token found."

* Mail Error:

> POST http://127.0.0.1:8000/api/deleteuser/ -- without email but with valid token

    "No e-mail address found."

* Input Error:

> POST http://127.0.0.1:8000/api/deleteuser/ -- with email and token but they do not belong to a spesific user

    "No user found."

* Input Error:

> POST http://127.0.0.1:8000/api/deleteuser/ -- with email and token but something goes wrong

    "Cannot retrieve your token or your mail at the moment, sorry."


    




# 4.Update User Endpoint Documentation

This module makes a search in the registered users of the platform. You can give a search string and filters about the job and field of study of the user that you want to find. Also, a sorting criteria can be given as parameter. It searches and finds a list of users according to your criteria.

## Input Format

This endpoint has no POST request. So if you send a post request it will give an error. The output is the following:

    {
        "detail": "Method \"POST\" not allowed."
    }

GET request parameters:

    {   
        token = "Your token will be here!!",
        search_string = "The string that you want to search will be here",
        filter = {"job" = "job_filter", "field_of_study" = "field_of_study_filter" },
        sorting_criteria = "Sorting criteria will be here"
    }

* `token` parameter is explained in the **Authentication** part.
* `search_string` parameter can be any string that you want to search. To see all of the users give an empty string`(like search_string="" not search_string=)` as the value of this parameter. You have to give the search_string parameter.
* `filter` parameter is set of filters in the system. `job` can be any job in our system. `field_of_study` can be any string. `filter` parameter and its subparameters are not obligatory parameters. If you don' give this as a parameter system makes a search without filtering.
* `sorting_criteria`is the sorting criteria of the result list. If any parameter is given the default sorting is made according to the semantic points of the results. **name_increasing**, **name_decreasing**, **surname_increasing**, **surname_decreasing** can be given as a parameter. It sorts the result list according to the parameter given.

## Authentication

This module uses the tokens of the system for authentication. To use this endpoint, firstly register to the system with `../api/register/` endpoint and get a token using `../api/login/` endpoint. And give this token as an input to the request as:

    { 
        token = "Your token will be here!!" 
    }

## Sample Output

### Request 

> GET http://127.0.0.1:8000/api/search/?token=824514797890967718&search_string=trial&filter={"job":"student"}

### Output

    [
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        },
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        },
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        },
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        }
    ]

## Error Codes

* Token Error:

> GET http://127.0.0.1:8000/api/search/?search_string=trial&filter={"job":"student"}

    "You have to give your token"

* 3rd Party API Error:

> GET http://127.0.0.1:8000/api/search/?token=824514797890967718&search_string=trial

    "There is a problem about the 3rd party APIs that I used. Please try again!!"

* Input Error:

> GET http://127.0.0.1:8000/api/search/?token=824514797890967718&search_string=trial&filter={"job":"dent"}

    "You give your input in wrong format. Please check the API documentation for the appropriate input format!!"


    # 2.Search Endpoint Documentation

This module makes a search in the registered users of the platform. You can give a search string and filters about the job and field of study of the user that you want to find. Also, a sorting criteria can be given as parameter. It searches and finds a list of users according to your criteria.




# 5.Daily News Endpoint Documentation

This module makes a search in the registered users of the platform. You can give a search string and filters about the job and field of study of the user that you want to find. Also, a sorting criteria can be given as parameter. It searches and finds a list of users according to your criteria.

## Input Format

This endpoint has no POST request. So if you send a post request it will give an error. The output is the following:

    {
        "detail": "Method \"POST\" not allowed."
    }

GET request parameters:

    {   
        token = "Your token will be here!!",
        search_string = "The string that you want to search will be here",
        filter = {"job" = "job_filter", "field_of_study" = "field_of_study_filter" },
        sorting_criteria = "Sorting criteria will be here"
    }

* `token` parameter is explained in the **Authentication** part.
* `search_string` parameter can be any string that you want to search. To see all of the users give an empty string`(like search_string="" not search_string=)` as the value of this parameter. You have to give the search_string parameter.
* `filter` parameter is set of filters in the system. `job` can be any job in our system. `field_of_study` can be any string. `filter` parameter and its subparameters are not obligatory parameters. If you don' give this as a parameter system makes a search without filtering.
* `sorting_criteria`is the sorting criteria of the result list. If any parameter is given the default sorting is made according to the semantic points of the results. **name_increasing**, **name_decreasing**, **surname_increasing**, **surname_decreasing** can be given as a parameter. It sorts the result list according to the parameter given.

## Authentication

This module uses the tokens of the system for authentication. To use this endpoint, firstly register to the system with `../api/register/` endpoint and get a token using `../api/login/` endpoint. And give this token as an input to the request as:

    { 
        token = "Your token will be here!!" 
    }

## Sample Output

### Request 

> GET http://127.0.0.1:8000/api/search/?token=824514797890967718&search_string=trial&filter={"job":"student"}

### Output

    [
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        },
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        },
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        },
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        }
    ]

## Error Codes

* Token Error:

> GET http://127.0.0.1:8000/api/search/?search_string=trial&filter={"job":"student"}

    "You have to give your token"

* 3rd Party API Error:

> GET http://127.0.0.1:8000/api/search/?token=824514797890967718&search_string=trial

    "There is a problem about the 3rd party APIs that I used. Please try again!!"

* Input Error:

> GET http://127.0.0.1:8000/api/search/?token=824514797890967718&search_string=trial&filter={"job":"dent"}

    "You give your input in wrong format. Please check the API documentation for the appropriate input format!!"


    # 2.Search Endpoint Documentation

This module makes a search in the registered users of the platform. You can give a search string and filters about the job and field of study of the user that you want to find. Also, a sorting criteria can be given as parameter. It searches and finds a list of users according to your criteria.




# 6.Joke of the Day Endpoint Documentation

This module makes a search in the registered users of the platform. You can give a search string and filters about the job and field of study of the user that you want to find. Also, a sorting criteria can be given as parameter. It searches and finds a list of users according to your criteria.

## Input Format

This endpoint has no POST request. So if you send a post request it will give an error. The output is the following:

    {
        "detail": "Method \"POST\" not allowed."
    }

GET request parameters:

    {   
        token = "Your token will be here!!",
        search_string = "The string that you want to search will be here",
        filter = {"job" = "job_filter", "field_of_study" = "field_of_study_filter" },
        sorting_criteria = "Sorting criteria will be here"
    }

* `token` parameter is explained in the **Authentication** part.
* `search_string` parameter can be any string that you want to search. To see all of the users give an empty string`(like search_string="" not search_string=)` as the value of this parameter. You have to give the search_string parameter.
* `filter` parameter is set of filters in the system. `job` can be any job in our system. `field_of_study` can be any string. `filter` parameter and its subparameters are not obligatory parameters. If you don' give this as a parameter system makes a search without filtering.
* `sorting_criteria`is the sorting criteria of the result list. If any parameter is given the default sorting is made according to the semantic points of the results. **name_increasing**, **name_decreasing**, **surname_increasing**, **surname_decreasing** can be given as a parameter. It sorts the result list according to the parameter given.

## Authentication

This module uses the tokens of the system for authentication. To use this endpoint, firstly register to the system with `../api/register/` endpoint and get a token using `../api/login/` endpoint. And give this token as an input to the request as:

    { 
        token = "Your token will be here!!" 
    }

## Sample Output

### Request 

> GET http://127.0.0.1:8000/api/search/?token=824514797890967718&search_string=trial&filter={"job":"student"}

### Output

    [
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        },
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        },
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        },
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        }
    ]

## Error Codes

* Token Error:

> GET http://127.0.0.1:8000/api/search/?search_string=trial&filter={"job":"student"}

    "You have to give your token"

* 3rd Party API Error:

> GET http://127.0.0.1:8000/api/search/?token=824514797890967718&search_string=trial

    "There is a problem about the 3rd party APIs that I used. Please try again!!"

* Input Error:

> GET http://127.0.0.1:8000/api/search/?token=824514797890967718&search_string=trial&filter={"job":"dent"}

    "You give your input in wrong format. Please check the API documentation for the appropriate input format!!"


    # 2.Search Endpoint Documentation

This module makes a search in the registered users of the platform. You can give a search string and filters about the job and field of study of the user that you want to find. Also, a sorting criteria can be given as parameter. It searches and finds a list of users according to your criteria.




# 7.Reset Password Endpoint Documentation

This module makes a search in the registered users of the platform. You can give a search string and filters about the job and field of study of the user that you want to find. Also, a sorting criteria can be given as parameter. It searches and finds a list of users according to your criteria.

## Input Format

This endpoint has no POST request. So if you send a post request it will give an error. The output is the following:

    {
        "detail": "Method \"POST\" not allowed."
    }

GET request parameters:

    {   
        token = "Your token will be here!!",
        search_string = "The string that you want to search will be here",
        filter = {"job" = "job_filter", "field_of_study" = "field_of_study_filter" },
        sorting_criteria = "Sorting criteria will be here"
    }

* `token` parameter is explained in the **Authentication** part.
* `search_string` parameter can be any string that you want to search. To see all of the users give an empty string`(like search_string="" not search_string=)` as the value of this parameter. You have to give the search_string parameter.
* `filter` parameter is set of filters in the system. `job` can be any job in our system. `field_of_study` can be any string. `filter` parameter and its subparameters are not obligatory parameters. If you don' give this as a parameter system makes a search without filtering.
* `sorting_criteria`is the sorting criteria of the result list. If any parameter is given the default sorting is made according to the semantic points of the results. **name_increasing**, **name_decreasing**, **surname_increasing**, **surname_decreasing** can be given as a parameter. It sorts the result list according to the parameter given.

## Authentication

This module uses the tokens of the system for authentication. To use this endpoint, firstly register to the system with `../api/register/` endpoint and get a token using `../api/login/` endpoint. And give this token as an input to the request as:

    { 
        token = "Your token will be here!!" 
    }

## Sample Output

### Request 

> GET http://127.0.0.1:8000/api/search/?token=824514797890967718&search_string=trial&filter={"job":"student"}

### Output

    [
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        },
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        },
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        },
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        }
    ]

## Error Codes

* Token Error:

> GET http://127.0.0.1:8000/api/search/?search_string=trial&filter={"job":"student"}

    "You have to give your token"

* 3rd Party API Error:

> GET http://127.0.0.1:8000/api/search/?token=824514797890967718&search_string=trial

    "There is a problem about the 3rd party APIs that I used. Please try again!!"

* Input Error:

> GET http://127.0.0.1:8000/api/search/?token=824514797890967718&search_string=trial&filter={"job":"dent"}

    "You give your input in wrong format. Please check the API documentation for the appropriate input format!!"


    # 2.Search Endpoint Documentation

This module makes a search in the registered users of the platform. You can give a search string and filters about the job and field of study of the user that you want to find. Also, a sorting criteria can be given as parameter. It searches and finds a list of users according to your criteria.




# 8.Translation Endpoint Documentation

This module makes a search in the registered users of the platform. You can give a search string and filters about the job and field of study of the user that you want to find. Also, a sorting criteria can be given as parameter. It searches and finds a list of users according to your criteria.

## Input Format

This endpoint has no POST request. So if you send a post request it will give an error. The output is the following:

    {
        "detail": "Method \"POST\" not allowed."
    }

GET request parameters:

    {   
        token = "Your token will be here!!",
        search_string = "The string that you want to search will be here",
        filter = {"job" = "job_filter", "field_of_study" = "field_of_study_filter" },
        sorting_criteria = "Sorting criteria will be here"
    }

* `token` parameter is explained in the **Authentication** part.
* `search_string` parameter can be any string that you want to search. To see all of the users give an empty string`(like search_string="" not search_string=)` as the value of this parameter. You have to give the search_string parameter.
* `filter` parameter is set of filters in the system. `job` can be any job in our system. `field_of_study` can be any string. `filter` parameter and its subparameters are not obligatory parameters. If you don' give this as a parameter system makes a search without filtering.
* `sorting_criteria`is the sorting criteria of the result list. If any parameter is given the default sorting is made according to the semantic points of the results. **name_increasing**, **name_decreasing**, **surname_increasing**, **surname_decreasing** can be given as a parameter. It sorts the result list according to the parameter given.

## Authentication

This module uses the tokens of the system for authentication. To use this endpoint, firstly register to the system with `../api/register/` endpoint and get a token using `../api/login/` endpoint. And give this token as an input to the request as:

    { 
        token = "Your token will be here!!" 
    }

## Sample Output

### Request 

> GET http://127.0.0.1:8000/api/search/?token=824514797890967718&search_string=trial&filter={"job":"student"}

### Output

    [
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        },
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        },
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        },
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        }
    ]

## Error Codes

* Token Error:

> GET http://127.0.0.1:8000/api/search/?search_string=trial&filter={"job":"student"}

    "You have to give your token"

* 3rd Party API Error:

> GET http://127.0.0.1:8000/api/search/?token=824514797890967718&search_string=trial

    "There is a problem about the 3rd party APIs that I used. Please try again!!"

* Input Error:

> GET http://127.0.0.1:8000/api/search/?token=824514797890967718&search_string=trial&filter={"job":"dent"}

    "You give your input in wrong format. Please check the API documentation for the appropriate input format!!"


    # 2.Search Endpoint Documentation

This module makes a search in the registered users of the platform. You can give a search string and filters about the job and field of study of the user that you want to find. Also, a sorting criteria can be given as parameter. It searches and finds a list of users according to your criteria.




# 9.Log In Endpoint Documentation

This module makes a search in the registered users of the platform. You can give a search string and filters about the job and field of study of the user that you want to find. Also, a sorting criteria can be given as parameter. It searches and finds a list of users according to your criteria.

## Input Format

This endpoint has no POST request. So if you send a post request it will give an error. The output is the following:

    {
        "detail": "Method \"POST\" not allowed."
    }

GET request parameters:

    {   
        token = "Your token will be here!!",
        search_string = "The string that you want to search will be here",
        filter = {"job" = "job_filter", "field_of_study" = "field_of_study_filter" },
        sorting_criteria = "Sorting criteria will be here"
    }

* `token` parameter is explained in the **Authentication** part.
* `search_string` parameter can be any string that you want to search. To see all of the users give an empty string`(like search_string="" not search_string=)` as the value of this parameter. You have to give the search_string parameter.
* `filter` parameter is set of filters in the system. `job` can be any job in our system. `field_of_study` can be any string. `filter` parameter and its subparameters are not obligatory parameters. If you don' give this as a parameter system makes a search without filtering.
* `sorting_criteria`is the sorting criteria of the result list. If any parameter is given the default sorting is made according to the semantic points of the results. **name_increasing**, **name_decreasing**, **surname_increasing**, **surname_decreasing** can be given as a parameter. It sorts the result list according to the parameter given.

## Authentication

This module uses the tokens of the system for authentication. To use this endpoint, firstly register to the system with `../api/register/` endpoint and get a token using `../api/login/` endpoint. And give this token as an input to the request as:

    { 
        token = "Your token will be here!!" 
    }

## Sample Output

### Request 

> GET http://127.0.0.1:8000/api/search/?token=824514797890967718&search_string=trial&filter={"job":"student"}

### Output

    [
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        },
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        },
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        },
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        }
    ]

## Error Codes

* Token Error:

> GET http://127.0.0.1:8000/api/search/?search_string=trial&filter={"job":"student"}

    "You have to give your token"

* 3rd Party API Error:

> GET http://127.0.0.1:8000/api/search/?token=824514797890967718&search_string=trial

    "There is a problem about the 3rd party APIs that I used. Please try again!!"

* Input Error:

> GET http://127.0.0.1:8000/api/search/?token=824514797890967718&search_string=trial&filter={"job":"dent"}

    "You give your input in wrong format. Please check the API documentation for the appropriate input format!!"


    # 2.Search Endpoint Documentation

This module makes a search in the registered users of the platform. You can give a search string and filters about the job and field of study of the user that you want to find. Also, a sorting criteria can be given as parameter. It searches and finds a list of users according to your criteria.




# 10.Log Out Endpoint Documentation

This module makes a search in the registered users of the platform. You can give a search string and filters about the job and field of study of the user that you want to find. Also, a sorting criteria can be given as parameter. It searches and finds a list of users according to your criteria.

## Input Format

This endpoint has no POST request. So if you send a post request it will give an error. The output is the following:

    {
        "detail": "Method \"POST\" not allowed."
    }

GET request parameters:

    {   
        token = "Your token will be here!!",
        search_string = "The string that you want to search will be here",
        filter = {"job" = "job_filter", "field_of_study" = "field_of_study_filter" },
        sorting_criteria = "Sorting criteria will be here"
    }

* `token` parameter is explained in the **Authentication** part.
* `search_string` parameter can be any string that you want to search. To see all of the users give an empty string`(like search_string="" not search_string=)` as the value of this parameter. You have to give the search_string parameter.
* `filter` parameter is set of filters in the system. `job` can be any job in our system. `field_of_study` can be any string. `filter` parameter and its subparameters are not obligatory parameters. If you don' give this as a parameter system makes a search without filtering.
* `sorting_criteria`is the sorting criteria of the result list. If any parameter is given the default sorting is made according to the semantic points of the results. **name_increasing**, **name_decreasing**, **surname_increasing**, **surname_decreasing** can be given as a parameter. It sorts the result list according to the parameter given.

## Authentication

This module uses the tokens of the system for authentication. To use this endpoint, firstly register to the system with `../api/register/` endpoint and get a token using `../api/login/` endpoint. And give this token as an input to the request as:

    { 
        token = "Your token will be here!!" 
    }

## Sample Output

### Request 

> GET http://127.0.0.1:8000/api/search/?token=824514797890967718&search_string=trial&filter={"job":"student"}

### Output

    [
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        },
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        },
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        },
        {
            "name": "Test1",
            "surname": "Test1",
            "e-mail": "test@test.com",
            "about_me": "I am a test user and I will be deleted when API is deployed!!",
            "job": "Student",
            "field_of_study": "Test Field1"
        }
    ]

## Error Codes

* Token Error:

> GET http://127.0.0.1:8000/api/search/?search_string=trial&filter={"job":"student"}

    "You have to give your token"

* 3rd Party API Error:

> GET http://127.0.0.1:8000/api/search/?token=824514797890967718&search_string=trial

    "There is a problem about the 3rd party APIs that I used. Please try again!!"

* Input Error:

> GET http://127.0.0.1:8000/api/search/?token=824514797890967718&search_string=trial&filter={"job":"dent"}

    "You give your input in wrong format. Please check the API documentation for the appropriate input format!!"


    # 2.Search Endpoint Documentation

This module makes a search in the registered users of the platform. You can give a search string and filters about the job and field of study of the user that you want to find. Also, a sorting criteria can be given as parameter. It searches and finds a list of users according to your criteria.



