After you got you code to be visible in a editor, the next thing to do is to get the current implementation visible in a browser. 
> Actually the current setup encourages you to work with Docker, but it is not always possible in terms of pc power and storage capacity

First of all make sure you have a [brew](http://brew.sh/) installed, in other words if you call it Termnial, you get a reasonable response. If you still don't have ```brew``` installed, go to [brew's intro page](http://brew.sh/) and see how to install it.


After you get a ```brew``` callable on you Terminal, install **npm**:

    $ brew search npm

If you see a green check mark besides npm, then you have nothing to worry about any more. In other case run ```brew install npm```. [NPM](https://www.npmjs.com/) is nothing else as a service that enables a sufficient work with packages written in JavaScript.


Now you have to be able to check how a given implementation looks like in a browser. For that, go into your ```homepage```folder, most probably it's stored in your Users root and can be look like that:

    $ cd /Users/<your user name>/homepage

> If you are not aware of what ```cd``` means, please take a look at any tutorials for working with *Terminal* / *Console* , for example that's one: (Introduction to the Mac OS X Command Line)[http://blog.teamtreehouse.com/introduction-to-the-mac-os-x-command-line]

And than install all dependencies that homepage needs:

    $ npm install

After npm installed all dependencies that project needs, you have to launch a dev server:

    $ npm run dev-server

You have to take a bit of time till it loads and then call: ```127.0.0.1:8080``` in your browser and you have to see smth. pretty much like http://startupboilerplate.com/
