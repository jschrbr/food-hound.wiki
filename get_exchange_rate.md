## Get exchange rate

### HTML

```html
<div class="input-field">
  <select>
    <option value="0">...</option>
    ... ... ...
  </select>
</div>
```
<img alt="button" src= https://jschrbr.github.io/food-hound/assets/images/currency-converter-dropdowm.PNG width= 100%/>

> The below code defines the dropdown component from the materialize CSS library. The element must be contained inside an input field. select tag is declared with nest options, each option holds a value used when querying https://free.currencyconverterapi.com/.

### Javascript

```js
const currencySelect = $("select");

function getExchRate() {
  // Get selection from local storage
  // Validate for initial use
  // make api call
  // save rate to html attribute
}

getExchRate();

function getIngredients() {
  // grab rate from html
  // rate * ingredientPrice;
}

currencySelect.on("change", function() {
  // save selection to
  getExchRate();
});
```


> First we define some constants used throughout the code. Then we define the function then call it immediately. The code initially ensures there is a currency value for the API call. It does so by checking the `localStorage` for a previously selected option, otherwise assigning a default value `"AUD"`. The below jquery function renders the dropdown element, incase a value was retrieved from local storage The URL query string is built with the validated currency, and used in the below code. The exchange rate is then set to an attribute named `"data-exch-rate"` Finally we set up a listener, to monitor for a change in the dropdown selection. The selection is saved to local storage, and the `getExchRate()` function is called. Where the selection is retrieved from local storage.
