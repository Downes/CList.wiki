## What Is It?

Mastodon is service offering federated social networking. [Read more here.](https://joinmastodon.org/). To use Mastodon in CList, first create a Mastodon account on the instance of your choice (for example [https://mastodon.social](https://mastodon.social)).

Once you have an account, to use Mastodon in CLIst you need to create an access token in Mastodon, then register that access token in CList. Here's how:

## Create an Access Token

- Login to Mastodon and click on 'Preferences' (the gear-shaped icon)

- Scroll down ad select 'Development' in the left-hand column

- On the 'Your applications' page that appears, click on 'New Application'

- Fill in the following values in the form:

  + Application Name: Clist (or whatever you want)
   
  + Application website: the URL of your CList instance, for example, https://clist.mooc.ca
   
  + Redirect URI: the same URL, plus redirect.html, for example, https://clist.mooc.ca/redirect.html
   
  + Scopes: select 'read', 'write' and 'follow'

- Click 'Submit'. You will see your application on the 'Your applications' page

- Click on the name of your application on the 'Your applications' page

- You will see 'Your access token'. Copy the access token.

## Register the access token on CList

- Login to CList and click on 'Read' to open the left pane

- Click 'Accounts' to open the account manager

- Select 'Mastodon' under the heading 'Instance Type'. Values will appear in the fields below. These are sample values only. You need to fill them in.
   
  + Account Title: call it whatever you want - you will see this title on buttons in your interface
   
  + Username: enter your _Mastodon_ username and instance in the form 'username'@'instance.social'
   
  + Permissions: enter 'rw' (for read and write). If you want to specify a maximum post length, add that in characters: for example: 'rw300' for a 300 character limit.
   
  + Access code: enter the access code you copied at the end of the previous step.

- Click 'Add Account'

## What Happens

- When you click 'Read', the Mastodon instance you added will appear as an option; click on it to read Mastodon

- When you click 'Post', the Mastodon instance you added will appear as an option

## Reading Mastodon

When you click on your Mastodon feed to read mastodon, a series of buttons will appear in the reading window. These are different ways you can read Mastodon. CList supports the following ways of reading Mastodon feeds (each corresponds to a button at the top of the feed):

- Post - post a status to Mastodon. I know, it's not a type of reading, but it's a short-cut

- Following - display the most recent statuses posted by people you are following

- Bookmarks - show your list of bookmarks

- Lists - opens a dropdown in the left pane allowing you to choose a list to view

- Local - display the most recent posts on your Mastodon instance

- Hashtag - enter a hashtag (without the '#') and click 'submit hashtag' to view the most recent posts with that hashtag

- User - enter a username @ instance to view their most recent posts

## Status Actions

Under each status is a set of icons allowing you to perform specific actions with that status.

- Reply

- Reblog

- Bookmark

- Favourite

- Thread the status belongs to

- View original post

## CList actions

- Load - to the right of the status is an 'arrow' icon that loads the content of the status to the current editor and adds it to the list of references
 
