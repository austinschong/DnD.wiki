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

> meteor-application-template-react@ start C:\Users\John\Documents\GitHub\DnD\app
> meteor --no-release-check --exclude-archs web.browser.legacy,web.cordova --settings ../config/settings.development.json

[[[[[ C:\Users\John\Documents\GitHub\DnD\app ]]]]]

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

### Note regarding “bcrypt warning”:

You will also get the following message when you run this application:
```
Note: you are using a pure-JavaScript implementation of bcrypt.
While this implementation will work correctly, it is known to be
approximately three times slower than the native implementation.
In order to use the native implementation instead, run

  meteor npm install --save bcrypt

in the root directory of your application.
```

On some operating systems (particularly Windows), installing bcrypt is much more difficult than implied by the above message. Bcrypt is only used in Meteor for password checking, so the performance implications are negligible until your site has very high traffic. You can safely ignore this warning without any problems during initial stages of development.

### Viewing the running app
If all goes well, the template application will appear at [http://localhost:3000](http://localhost:3000). You can login using the credentials in [settings.development.json](https://github.com/austinschong/DnD/blob/master/config/settings.development.json), or else register a new account.

### ESLint

You can verify that the code obeys our coding standards by running ESLint over the code in the imports/ directory with:
```
meteor npm run lint
```

