# Adgram
Adgram is an application where Influencers and Advertisers register themselves for business purpose.

This application consists of two roles one is Influencer and other one is Advertiser. 
Influencer will have the capability to register in the application with their email and can have the capability to login through Instagram.
Once registered their profile details can be imported from Instagram and can be shown visible to the Advertiser.

On the home screen there will be two buttons 
1) Influencer
2) Adviertiser

![Home Page](https://github.com/be-nazil/Adgram/blob/master/ss_home.png)

Both buttons leads to the login page but in the end while saving or fetching data it will the app will differentiate based on button click.
For e.g, If a user clicks Influencer button, then that user will be marked as Influencer and data will be saved in respective table.

After clicking on Influencer or Advertiser button user lands on Login Page.

![Login](https://github.com/be-nazil/Adgram/blob/master/ss_login.jpg)

One can also register using Instagram login

![Instagram Login](https://github.com/be-nazil/Adgram/blob/master/insta_login.jpg)

If user has created account already then he can login or else he/she must register in order to login.

![Registration](https://github.com/be-nazil/Adgram/blob/master/ss_reg.jpg)

When user hits the Login button it will redirect user to the Feed Activity, where an Influencer will be able to see the ads posted by Advertiser and 
the advertiser will be able to see Influencers profile details as shown below.

Influencers Feed

![Influencers Feed](https://github.com/be-nazil/Adgram/blob/master/influencer_feed.jpg)

Advertisers Feed

![Advertisers Feed](https://github.com/be-nazil/Adgram/blob/master/advertisers_feed.jpg)

Advertiser can also post ads which will be seen to Influencers.

To post an ad user can click on floating button which is at the bottom right corner.
After that he/she will be redirected to Add Post activity where they can add image and description about that particular add.

![Add Post](https://github.com/be-nazil/Adgram/blob/master/ss_addpost.png)

Databases used in this project
1) FIREBASE
Firebase for saving data online for realtime experience.
Reason to use Firebase is its easy to deploy and query in short amount of time

2) SQLITE 
Sqlite is used for saving data locally on the device 
e.g,Username, Password, Profile pic 
We dont want to run our service for the same thing everytime so we save it locally.


