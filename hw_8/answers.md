## Why does priceRange belong in the Model?
A restaurant's price range is about the restaurant so it belongs in the Model just like name, rating, and cuisine.
Keeping it there means the price display and the “Show Inexpensive” filter can both draw from the same place.

## 1. What problem does MVC help solve?
MVC helps keep code organized by separating the data, how it is displayed, and how the app responds to user actions. If everything is mixed together, changing one thing, like adding a price field or redesigning the cards, could affect other parts of the app. Separating these responsibilities makes the code easier to understand, test, and update.

## 2. Why should the Controller not contain the rule restaurant.rating >= 4.5?
The rule belongs in the Model because it is related to the data. If the rule were in the Controller, other features would have to repeat the same logic, and changing the rating threshold would mean updating it in multiple places. Keeping it in the Model makes it easier to reuse and test. The Controller should just handle the user’s action and pass the results to the View.

## 3. If cards were replaced with a table, which component would change most?
The View would change the most because it controls how the data looks on the page. The `displayRestaurants()` function would need to create table rows instead of cards. The Model would still provide the same restaurant data, and the Controller would still send that data to the View, so those parts would not need to change.

## 4. Does MVC require three separate JavaScript files?
No. It is a design pattern that separates the responsibilities of the Model, View, and Controller. They could all be in one file as long as each part has a clear role. Using separate files can still help keep the code organized and easier to find.

## 5. If data came from a REST API, which component should manage it?
The Model should manage the data because it is responsible for the application’s data, regardless of where it comes from. A function like `loadRestaurants()` could fetch the data from the API and process the response. The View would still display the data the same way, while the Controller would handle when to load the data and pass it to the View.

## MVC Detective: Identify Design Problem and rewrite it

```js
showTopRatedButton.addEventListener("click", function () {
    const topRated = restaurantModel.restaurants.filter(function (restaurant) {
        return restaurant.rating >= 4.5;
    });
    restaurantView.displayRestaurants(topRated);
});
```

Answer: The filtering rule is written inside the controller's handler.
It's reaching directly into `restaurantModel.restaurants` instead of asking the Model for the data it needs. The controller is only meant to coordinate between the Model and View. Move the rule into a Model function and have the Controller call it.

```js
// model.js
getTopRatedRestaurants: function () {
    return this.restaurants.filter(function (restaurant) {
      return restaurant.rating >= 4.5;
    });
},

// controller.js
showTopRatedButton.addEventListener("click", function () {
      const restaurants = restaurantModel.getTopRatedRestaurants();
      restaurantView.displayRestaurants(restaurants);
});
```