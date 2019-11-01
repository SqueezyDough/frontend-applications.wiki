# Weekly reports

> #### Tip
> Looking at the accomplishments and struggles is an easy way to get a quick overview of the week

## Table of contents
* [Weekly report 1](#1)
* * [Weekly review](#1.1)
* * * [Accomplishments](#1.1.1)
* * * [Struggles](#1.1.2)
* * [Skills gained](#1.3)

* [Weekly report 2](#2)
* * [Skills gained](#2.1)

* [Weekly report 3](#3)
* * [Weekly review](#3.1)
* * * [Accomplishments](#3.1.1)
* * * [Struggles](#3.1.2)
* * [Skills gained](#3.3)

<a name="1"></a>
## Weekly Report 1
<a name="1.1"></a>
### Weekly review
##### Getting started
The week started with a visit to the Dutch Tropenmuseum. We were introduced to the assignment and we could look around for some inspiration. 

The next day we moved to our working place in Leiden. After the first few presentations I've worked on my first draft for my concept. It took some time to come up with a concept but after a while I decided to focus on tourists who go/went to Asia. The is still some ignorance about Asian gods statues. Tourists mostly identify the all as Buddha. This isn't remotely true. Since our client has a big collection of gods statues, they can easily provide me with enough data to show to my target audience. Here is my first sketch:

![](https://github.com/SqueezyDough/frontend-applications/blob/master/wiki/sketch.png?)

I wanted to present information of the statue and a map where you can see where the statue originated from.
After this rather short ideation phase I've done some research about Svelte itself an downloaded its template. 

##### My first experience with Sparql
My first real struggle came with understanding Sparql. I've had some Sql experience so it was easy to understand its structure, but Sparql uses a lot of keywords which I had to learn. I've sat down with Robin to work out what everything meant and after some hours of experimentation I managed to assemble my query. it looks like this:
[]()

```
export default function() {
  const url ="https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-34/sparql"

  const query = `
  PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
  PREFIX dc: <http://purl.org/dc/elements/1.1/>
  PREFIX dct: <http://purl.org/dc/terms/>
  PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
  PREFIX edm: <http://www.europeana.eu/schemas/edm/>
  PREFIX foaf: <http://xmlns.com/foaf/0.1/>

  SELECT distinct ?result ?title ?place ?placeName ?type ?image
  WHERE {
    <https://hdl.handle.net/20.500.11840/termmaster8401> skos:narrower* ?place .
    ?place skos:prefLabel ?placeName .

    VALUES ?type {"Godenbeeld" "godenbeeld"}
    ?result dc:title ?title ;
          dc:type ?type ;
            dct:spatial ?place ;
          edm:isShownBy ?image
  }
  ORDER BY ?result
  LIMIT 200
  `

function runQuery(url, query){
      return fetch(url+"?query="+ encodeURIComponent(query) +"&format=json")
        .then(res => res.json())
        .then(json => {
          return json.results.bindings;
      })
    }

    return runQuery(url, query)
}
```
I fetch all "Godenbeeld" items from Southeast Asia + getting the titles and images. I also add the preferred place name so I can show a name to my users instead of a uri.

The next step was to put the query in javascript. Laurens already made an example for this, I only had to implement into my framework. This did take more effort than I originally thought, but after an hour or so I've managed to do it. You can see the function at the bottom. It isn't really rocket science.

##### Building Components
Another challenge was to create a component which loads the data and generate HTML. In Svelte this is rather easy to do though and it is well documented on the Svelte website. It looks something like this:

1. Create a component element like this `<Card/>`

2. Create the Card.svelte component file

3. Load the data within the component.

##### Declaring props
To create smarter components it is better to pass the data to a component instead of fetching from the component itself. This makes it so the component still works with other data. I've had to look into props to make this work and again this is rather simple to do.

`<Card {data}/>`

`data` here is the variable that holds all filtered results from my query.

##### Application structure
A good application structure is always the most important thing I keep in mind when I'm developing. Most of the time other students build their prototype faster than myself, because I put a lot of thought and time to try to develop a good application structure. I try to keep things modular so scalability will not become an issue later. Even though it might never become in issue in the first place (because this app is rather small) I still try my best to create a good application structure simply because it challenges me to think about scalibility, naming and a separation of concerns. All of this is fundamental to building apps in my opinion. 

Thinking about application structure using Svelte was challenging, but ultimately made it so I really learned to power and limitations of Svelte. Svelte comes with a very minimal structure out of the box and its documentation offers no guidance how to create new layers of complexity. I had to look at other example projects from the community to know how they did it. One thing that became clear that everyone does it slightly different. I'm sure my application is different from the others too. 

<a name="1.1.1"></a>
#### Accomplishments
- [X] Researched Svelte framework
- [X] Came up with a concept and made some sketches
- [X] Forked a Svelte boilerplate
- [X] Created a Sparql query to fetch data
- [X] Created simple app structure
- [X] Dynamically generate HTML from data
- [X] Pass data to a separate component using props

<a name="1.1.2"></a>
#### Struggles
- [ ] Create a robust app structure for Svelte. Svelte offers little guidance in this regard.
- [ ] Load data from app instance, then pass it to the component. I struggle to import the query from another file.

<a name="1.3"></a>
### Skills gained
* Work with Sparql
* Fetch data using javascript
* Create components

<a name="2"></a>
## Weekly Report 2 - Herfstvakantie
### Going Dark
![](https://thumbs.gfycat.com/BeautifulAnotherHamadryas-size_restricted.gif)

<a name="2.1"></a>
### Skills gained
* `npm install m4-assault-rifle`
* `git gut --camping`
* Learned that the Road of Death was bombed by the "Russians"
* Spawn-trapping on Piccadilly Circus
* Cry on reddit about bad design decisions
* Search for Modern warfare videos on Youtube that agree with my views

<a name="3"></a>
## Weekly Report 3
<a name="3.1"></a>
### Weekly review
##### Fetch data from App instance
A very important thing I wanted to achieve was to load all the data from the App.svelte file and pass it via props to the corresponding component. I didn't want the query right inside the file, but I wanted it to be a separate file and import it like a module. This was quite the challenge with Svelte as it is designed to just pass data to components and not the other way around. In fact this was the hardest challenge thus far and it did cost me perhaps a whole day to make it work. After some help from Martijn we figured out that if you were to import a js file which only holds a function, the entire file basically will be inserted and you will be able to call the function as it were defined in the file itself. Ultimately the code looks like this:

```
import fetchData from './data/fetchStatues.js'

onMount( async () => {
    let rawData = await fetchData();
})
```

This had to be a async function since fetching data was asynchronous by default. As you can see I call the fetchData function from here while the file containing the function is imported.

##### Filtering the results
Another major thing I have done is filtering the results I got from the query so it would no longer give me items with no image or with no useful title. The entire function now looks like this:
```
// App.svelte

onMount( async () => {
    let rawData = await fetchData();

    let filterNoImage = [
      "http://collectie.wereldculturen.nl/cc/imageproxy.ashx?server=localhost&port=17581&filename=images/Images/TM//tm-3317-1.jpg",
      "http://collectie.wereldculturen.nl/cc/imageproxy.ashx?server=localhost&port=17581&filename=images/Images/TM//tm-343-1b.jpg",
      "http://collectie.wereldculturen.nl/cc/imageproxy.ashx?server=localhost&port=17581&filename=images/Images/WM//002741.jpg"
    ]

    // only show data with actual names
    results = rawData.filter( item => {
      return item.title.value
      !== "Godenbeeld" &&
      item.image.value !== filterNoImage[0] &&
      item.image.value !== filterNoImage[1] &&
      item.image.value !== filterNoImage[2]
    })
  })
``` 
Images urls that are no-image files are saved in this query. Sadly I had to do this manually as you can't see it by looking at the url. The results are then filtered using a filter function. Another thing I'm not happy about is that I have to give an index number from the array. I've tried to do it with a map or forEach but wasn't successful.

##### Repurposing the homepage
With the code above I've managed to load all statues from southeast-asia and put them in a list. This was only part of what I was trying to build. I want the homepage to just contain all region names from the items I've fetched. Clicking on a region will show you all the different statues from that region. This firstly required me to have routing, secondly I've had to filter all the region names from the results and lastly I had to pass the data to the correct component.

```
// Home.svelte

 import Button from '../components/Button.svelte'

    export let results;

    // create new (simple) objects from results
    $: objects = results.map( item => {
        let region = {
            uri : item.place.value.split('/').pop(),
            name : item.placeName.value
        }

        return region;
    });

    // https://ilikekillnerds.com/2016/05/removing-duplicate-objects-array-property-name-javascript/
    function removeDuplicates(array, prop) {
        return array.filter((obj, pos, arr) => {
            return arr.map(mapObj => mapObj[prop]).indexOf(obj[prop]) === pos;
        });
    }

    $: regions = removeDuplicates(objects, "uri")
```
In the first part I execute a map function over all the results (array with objects) and create new simpler objects from them. The region url contains a fixed part and the last part contains the uri for the region. It's only the last part I was interested in so I could use it for my routes, so I split the string into an array and separate it the '/' part. The last item from that array now contains the uri and I pop that one and save it as a property in the new object.

But there was a new problem. Sometimes the region uri was the same. Somehow I had to remove the objects that contained a duplicate uri. This is easy to do with just a simple array (like using Set()), but this one contained objects which made it much harder. I had to borrow some code which uses another filter function and indexOf to track the duplicated properties.

After that I could just safely pass it to my component like this:
```
// Home.svelte

 {#each regions as data}
   <li>
       <Button {data}/>
   </li>

   {:else}

   Loading...
{/each}
```

The button component looks like this:
```
// Button.svelte

<script>
    export let data;
</script>

<style lang="scss">
</style>

<a href="/region/{data.uri}">
    {data.name}
</a>
```
As you can see I keep the names within my component generic. A component should be able to handle different types of data so it would only make sense to use generic names. That's also why I don't load data inside the component but pass it through using props outside the component.

lastly the routing looks like this:
```
// App.svelte

<Route path="/region/:id" let:params>
   <Region regionUri="{params.id}" {results}/>
</Route>
```
I simply say here when you request region with an id (region uri in this case) serve the region component with the parameters from the request and the results from the query.

##### Creating modular css
With this code my app was basically finished. It only lacked some styling. Since my internship last year, creating a good structure for your css has been just as important as the application structure itself. Since the tight time schedule I used sass again to create a modular css framework, but since svelte is component based it required a new approach for implementation. Components should be as small as possible for its code and also its styling. It should be standing on its own and still work and look the same in other contexts. This creates a problem though, since you don't want to declare the same font-size every single time. Whenever a global style changes the component should adapt to that as well. I chose to create a global sass file which I include into a component when I want to use global styles and add styles which are strictly of importance to the component itself to the component. Furthermore I create partial sass files to create a separation of concerns. So a sass file for base styles and another to save my variables.

<a name="3.1.1"></a>
#### Accomplishments
- [X] Import functions from a separate js file
- [X] Fetch data from App.svelte and pass it to components
- [X] Make routing possible
- [X] Filtering the results from the query
- [X] Repurposing the homepage and create a new region page
- [X] Dynamically get the region names from the results and generate links from them
- [X] Create a CSS structure
- [X] Add some basic styling

<a name="3.1.2"></a>
#### Struggles
- [ ] Deploying App

<a name="3.3"></a>
### Skills gained
* How to import functions
* Exercise with filtering arrays and more complex arrays containing objects
* Found a new approach for using sass with components
* Better understanding about the power and limitations of Svelte overall
