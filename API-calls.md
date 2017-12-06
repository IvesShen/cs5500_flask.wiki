## General information

Unless otherwise stated, the response and request context data is in `json`

- Ping to check hello world index:  
	any /

## Users

- Login user to get token: **all other operations are based on the authorization of token.**

>      GET /login

       User information needs to be sent as a json. name and password are necessary

       example json: {"name": "admin", "password":"admin"}

       {"name": "admin", "password":"admin"} is also the default admin user.

       Token key: 'x-access-token'

- Promote a user's admin status:  
>      PUT /user/promote/{public_id}

        Update a user's admin status to be True. Only admin user can do 'get_all_users', 'get_one_user', 'create_user', 'promote_user', 'delete_user' operations.

- Create a user in the database:  
>      POST /user

	User information needs to be sent as a json. It must have a name and password

	example json: {"name": "some-name", "password":"some-password"}

- Find all users:  
>      GET /user

        Get information of all users, including 'admin', 'name', 'password', 'public_id'

        example json: 

        {
            "admin": false,
            "name": "testUser",
            "password": "sha256$QaLAhgfb$9a6b1fa1ca52a90ed583faa021afa5388cf0387f7e29a607287eb6c38342c921",
            "public_id": "fb01c838-214c-444e-ba60-6c0c35cec02a"
        }

- Find one users:  
>      GET /user/{public_id}

        Get information of one user, including 'admin', 'name', 'password', 'public_id'

        example URL: /user/fb01c838-214c-444e-ba60-6c0c35cec02a

        example json: 

        {
            "admin": false,
            "name": "testUser",
            "password": "sha256$QaLAhgfb$9a6b1fa1ca52a90ed583faa021afa5388cf0387f7e29a607287eb6c38342c921",
            "public_id": "fb01c838-214c-444e-ba60-6c0c35cec02a"
        }

- Update user information:  
>      PUT /user/{public_id}

        Update user's name

        example json: {"name" : "John"}


- Delete user by public_id:  
>      DELETE /user/{public_id}

## Pet:

- Add a pet in the database:  
>      POST /pet  

	Pet's name needed to be sent in json format.

        example json:{"name" : "goose"}

- Find all pets:  
>      GET /pet

        Get information of all pets, including 'id', 'name'

        example json:

        {
    "pets": [
        {
            "id": 1,
            "name": "dog"
        },
        {
            "id": 21,
            "name": "goose"
        }
    ]
        }

- Find one pet with id:  
>      GET /pet/{id}

        Get information of one pet

        example URL: /pet/21

        example json:

        {
                "id": 21,
                "name": "goose"
        }


- Update pet information:  
>      PUT /pet/{id}  

        Updated information to update one pet's attribute.

        example URL: /pet/21

        example json: {"name" : "pig"}

- Remove pet from the database by ID:  
>      DELETE /pet/{petID}

        example URL: /pet/21


