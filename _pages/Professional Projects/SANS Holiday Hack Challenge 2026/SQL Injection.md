---
title: "SQL Injection | North Pole Task Tracker"
date: "2026-12-09"
thumbnail: "https://images.contentstack.io/v3/assets/bltabe50a4554f8e97f/blt8fe6225ab919c021/6ad7b209f07733326bf8ad92/HHC26_19.10_1Web_1168x860.jpg?width=3840&quality=75&format=webp"
---

### Introduction
***
**Challenge: A task-tracker web app with a login page and a search box. Get past the login without a password, then read another user's task list.**
![menu](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/menu.png "menu")

Important Hints provided:
- Sometimes you can't easily use -- in SQL injection without balancing other parts of the query. Balancing the quotes without using -- may be your easiest option.
- The username field checks itself carefully. The password field is far more trusting. See what happens when you make the database say yes no matter what you typed.
- The sign-up form tells you if a username is already taken. Maybe there's a way to use that with the list of elf names?

### Solution
***
The first thing I noticed was that the username field validates input by only allowing alphanumeric characters, however the password field is more lieniant. After attempting a login, we are able to view the POST request response and can view the validation functions being performed.

<img src="/assets/img/SANS Holiday Hack Challenge 2026/functions.png" width="200">

After inserting a single quote into the password field, this is the response we get:
![quote](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/singlequote.png "quote")

This indicates that we are dealing with an **SQLite database**, and it appears that the original query is wrapped in parentheses. So in order to balance the query we need to insert ') before our injection. Inserting ') OR ('1'='1 will allow us to bypass the password parameter as seen:

![password](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/passwordbypass.png "passwordbypass")

As we can see here, we have the ability to submit GET requests to the SQLite database again, as indicated by this function in the HTML of the webpage:
![search](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/search.png "search")

Using the same input as before, we are able to access all the tasks available in the database and are able to complete the challenge:
![completion](/assets/img/SANS%20Holiday%20Hack%20Challenge%202026/completed.png "completion")


**Thanks for reading!**
{: style="text-align: center;"}
