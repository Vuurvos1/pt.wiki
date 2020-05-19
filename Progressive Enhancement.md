# Progressive Enhancement

## Progressive Enhancement

Progressive enhancement is a principle withing web development where websites with modern technology still work in older browsers that don't support these features.

In progressive enhancement, a website or web application is first developed for outdated browsers, surfing while you have disabled certain systems such as JavaScript, various screen resolutions, or a slow connection.

Additional functionality that enriches the user experience is added as a layer on top of the basic version


## Chapter 13: JavaScript And The Browser
Hypertext Transfer Protocol (HTTP) is a protocol for retrieving named resources (chunks of information, such as web pages or pictures). It specifies that the side making the request should start with a line like this, naming the resource and the version of the protocol that it is trying to use:
`GET /index.html HTTP/1.1`

Most protocols are built on top of other protocols. HTTP treats the network as a streamlike device into which you can put bits and have them arrive at the correct destination in the correct order which is a rather diffucult problem.

The Transmission Control Protocol (TCP) is a protocol that addresses this problem. All Internet-connected devices “speak” it, and most communication on the Internet is built on top of it.

A TCP connection works as follows: one computer must be waiting, or listening, for other computers to start talking to it. To be able to listen for different kinds of communication at the same time on a single machine, each listener has a number (called a port) associated with it. Most protocols specify which port should be used by default. For example, when we want to send an email using the SMTP protocol, the machine through which we send it is expected to be listening on port 25.

**The web** \
Each document on the Web is named by a Uniform Resource Locator (URL), which looks something like this:
```
http://eloquentjavascript.net/13_browser.html
|      |                      |              |
protocol       server               path
```

## Chapter 14: The Document Object Model
The *DOM* is organized like a tree, in which elements are arranged hierarchically according to the structure of the document. The objects representing elements have properties such as parentNode and childNodes, which can be used to navigate through this tree.

Tags such as `<body>` and `</body>` enclose other tags, which in turn contain other tags or text. 

**An example HTML document**
```html
<!doctype html>
<html>
  <head>
    <title>My home page</title>
  </head>
  <body>
    <h1>My home page</h1>
    <p>Hello, I am Marijn and this is my home page.</p>
    <p>I also wrote a book! Read it
      <a href="http://eloquentjavascript.net">here</a>.</p>
  </body>
</html>
```

For each box, there is an object, which we can interact with to find out things such as what HTML tag it represents and which boxes and text it contains. This representation is called the Document Object Model, or DOM for short.

**Moving through the tree**
Every node has a parentNode property that points to the node it is part of, if any. Likewise, every element node has a childNodes property that points to an array-like object holding its children.

In theory, you could move anywhere in the DOM tree using just these parent and child links. But JavaScript also gives you access to a number of additional convenience links. 
Similarly, previousSibling and nextSibling point to adjacent nodes, which are nodes with the same parent that appear immediately before or after the node itself. For a first child, previousSibling will be null, and for a last child, nextSibling will be null.

When dealing with a nested data structure, recursive functions are often useful. The following function scans a document for text nodes containing a given string and returns true when it has found one:
```js
function talksAbout(node, string) {
  if (node.nodeType == Node.ELEMENT_NODE) {
    for (let i = 0; i < node.childNodes.length; i++) {
      if (talksAbout(node.childNodes[i], string)) {
        return true;
      }
    }
    return false;
  } else if (node.nodeType == Node.TEXT_NODE) {
    return node.nodeValue.indexOf(string) > -1;
  }
}

console.log(talksAbout(document.body, "book"));
// → true
```
Because childNodes is not a real array, we cannot loop over it with for/of and have to run over the index range using a regular for loop or use Array.from.


**Creating nodes**
```html
<p>The <img src="img/cat.png" alt="Cat"> in the
  <img src="img/hat.png" alt="Hat">.</p>

<p><button onclick="replaceImages()">Replace</button></p>

<script>
  function replaceImages() {
    let images = document.body.getElementsByTagName("img");
    for (let i = images.length - 1; i >= 0; i--) {
      let image = images[i];
      if (image.alt) {
        let text = document.createTextNode(image.alt);
        image.parentNode.replaceChild(text, image);
      }
    }
  }
</script>
```
Given a string, createTextNode gives us a text node that we can insert into the document to make it show up on the screen.


## Elements by tag name exerciste
```javascript
function byTagName(node, tagName) {
  return node.querySelectorAll(tagName);
}

console.log(byTagName(document.body, "h1").length);
// → 1
console.log(byTagName(document.body, "span").length);
// → 3
let para = document.querySelector("p");
console.log(byTagName(para, "span").length);
// → 2
```

## Progressive enhancement in my own app
In the following images, you will see how I am going to implement progressive enhancement in my dating app. 

### A HTML only version
![How the page will look with only HTML](images/progressiveEnhancementHtml.png "How the page will look with only HTML")

### With HTML and CSS
![How the page will look with HTML and CSS](images/progressiveEnhancementHtmlCss.png "How the page will look with HTML and CSS")

### And finally HTML, CSS and javascript
![How the page will look with HTML, CSS and JS](images/progressiveEnhancementHtmlCss.png "How the page will look with HTML, CSS and JS")

### Wireflow
![Wireflow of chat function in my dating app](images/wireflowV1.png.png "Wireflow of chat function in my dating app")


## Sources
Haverbeke., M. (z.d.). JavaScript and the Browser :: Eloquent JavaScript. Geraadpleegd op 11 mei 2020, van https://eloquentjavascript.net/13_browser.html

Haverbeke, M. (z.d.). The Document Object Model :: Eloquent JavaScript. Geraadpleegd op 11 mei 2020, van https://eloquentjavascript.net/14_dom.html

marketingtermen. (z.d.). Wat is progressive enhancement? Geraadpleegd op 10 mei 2020, van https://www.marketingtermen.nl/begrip/progressive-enhancement
