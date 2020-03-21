## Page layout

### HTML

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <title>Food Hound</title>
  </head>

  <body>
    <nav></nav>
    <!-- main content search and results -->
    <main class="container">
      <!-- search container -->
      <div class="search container"></div>
      <!-- recipes -->
      <div class="recipes"></div>
      <!-- table -->
      <table class="ingredients-table"></table>
    </main>

    <footer class="page-footer red accent-4"></footer>
  </body>
</html>
```
<img alt="interface" src= https://jschrbr.github.io/food-hound/assets/images/user-interface.PNG width= 100%/>

The header of the page includes the site name and also a drop-down box for the user's currency preference controlled by Materialize classes utilised sitewide. Below there is the main body of the page that is broken down into three main elements. Each incorporates id's which are used to link to javascript functionality. These are;

> - the search field within a form tag. The search field is where a user can input the recipe that they are wishing to find and is a simple text input field
> - the returned recipe cards area
> - and the ingredients table.
> - The footer includes a link to this Github.