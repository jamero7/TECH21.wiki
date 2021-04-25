# Node.js

Node.js allows us to run JavaScript outside the browser. Because browsers might take a while to update, you do not always have acces to the most recent version of JS. With Node.js this is not the case. The runtime environment is build to stop the JS from blocking which wil result in less wasted CPU cycles. It runs just JS so there is no need for front-end developers to pick up another language. Another major advantage is that Node.js is open source which means many other developers were able to make frameworks for it. These are free to use. 

To manage the packages in Node.js, NPM is used. NPM allows users to download, update, run and choose the version for each of the packages. This is done via commands in a terminal window. There are local and global packages and they are stored in different places. Generally you should install your packages locally. This way you can run multiple application with out worrying about version that are automatically updated, which is the case for global packages. Some specific packages are better when installed globally. All of the above is part of the backend, although it runs on JS. Where frontend is based on what we see, backend is about the communication. It communicates between the frontend and the database or API. When learning to make backend you need to let go of the things you know from frontend as they do not apply here of should be applied in a different way. 

NPM Scripts are commands for in the terminal. There are different commands which NPM recognizes like `npm start`. You can also write your own custom commands. This can be used to run multiple commands at once. When using pre and post before a command, the order of the results that show will change. By creating a file that contains the JS, you can write complex scripts and run them with one easy command. 

> ## Sources
> OpenJS Foundation. (z.d.). _Introduction to Node.js. Node.js_. Consulted on 15 april 2021, from https://nodejs.dev/learn/introduction-to-nodejs
>
> OpenJS Foundation. (z.d.-a). _Differences between Node.js and the Browser_. Node.js. Consulted on 15 april 2021, from https://nodejs.dev/learn/differences-between-nodejs-and-the-browser
>
> OpenJS Foundation. (z.d.-a). _An introduction to the npm package manager_. Node.js. Consulted on 15 april 2021, from https://nodejs.dev/learn/an-introduction-to-the-npm-package-manager
>
> Zell Liew. (2019, 24 juli). _Frontend vs Backend_. Zell. https://zellwk.com/blog/frontend-vs-backend/
>
> Siddiqui, M. A. (2021, 22 maart). _Introduction to NPM Scripts_. FreeCodeCamp.Org. Consulted on 25 April 2021, from https://www.freecodecamp.org/news/introduction-to-npm-scripts-1dbb2ae01633/
>
> OpenJS Foundation. (z.d.). _npm global or local packages_. Consulted on 25 april 2021, from https://nodejs.dev/learn/npm-global-or-local-packages
