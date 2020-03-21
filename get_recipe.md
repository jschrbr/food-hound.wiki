## Get Recipe

### Javascript

```js
function cardBuilder(content) {
  // build materialize card with jquery functions
  // fills card content with query response
  // renders cards on page
}

function buildQuery() {
  // get form input
  // query the api
  // Loop through results and send content to cardbuilder
  cardBuilder(content);
}

// Form submit event listener
$("form").submit(buildQuery);
```
<!-- <img alt="interface" src= https://jschrbr.github.io/food-hound/assets/images/recipe-cards.PNG width= 100%/> -->



> The code below defines the search bar from the materialize CSS library. The element must be contained inside that input field. Under the section class, materialize cards were utilised to show returned recipes when the user inputs a search query. The structure of the card builder includes an image, a floating button, and a card title. In order for the recipe to render its ingredients list value was assigned to the button. The URL query string is built to get the ID, title, and image, it is used in the below code. We also set up a listener to monitor the change when the user hits ENTER.
