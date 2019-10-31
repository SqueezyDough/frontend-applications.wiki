# What's Svelte?
When researching the Svelte framework you will quickly find this on their website:
> Svelte is a radical new approach to building user interfaces. Whereas traditional frameworks like React and Vue do the bulk of their work in the browser, Svelte shifts that work into a compile step that happens when you build your app.

>Instead of using techniques like virtual DOM diffing, Svelte writes code that surgically updates the DOM when the state of your app changes.

And that, in short, is what Svelte is. But what does this all really mean? Let's dive into Svelte a bit. 

## History
Svelte was created by Rich Harris. Coming from other javascript frameworks Harris thought that the slow and bulky frameworks like angular were ready for a do-over and he came up with a new approach to javascript frameworks. As the intro said Svelte works differently than other frameworks. Most frameworks do the majority of their work in the browser. This isn't really efficient when you think about it. Browsers need to do extra work to manipulate the DOM. Svelte aims to solve this by compiling everything at build time and surgically update the DOM when necessary. This keeps your application fast.

Another downside of traditional frameworks is that the require lots of boilerplate. You sometimes need multiple files to work together only to make a single component work. Not with Svelte. Svelte aims to significantly reduce the amount of boilerplate you need to write. This creates a nice developer experience where bugs wouldn't be as common.

Svelte has been around for a while, but it has recently has received a big update or overhaul as it is mentioned o their website. I can't say much about the differences between the two versions since I only worked with their latest version (version 3.0), but from my experience the promises that are stated above are true, they only forgot to mention the (sometimes significant) downsides. Let's get into the pros and cons.

## Pros
+ easy to learn
+ lightweight
+ fast
+ less boilerplate
+ less constraints (you are free to come up with your own application structure)

## Cons
- hard to master
- very small community (few examples/published guides, dead stackoverflow or other community forums)
- minimal documentation available
- you have to come up with your own application structure to build a robust application

## My experience
At first I was impressed with Svelte. You have to write relatively tiny bits of code and it's quite easy to learn. For example, creating components takes just a few minutes to learn and implement. This makes it feel easy to do lots of stuff. I've heard the opposite from other tables. However, this framework feels like playing with a toy toolkit while your neighbour has real hammers and nails. It just feels like working with just another library instead of a full-fletched javascript framework. Sure creating components is easy, but what if you want to create a scalable javascript applications with a MVC like structure and routing? Well, you not only need to build all of this yourself, you'll need to install other packages to make it work. Creating complex, but easy to maintain applications takes lots of work, while it comes out of the box with other frameworks.

Then there is the community. or, lack there of. Sure there are folks working with Svelte and they create interesting projects. But they are scarce. I've had multiple issues were I just couldn't find the right answer, or it took a lot of time to find it. This is made worse by the bad first-party documentation. There almost is nothing. Sure you can do a (long) tutorial. But what is the value of that when you are trying to resolve an issue. They only provide you with some rather simplistic examples which explains how you do simple things.

That's pretty much all I have to say about my experience with the framework overall. Now let's get into some details.

### Application structure
Thinking about application structure using Svelte was challenging, but ultimately made it so I really learned to power and limitations of Svelte. Svelte comes with a very minimal structure out of the box and its documentation offers no guidance how to create new layers of complexity. I had to look at other example projects from the community to know how they did it. One thing that became clear that everyone does it slightly different. I'm sure my application is different from the others too. 


### Creating components

### Routing