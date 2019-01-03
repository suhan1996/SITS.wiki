# Twitter Data Crawler

Twitter is an online social networking/media site that allows users to send and read short (i.e., 140 characters) messages called "tweets" in real time. Its popularity as a fast information dissemination platform has led to applications in various domains (e.g., business, disaster recovery, intelligent transportation, smart cities, military scenarios, etc.). Users on Twitter are generating about half billion tweets every day. Some of these tweets are available to researchers and developers through Twitter's public APIs.
In this assignment, you will learn how to collect different types of data from Twitter by using an open source library called Tweepy and build your own Twitter data crawler. Since Twitter has an IP based rate limit policy, please use your own computer to finish this assignment. If you have a problem with finding a machine to finish the assignment, please contact the instructor.

# Objectives:
1. Build a crawler that collects a user's profile information from Twitter given the user's Twitter ID.
2. Build a crawler that collects a user's social network information given the user's ID.
3. Build a crawler that collects the tweets using a set of specified keywords and a geolocation based criteria.

# Introduction to Open Authentication (OAuth):

Open Authentication (OAuth) is an open standard for authentication that is adopted by Twitter to provide access to the protected information. OAuth provides a safer alternative to traditional authentication approaches using a three-way handshake.
Here is the reference for more details about OAuth: Twitter OAuth

The authentication of API requests on Twitter is done through OAuth. Note that Twitter APIs can only be accessed by registered applications (e.g., the crawlers you will develop in this assignment). In order to register your application, you first need to have a Twitter account. If you already have one, you can just use it. If not, you can go ahead and sign up one at Twitter. After that, you need to bind your Twitter account with the application you registered (i.e., crawlers). Once you finish the binding process, you will get the keys and tokens (i.e., a pair of consumer key and consumer secret and a pair of access token and access token secret) for your application.

Here are the main steps for the above registration and binding process:

Register your application to Twitter and get the consumer keys
Go to https://dev.twitter.com/apps/new and register a new application to Twitter for this assignment. You can pick a name at your choice for the application. For Website URL, you can either use your own homepage or simply type http://IP address of your machine.
Fill in all required fields, accept the Developer Agreement, solve the CAPTCHA and submit the form.
Obtain the consumer key (API key) and consumer secret from the screen and use them in your application (i.e., crawlers).
Bind your Twitter account and application and get the access tokens:
In the webpage of your application, click the Keys and Access Tokens tab, then scroll down and click Create my access token.
In the webpage of your application, click the Permissions tab and configure your application with the permission level you need (namely, read-write-with-direct messages).
Obtain the indicated access token and access token secret from the screen and use them in your application.

# Introduction to Tweepy (A Python library for accessing the Twitter API):

Python is a great programming language for fast text data processing. Active developer communities create many useful libraries that extend the language for various applications. One of those libraries is Tweepy. It is open-sourced and hosted on Github. Tweepy provides an easy way for your python code to talk to Twitter through its APIs. To get a quick start, please read the Tweepy Documentation and its Github Repository. For more information about Tweepy, you can visit www.tweepy.org.
This programming assignment requires Python 2.7.9* and additional Python packages, namely Tweepy. You can download Python 2.7.9 from Python Download and find more information about Python from www.python.org. If you are new to Python, here is a tutorial to get started on Python: docs.python.org/2/tutorial/

* If you use other versions of Python, please make sure your code run correctly and specify the version number of your Python in the README file you turn in.

The main steps of installing Tweepy are as follows:

Tweepy can be cloned from Github repository using the commands below: 

For MacOS/Linux User: 
$ git clone http://github.com/tweepy/tweepy.git

Inside the home directory of Tweepy, execute:
$ python setup.py install
Or using easy install:
$ pip install tweepy

Either way gives you the latest version of Tweepy.
For Windows User: 
You can get the source code using the http method. github.com/tweepy/tweepy
Inside the home directory of Tweepy, execute:
$ python setup.py install
Note : Just for your information, Twitter has some rate limit on its Public API. You could get more information here: Twitter API Rate Limits



