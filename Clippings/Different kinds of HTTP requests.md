---
title: "Different kinds of HTTP requests"
source: "https://www.geeksforgeeks.org/node-js/different-kinds-of-http-requests/"
author:
  - "[[GeeksforGeeks]]"
published: 2022-05-28
created: 2026-05-06
description: "Your All-in-One Learning Portal: GeeksforGeeks is a comprehensive educational platform that empowers learners across domains-spanning computer science and programming, school education, upskilling, commerce, software tools, competitive exams, and more."
tags:
  - "clippings"
---
HTTP defines a set of methods used to specify actions performed on server resources, forming the basis of client-server communication.

- Defines how clients interact with server resources.
- Maps closely to CRUD operations (Create, Read, Update, Delete).
- Ensures standardized communication over the web.
- Used in APIs to perform operations on data.

## HTTP Requests

HTTP Requests are the message sent by the client to request data from the server or to perform some actions. Different HTTP requests are:

- ****GET:**** Retrieves data from the server and returns status 200 on success.
- ****POST:**** Sends data to create a resource and returns status 201 on success.
- ****PUT:**** Replaces the entire resource or creates it if not present.
- ****PATCH:**** Updates only specific parts of a resource.
- ****DELETE:**** Removes data from the server at a specified location.

## Project Setup and Modules Installation

Here are the steps to follow:

****Step 1:**** To start a NodeJS application, create a folder called RestAPI and run the following command.

```
npm init -y
```

****Step 2:**** Using the following command, install the required npm packages.

```
npm install express body-parser mongoose
```

****Step 3:**** In your project directory, create a file called index.js.

### Project Structure

Our project directory should now look like this.

![](https://media.geeksforgeeks.org/wp-content/uploads/20220530223117/1.PNG)

## Implementing GET Request

A GET request is used to retrieve data from a specified API endpoint.

1\. To make a GET request, paste the following URL in the Enter request URL text box of the postman.

```
https://api.github.com/gists
```

2\. Go to the headers tab and add a header called "Accept" and set it to:

```
application/vnd.github.v3+json
```

3\. At the bottom, you can see the response formatted as JSON.

![](https://media.geeksforgeeks.org/wp-content/uploads/20220521130350/1-1024x576.png)

## Making a POST Request

Steps to make a POST request are:

****Step 1:**** Login to your GitHub account and go to Settings/Developer settings >> Personal access tokens.

****Step 2:**** Click on Generate new token button.

![](https://media.geeksforgeeks.org/wp-content/uploads/20220521130454/2-1024x221.png)

****Step 3:**** Give your token a name and select the scope Create gists.

![](https://media.geeksforgeeks.org/wp-content/uploads/20220521130546/3-768x199.png)

![](https://media.geeksforgeeks.org/wp-content/uploads/20220521130611/4-768x53.png)

****Step 4:**** Click on Generate token button.

![](https://media.geeksforgeeks.org/wp-content/uploads/20220521130656/5-1024x141.png)

****Step 5:**** Copy the access code and paste it somewhere.

![](https://media.geeksforgeeks.org/wp-content/uploads/20220521130755/6-1024x373.png)

****Step 6:**** Finally, we are ready to make a POST request. Paste the same URL we used above in GET request in the input field of the postman.

****Step 7:**** In the headers tab, add "Accept" as a header and set it to:

```
application/vnd.github.v3+json
```

****Step 8:**** Go to the body tab, choose the content type to JSON and choose the data format as raw.

****Step 9:**** Paste the following in the body tab.

```
{
    "public": true,
        "files": {
        "newgist.txt": {
            "content": "Adding a GIST via the API!!"
        }
    }
}
```
- Set public to true to make the gist public.
- Add a files object with the filename as the key.
- Use content to define what you want to write in the gist.
![](https://media.geeksforgeeks.org/wp-content/uploads/20220521131040/7-768x394.png)

****Step 10:**** Go to the authorization tab and choose the authorization type to Basic Auth. Type your GitHub username and generated access token in the username and password field, respectively.

![](https://media.geeksforgeeks.org/wp-content/uploads/20220521131133/8-1024x385.png)

****Step 11:**** Click on the send button, and you will get the response.

![](https://media.geeksforgeeks.org/wp-content/uploads/20220521131206/9-1024x385.png)

## Making a PATCH Request

Now we update the gist we just created. To make a PATCH request, follow the given steps:

****Step 1:**** Find the ID of your created gist by going to

```
https://gist.github.com/starred
```
![path request](https://media.geeksforgeeks.org/wp-content/uploads/20220521131302/10.png)

![](https://media.geeksforgeeks.org/wp-content/uploads/20220521131325/11.png)

****Step 2:**** Paste the following URL in the input field of the Postman.

```
https://api.github.com/gists/%7Bgist_id%7D
```

****Step 3:**** In the headers tab, add "Accept" as a header and set it to

```
application/vnd.github.v3+json
```

****Step 4:**** Go to the body tab and add the description of the created gist.

```
{
    "description": this is my newly created gist,
        "files": {
        "newgist.txt": {
            "content": "Adding a GIST via the API!!"
        }
    }
}
```

****Step 5:**** Go to the authorization tab and choose the authorization type to Basic Auth. Type your GitHub username and generated access token in the username and password field, respectively.

****Step 6:**** Click on the send button and refresh your gist to see the updated description.

![](https://media.geeksforgeeks.org/wp-content/uploads/20220521131700/12.png)

## Making a DELETE Request

Follow the steps to make delete requests:

****Step 1:**** Paste the following URL in the input field of the Postman.

```
https://api.github.com/gists/%7Bgist_id%7D
```

****Step 2:**** In the headers tab, add accept as a header and set it to

```
application/vnd.github.v3+json
```

****Step 3:**** Click on the send button and your gist gets successfully deleted.

4 Questions

![success](https://media.geeksforgeeks.org/auth-dashboard-uploads/sucess-img.png)

Quiz Completed Successfully

Your Score:0/4

Accuracy:0%