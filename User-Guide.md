# Walkthrough

## Table of Contents

* [Landing](#landing)
* [Signup](#signup)
* [Login](#login)
* [Character Creation](#character-creation)
* [Character Menu](#character-menu)
* [Character Stats](#character-stats)
* [Edit Character](#edit-character)
* [Admin page](#admin)

## Interface

### Landing

[[https://github.com/austinschong/DnD/blob/master/doc/cnp-landing-page.png|alt=landing-page]]

This is the first page the user sees when they visit http://localhost:3000. Users can hover over the purple die to reveal the **Sign-up!** button to create an account, or click the **Join Now** button at the bottom. If they already have an existing account they hover over the green die and click **Log-in!** or click the button at the top right corner.

### Signup

[[https://github.com/austinschong/DnD/blob/master/doc/cnp-signup-page.png|alt=signup-page]]

Register an account using your email address and a secure password.

### Login

[[https://github.com/austinschong/DnD/blob/master/doc/cnp-signin-page.png|alt=signup-page]]

Already have an account? Sign in here! Let's log-in using a default user: john@foo.com

### Character Creation

[[https://github.com/austinschong/DnD/blob/master/doc/cnp-create-page.png|alt=create-page]]

After logging in you can create a character by clicking **Create A New Character** tab. Add information such as an Image, Name, Race, Level and other stats. You must fill out all forms, or else the page will warn you that a character stat in missing. In the above example, a _Notes is required_ warning is being shown since the Notes field has been left blank. After adding a description you can click **Submit** to complete character creation. 

### Character Menu

[[https://github.com/austinschong/DnD/blob/master/doc/cnp-menu-page.png|alt=menu-page]]

You can view your created characters in the **Character Menu** tab. Here, we can see the _Dexter_ character we just created, as well as the default character _The Derp Knight_ that was initialized when installing the web application. 

### Character Stats

[[https://github.com/austinschong/DnD/blob/master/doc/cnp-stats-page.png|alt=stats-page]]

It can be a bit hard to read the detail list of your characters in the menu page, You can click the **View** button to be taken to a page that shows the stats of your characters in a neat, easy to read card format. 

### Edit Character

[[https://github.com/austinschong/DnD/blob/master/doc/cnp-edit-page.png|alt=edit-page]]

You can also modify the stats of your characters by clicking the **Edit** button under each character in the menu. 

### Admin 

[[https://github.com/austinschong/DnD/blob/master/doc/cnp-admin-page.png|alt=admin-page]]

Logging in as admin@foo.com gives you access to an extra **Admin** tab that allows you to view the characters of all users. The owner of the character is shown at the bottom of each card in the menu. As an admin, you can also edit all of the characters.