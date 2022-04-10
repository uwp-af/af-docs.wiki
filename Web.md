Working with web and react can be really tricky at first even when coming from a knowledge of basic html, css, and js. Persistence does pay off however and you'll find your knowledge you bring in is still relevant in the sphere of react.

Often times the app factory will be making "administrator dashboards" for our mobile apps through the web, let's get started.

# HTML, CSS, JS: the Bread and Butter.

For this i loooooove MDN (mozilla developer network) if you ever have a question and google "MDN html anchor tags" or similar they have amazing guides. If you need the basics go to their [Front-end Web Developer](https://developer.mozilla.org/en-US/docs/Learn/Front-end_web_developer) and run through the html, css, and js sections from them.

# Node & NPM: runs js on your computer to build your sites

If you haven't installed it, you will need [nodejs](https://nodejs.org/en/) on your system along with knowing how to use it. For the most part react guides will talk about how to use it, just know to run `npm i` (npm install) after downloading a new project. To learn more, look to [this post](https://www.digitalocean.com/community/tutorials/how-to-use-node-js-modules-with-npm-and-package-json) about nodejs in general.

# React: Finally the Good Stuff

Other people can explain React better than we ever will, here are some great resources:

- https://reactjs.org/docs/getting-started.html
    - Here is the official guide straight from react, it is worth your while to walk through, it has lots of great info.
    - The section called **Hooks** is very important you will definitely want to look through it as hooks are very popular in most modern tutorials and projects.
- https://scrimba.com/
    - This site has some great courses on react, some even for free we recommend signing up, and their paid subscription is also an option for more in depth learning.

# Special React Libraries We Use

- https://create-react-app.dev/
    - This library/cli app offers a basic setup for our projects to help with building our apps as we add in other libararies.
- https://reactrouterdotcom.fly.dev/docs/en/v6
    - This handles navigation in an app and makes it truly interactive. Take their getting started guide to know more on how to use them.
- https://firebase.google.com/docs/web/setup
    - This guide help with adding firebase to our web app before the next library helps integrate it with react.
- https://www.npmjs.com/package/reactfire
    - This one offers React hooks that pair tightly with our firebase integrations.
- https://react-table.tanstack.com/
    - Their site has great guides and it is a great library for controlling a table full of data, it is worth running their getting started guide.

# Important Notes

We have our own cra-template!! this means if you run  
```
npx create-react-app --template appfactory
``` 

that you will get a nice boilerplate with all of the libraries above (except react-table) already added, just add the details from firebase and you're good to go!!