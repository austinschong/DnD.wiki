# Developers

## Installation

First, [install Meteor.](https://www.meteor.com/install)

Second, go to https://github.com/austinschong/DnD, and download the repo to your local file system (GitHub Desktop).

Third, cd into the app/ directory of your local copy of the repo, and install third party libraries with:
```
$ meteor npm install
```

## Running the system

Once the libraries are installed, you can run the application by invoking the “start” script in the [package.json file](https://github.com/austinschong/DnD/blob/master/app/package.json):

```
$ meteor npm run start
```

The first time you run the app, it will create some default users and data. Here is the output:
```
meteor npm run start

> meteor-application-template-react@ start C:\Users\Rainier\Documents\GitHub\DnD\app
> meteor --no-release-check --exclude-archs web.browser.legacy,web.cordova --settings ../config/settings.development.json

[[[[[ C:\Users\Rainier\Documents\GitHub\DnD\app ]]]]]

=> Started proxy.
=> Started MongoDB.
I20210627-20:32:16.359(-10)? Creating the default user(s)
I20210627-20:32:16.462(-10)?   Creating user admin@foo.com.
I20210627-20:32:16.474(-10)?   Creating user john@foo.com.
I20210627-20:32:16.567(-10)? Creating default data.
I20210627-20:32:16.567(-10)?   Adding: The Derp Knight (john@foo.com)
I20210627-20:32:16.584(-10)?   Adding: Primitive Sponge (admin@foo.com)
I20210627-20:32:16.631(-10)? Monti APM: completed instrumenting the app
=> Started your app.

=> App running at: http://localhost:3000/
```
