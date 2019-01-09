# What Is Swagger?
Swagger allows you to describe the structure of our APIs so that machines can read them.  By reading API’s structure, we can automatically build beautiful and interactive API documentation. We can also automatically generate client libraries for our API and explore other possibilities like automated testing. Swagger does this by asking our APIs to return a  JSON that contains a detailed description of our entire API. 
## We can explore information like:
- What are all the operations that the API supports?
- What are API’s parameters and what does it return?
- Does our API need some authorization?
- And even fun things like terms, contact information and license to use the API.

# Use Swagger for Immedis CRM API & Immedis Portal API in 'ImmedisCRM' solution

1) Start these two projects. By default, you will see Swagger UI. 
2) Authorization:

     Go to `Token` endpoint:
     ![image.png](/.attachments/image-83dbe2e4-58da-4160-85b1-59276ab6f061.png)
     Click `Try it out` :

     ![image.png](/.attachments/image-84d99d02-b117-465a-8ca2-b9619669d436.png)
       - For  `ImmedisCRM.Api` ,  credentials look like:

    ```
    {
        "password": "{your password}",
        "email": "{your email}",
        "activationGuid": "",
        "isLogin": true,
        "isPasswordReset": false
    }
      ```
      - For now, on the `Immedis.Portal.Api` , these are the right credentials:
        
    ```
    {
      "username": "portal-test-user",
      "password": "Parola123$"
    }
      ```


    then click `Execute`. You will receive a response like this:

    ![image.png](/.attachments/image-fe162681-e104-4ed3-b3e8-e66a7f25cfe5.png)

    Copy `"tokenString"` value. (example : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdW.....) .

    Go to `Authorize` button on the top of the page: 

    ![image.png](/.attachments/image-86367720-ce5f-487e-8d19-45e9e9e27020.png)

    Click on it and in the `Value:` textbox write 

     ```
     Bearer {your token string}
     ```
    Example: 

    ![image.png](/.attachments/image-28f3bcbd-6ff7-442d-83cf-84c6e80a3083.png)

**Well done!** Now you are ready to request API endpoints!

# Use Swagger for PayrollPortal.UI.Admin & PayrollPortal.UI.Public in 'PayrollPortal' solution

1) Start these two projects.
 Go to `http://localhost:{your port}/swagger/ui/index` for both of them. 
( Soon, swagger will be available on `http://192.168.9.14:40002/api//swagger/ui/index` )
Here Swagger UI looks different because we are using  .NET Framework 4.6 .

2) Authorization:
Go to `Auth` section on /token endpoint: 
  - For `Public Portal API` use its credentials:
Example:
![image.png](/.attachments/image-c924cedf-dc73-44e0-b254-a8515e702996.png)

- For `Administration API` use CRM credentials:
![image.png](/.attachments/image-34901f2c-ba6b-4dab-a77e-15df21ad25b6.png)

   Then, when you click on `Try it out!`  you will receive the following response message:

  ![image.png](/.attachments/image-0f16cda0-b49a-40ae-b645-6502d7e8a17e.png)

   Copy `"access_token"` somewhere (in Notepad for example) and add `Bearer ` at the begging.
   Example: 
     ```
     Bearer AbqCtPMQ9u52hWH1eSyP-iaD22brgkiRNXtPW2IhF0yfT6sqJifjpBJ5Gjqm8pkMK5exx6tQbYZUTiJouQYknYxRuwd6EQw8y2KLrCHbvHkbd5U7DrVs-0zkjLyVHF7Efz3H5DrgfuP.....
     ```

3) When requesting some endpoint, for example: 
  ![image.png](/.attachments/image-67a15645-3433-4d88-93e8-679c6bb43efc.png)

   you need to manually add the access token. That's why you need to keep it somewhere.

You can read more about it [here.](https://swagger.io/)
Have fun.