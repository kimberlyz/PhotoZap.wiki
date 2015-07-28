Welcome to the PhotoApp wiki!

# Objective
PhotoZap lets people caption and share photos with their friends anywhere without using data!

# Audience
* Teenagers and Young Adults
* 16 - 23
* English Speakers
* Enjoys taking group photos and sharing them with friends
* Dislikes uploading photos to facebook or other social medias
* Owns an iPhone -> Relatively wealthy. Middle class and above. 
* Goes on road trips and likes to remember the names of the different things they see
* Doesn't have a lot of time (unless sharing photos in a car). Wants things to happen quickly.
* Won't use application daily. Will only use it on trips to different locations or trips with friends

# Experience
Lily is a 17-year-old girl. She and her friends just went on a trip to Spain. They love to hang out and go on adventures, taking photos to remember what they saw and did. They want to remember the names of all the famous buildings and objects they took photos of that day, so they open PhotoZap throughout the day to caption their photos. They also end up going to a beach in Spain and take multiple group photos there. They all want a copy of the group photo on their own phone, but they don't want to use up all their data to send the photos to each other. As a result, they use PhotoZap to instantly send the photos without using data. Now, they're happy that they are able to remember the names of everything they saw, and they don't have to worry that their friend will forget to send them the group photo. 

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

### Screens
* Album
* Take a Photo
* Friends
    * Add Friends
    * Friend Notification
* View Photos
* Caption Photos
* Wi-Fi Direct (find nearby friends)
* Screen for selecting with photos to send to which friends

### View/View Controllers/Classes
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
* Classes
    * User
    * Photo
    * PhotoTakingHelper
    * ParseHelper
    * Wi-Fi Direct 
    * Album 
    * Caption?
    * Manages Wi-Fi Direct
    * How to fail data transfer

### Data Models
* User
* Photo
* Friend

# MVP Milestones
### 6 Weeks Left: July 6th
* Create user and photo classes in parse and connect to app :)
* Create user class in app? Maybe unnecessary. 
* Allow user to get friends
    * 1 day 
    * Finish later. Make previous friend relationships are remembered when app is restarted or screens change :/
* Finish Wireframe :)
    * 1 day 

### 5 Weeks Left: July 13th
* Allow user to view photos and pick photo to send :)
    * 2 days 
* Set up wi fi direct and get users to send photos :)
    * Get sent photos downloaded to phone's camera roll automatically :)
    * Get thumbnail to appear and automatically download :)
    * When thumbnail appears, get choice to download or not :)
    * 3 days total 

### 4 Weeks Left: July 20th
* Tried to get captions set up with Cocoa pods
    * 3 days
* Decided to remove caption functionality from the app
* From user input, redesigned application
    * 1 day
* Worked on getting friend sections: request, pending, all friends
    * 1 day

### 3 Weeks Left: July 27th
* Work on sending/accepting friend requests
    * Get friendship objects to show up and be accurately reflected in Parse
    * Get friends to show up in all friends section
    * Get pending friends to show up in pending users section
    * Get friend requests to show up in friend request section
    * Get all friends section to only show people you search up instead of all users (maybe wait till the end to make it easy to see whether friend buttons and such are working)
        * 3 days
    * Get sequence of sending photos to show up: album, wi-fi direct/wi-fi delay, friends
        * 2 days

### 2 Weeks Left: August 3rd
    * Get wi-fi delay working
        * Set up realm/save objects into Realm
            * 1 day
        * Retrieve objects from Realm and upload to Parse
            * 1 day
        * Set up Zap view controller: Received and pending zaps
        * Download from Parse when received
            * 1 day
    * Get wi-fi delay to work in sequence of sending photos
        * 2 day

### 1 Week Left: August 10th
* Get user to sign in with email address or Facebook
    * 1 day
* Get users to choose multiple photos when sending photos
    * 1 day
* Get sending multiple photos to multiple users to work
    * 1 day
* Set up no delay by using data or both people are connected to wifi
    * 1 day
