## Ingredient lookup

### Javascript

```js
function ingredientsBuilder(content) {
  // build materialize card with jquery functions
  // fills card content with query response
  // renders cards on page
}

function getIngredients() {
  // get form input
  // query the api
  // Loop through results and send content to cardbuilder
  ingredientsBuilder(content);
}

function cardBuilder(content) {
  $(".btn-floating").on("click", getIngredients);
}
```

<img alt="button" src= https://jschrbr.github.io/food-hound/assets/images/ingredients-list.PNG width= 100%/>

> The code below defines the search URL using the recipe ID that is stored in the recipe card button value. The structure of the ingredients in a row within a table and is built within the `ingredientsBuilder` function and appended to the HTML. The URL query that was built with the recipe ID is used to make the AJAX call The listener for the ingredients call is built within the `buildQuery` function so that once a recipe card is created the button on it is being listened to. The response needs to be rendered to the page using the JQuery link to the HTML ID "ingredients-list"
