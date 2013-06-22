> ** This API is in progress. Unstable **

Now `http://jumly.herokuapp.com/` provides these REST APIs.

## /api/diagrams
### GET
Responds a png images for a given jumly code.

#### query parameters
* data  
  urlencoded jumly code  
  e.g. `data=%40found+%22You%22`

#### Example
##### A jumly code
```coffeescript
@found "You", ->
  @message "Think", ->
    @message "Write your idea", "JUMLY", ->
      @create "Diagram"
jumly.css "background-color":"#8CC84B"
```

##### \<img> tag
```html
<img src='http://jumly.herokuapp.com/api/diagrams?data=%40found+%22You%22%2C+-%3E%0A++%40message+%22Think%22%2C+-%3E%0A++++%40message+%22Write+your+idea%22%2C+%22JUMLY%22%2C+-%3E%0A++++++%40create+%22Diagram%22%0Ajumly.css+%22background-color%22%3A%22%238CC84B%22'/>
```
##### Image you get
<img src='http://jumly.herokuapp.com/api/diagrams?data=%40found+%22You%22%2C+-%3E%0A++%40message+%22Think%22%2C+-%3E%0A++++%40message+%22Write+your+idea%22%2C+%22JUMLY%22%2C+-%3E%0A++++++%40create+%22Diagram%22%0Ajumly.css+%22background-color%22%3A%22%238CC84B%22'/>

<http://jumly.herokuapp.com/api/diagrams?data=%40found+%22You%22%2C+-%3E%0A++%40message+%22Think%22%2C+-%3E%0A++++%40message+%22Write+your+idea%22%2C+%22JUMLY%22%2C+-%3E%0A++++++%40create+%22Diagram%22%0Ajumly.css+%22background-color%22%3A%22%238CC84B%22>

--------
### POST
Responds body in some formats for a given jumly code.

It supports next.

* image
  * PNG, GIF, JPEG
  * base64 encoded
* text/html

Actually JPEG is NOT recommended because of no transparent background.

And also you can get response body in `base64` if you want.

In addition, `HTML` is available.

#### Headers
* Content-Type  
  `text/jumly+sequence`
  
* Accept  
  `image/png`, `image/png;base64`,  
  `image/gif`, `image/gif;base64`,  
  `image/jpeg`, `image/jpeg;base64`,  
  `text/html`

#### Examples
##### PNG format
Default format is `PNG` if accept header is missing.  
Binary data is responded.
```bash
curl -XPOST \
     -H"content-type:text/jumly+sequence" \
     jumly.herokuapp.com/api/diagrams \
     -d "\@found 'You'" 
```

##### Base64-encoded
Base64-encoded body is responded.
```bash
curl -XPOST \
     -H"content-type:text/jumly+sequence" \
     -H"accept:image/png;base64" \
     jumly.herokuapp.com/api/diagrams \
     -d "\@found 'You'" 
iVBORw0KGgoAAAANSUhEUgAAAHEAAABW...
```

##### HTML format
```bash
curl -XPOST \
     -H"content-type:text/jumly+sequence" \
     -H"accept:text/html" \
     jumly.herokuapp.com/api/diagrams \
     -d "\@found 'You'" 
```
```html
<link rel="stylesheet" href="http://jumly.herokuapp.com/release/jumly.min.css"/>
<div class="sequence-diagram diagram" style="width: 100px; "><div class="participant found" style="left: 0px; "><div class="name">You</div></div><div class="interaction activated"><div class="occurrence leftmos
```