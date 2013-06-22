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
```coffeescript
@found "You", ->
  @message "Think", ->
    @message "Write your idea", "JUMLY", ->
      @create "Diagram"
jumly.css "background-color":"#8CC84B"
```

```html
<img src='http://jumly.herokuapp.com/api/diagrams?data=%40found+%22You%22%2C+-%3E%0A++%40message+%22Think%22%2C+-%3E%0A++++%40message+%22Write+your+idea%22%2C+%22JUMLY%22%2C+-%3E%0A++++++%40create+%22Diagram%22%0Ajumly.css+%22background-color%22%3A%22%238CC84B%22'/>
```
<img src='http://jumly.herokuapp.com/api/diagrams?data=%40found+%22You%22%2C+-%3E%0A++%40message+%22Think%22%2C+-%3E%0A++++%40message+%22Write+your+idea%22%2C+%22JUMLY%22%2C+-%3E%0A++++++%40create+%22Diagram%22%0Ajumly.css+%22background-color%22%3A%22%238CC84B%22'/>
