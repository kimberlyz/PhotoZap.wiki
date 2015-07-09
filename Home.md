Welcome to the PhotoApp wiki!

# Objective
PhotoApp lets people caption and share photos with their friends anywhere without using data!

# Audience
* Teenagers and Young Adults
* 13 - 23
* English Speakers
* Enjoys taking group photos and sharing them with friends
* Dislikes uploading photos to facebook or other social medias
* Owns an iPhone -> Relatively wealthy. Middle class and above. 
* Goes on road trips and likes to remember the names of the different things they see
* Doesn't have a lot of time (unless sharing photos in a car). Wants things to happen quickly.
* Won't use application daily. Will only use it on trips to different locations or trips with friends

# Experience
Lily and her friends just went on a trip to Spain. They want to remember the names of all the famous buildings and objects they took photos of that day, so they open PhotoZap throughout the day to caption their photos. They also end up going to a beach in Spain and take multiple group photos there. They all want a copy of the group photo on their own phone, but they don't want to use up all their data to send the photos to each other. As a result, they use PhotoZap to instantly send the photos without using data. Now, they're happy that they are able to remember the names of everything they saw, and they don't have to worry that their friend will forget to send them the group photo. 

* Why will they choose to open it?
    * Just took a group photo. Wants to share. 
    * Just took a picture of a famous building or object. Wants to remember its name
* What will they do when it is open?
    * Share a photo
    * See if they received a photo (Not using delayed Wi-Fi)
    * Caption a photo
    * Accept/Add Friends
* What is the benefit or outcome of using it?
    * Will be able to remember what a photo shows
    * Will be able to receive group photos
* What should they feel when using it?
    * Satisfied/Happy you received a group photo or sent a group photo
    * Happy that you will remember what a photo shows
    * Proud that you personalized a photo 
* Apps with a similar feel/look
    * Snapchat
    * Camera 360
    * Pics Art Photo Studio
    * Color Cap
    * Text2Pic
    * Vintage Typography

# Technical
### External Services
    * Facebook API
    * Wi-Fi Direct/Multipeer Connectivity
* Screens
    * Album
    * Take a Photo
    * Friends
        * Add Friends
        * Friend Notification
    * Album
    * Connect (Set Default)
* View/View Controllers/Classes
    * View
        * Login
        * PhotoTaker
        * Friend list
            * Notifications
            * Add Friend 
        * Album - See all photos
            * See individual photos
            * Add caption 
            * Send photos to friends list (Has section of friends you recently sent photos to). 
        * Wi-Fi Direct - Find nearby users
    * View Controllers
        * Friend View Controller
        * Album View Controller
        * Camera View Controller
        * Zap View Controller
    * Classes
        * User
        * Photo
        * PhotoTakingHelper
        * ParseHelper
        * Wi-Fi Direct 
        * Album 
* Data Models
    * User
    * Photo
    * Friend

# MVP Milestones
## 6 

* 6 Weeks left: 
    * Create user and photo classes in parse and connect to app 
    * Create user class in app
    * Allow user to get friends
    * ^ 1 day

* 5 Weeks left:
    * Allow user to view photos and pick photo to send
    * ^ 2 days 

    * Set up wi fi direct and get users to send photos 
    * ^ 3 days

* 4 Weeks left: 
    * Set up Delay Wi Fi and get users to send photos
    * ^ 3 days

    * Set up no delay by using data or both people are connected to wifi
    * ^ 1 day

* 3 Weeks left:
    * Get user to sign in with email address or Facebook
    * ^ 2 days
    * Get captions on photos 
    * ^ 3 days... Cont.

* 2 Weeks left
    * Get captions working?
    * ^ ... 5 days

* 1 Week left
    * Don't freak out
    * Clean up glitches 
