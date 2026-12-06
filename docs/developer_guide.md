# 👨‍💻 Developer Guide
## Overview
RecipeWise is a Flask-based web application that allows users to search for recipes using TheMealDB API and save favorite recipes using Supabase. The application provides recipe search, recipe details, and persistent favorite storage. 
## Final Implemented Features 
The final version of RecipeWise successfully implements all features described in the final project specification. The application allows users to search for recipes, view detailed recipe information, save favorite recipes, and access saved recipes through a persistent favorites system backed by Supabase.  

### Implemented Features 
#### 1. External Services Integration
RecipeWise integrates with two external services: 
- TheMealDB API for recipe search and recipe information retrieval. 
- Supabase for storing and retrieving favorite recipes. 
#### 2. Recipe Search
   Users can search for recipes by entering keywords into the search bar. RecipeWise 	sends the search query to TheMealDB API and displays matching recipes returned by the 	service. 
#### 3. Recipe Details Page
   Users can select a recipe card from the search results to view detailed information, including the recipe name, ingredients, cooking instructions, and recipe image. 
#### 4. Favorites Management
   Users can save recipes for future reference using the Add to Favorites button. Saved recipes remain available between sessions through integration with Supabase. 
#### 5. Favorites Page
   Users can navigate to the Favorites page to view previously saved recipes and reopen recipe details when needed.  

### Scope Verification 
All functionality identified in the final project specification was implemented in the completed application. User authentication and account management were intentionally excluded from the project scope as specified during planning. 

## Installation, Deployment, and Admin Issues 
### Application Configuration 
RecipeWise requires valid Supabase configuration values to connect to the favorites database. These values are loaded at runtime and are not stored directly in the source code.  

Developers should ensure the appropriate Supabase URL and API key are available before running the application. The application will be unable to save or retrieve favorite recipes if these configuration values are missing or invalid. 

Supabase configuration values should not be hardcoded into the application. Configuration data should be stored separately from the source code and excluded from version control to prevent accidental exposure of project credentials. 
### Python Dependencies 
All required third-party Python packages are listed in requirements.txt: 
- Flask 
- requests 
- supabase 
- python-dotenv 

Install dependencies using:  

_pip install -r requirements.txt_

### Administration Notes 
RecipeWise does not require administrator privileges, local database installation, database migrations, or special deployment procedures. The application is designed to run locally using Flask and relies on cloud-hosted services for recipe retrieval and persistent storage. 

### Development Considerations 
- RecipeWise depends on two external services: TheMealDB for recipe retrieval and Supabase for favorites storage. 

- An active internet connection is required for recipe searches, recipe details retrieval, and favorites management. 

- Changes to the TheMealDB or Supabase APIs may require updates to the application's implementation. 

- If either external service becomes unavailable, portions of the application may not function correctly until service is restored.

## User Interaction and Code Walkthrough  
The primary user flow of RecipeWise consists of four main actions: 
### User Interaction
#### <ins> Search for recipes. </ins>
   1. Launch the RecipeWise application.
   2. Enter a recipe name, ingredient, or keyword in the search bar.
   3. Click Search.
   4. Browse the list of matching recipes returned by TheMealDB API.

#### <ins> View recipe details. </ins>
   1. Select a recipe from the search results.
   2. Review the recipe information, including:
      - Recipe image
      - Recipe name
      - Area/Cuisine
      - Ingredients
      - Cooking instructions

#### <ins> Save recipes to Favorites. </ins>
   1. Open a recipe's detail page.
   2. Click the Add to Favorite button.
   3. The recipe is saved to the user's favorites list in Supabase.
   4. The application automatically navigates to the Favorites page.
     
#### <ins> View and manage saved favorites. </ins>
View Favorites
   1. Open the Favorites page.
   2. Browse all previously saved recipes.
   3. Select any recipe to view its details.
   
Remove Favorites
   1. Open the Favorites page.
   2. Locate the recipe to be removed.
   3. Click the remove/unfavorite option.
   4. The recipe is deleted from the favorites list and no longer appears on the page.

#### Known User Flow Limitations
- After a recipe is added to favorites, the application automatically redirects the user to the Favorites page.
- Recipe instructions may appear with different formatting because instruction data is provided directly by TheMealDB and varies between recipes.
- Clicking the filled heart icon for a favorited recipe from the search results page redirects the user to the Favorites page rather than immediately removing the recipe from favorites.

### Code Walkthrough
#### Code Flow Summary
| Feature | Main Function/Route | External Service | Output |
|----------|----------|----------|----------|
| Search Recipe | `search_recipes(recipe_name)` | TheMealDB API | List of matching recipes |
| Recipe Details | `get_recipe_details(meal_id)` | TheMealDB API | Detailed recipe information |
| Save Favorite | `save_recipe(meal_id)` | Supabase | Stores recipe in Favorites |
| Remove Favorite | `remove_favorites(meal_id)` | Supabase | Removes recipe from Favorites |


#### Recipe Search 
- ##### User Flow
    <img width="700" height="1454" alt="Search-Recipe" src="https://github.com/user-attachments/assets/62224f24-107b-4017-ba41-cd82a70cafcd" />
- ##### Code Flow
   - The user enters a recipe name in the search bar on the home page.
   - Flask receives the search request.
   - The application calls the search_recipes(recipe_name) function.
   - The function sends a request to TheMealDB API using the recipe name entered by the user.
   - The API returns matching recipes in JSON format.
   - The application processes the response data.
   - Flask sends the results to the template and displays them on the page.
     
#### Recipe Details 
- ##### User Flow
    <img width="1160" height="4796" alt="View_Recipe_Details_Flow" src="https://github.com/user-attachments/assets/18b79bdd-66a1-455c-93f9-111b4d009244" />
- ##### Code Flow
   - The user clicks a recipe card from the search results page.
   - Flask receives the selected recipe's meal_id.
   - The get_recipe_details(meal_id) function is called.
   - The function sends a request to TheMealDB API using the selected meal_id.
   - The API returns detailed recipe information in JSON format.
   - The application extracts the recipe data from the response.
   - Flask passes the data to recipe_details.html.
   - The recipe details page displays the recipe name, image, ingredients, measurements, and cooking instructions

#### Save Favorites 
- ##### User Flow 
    <img width="1160" height="4524" alt="Save_Favorite_Flow" src="https://github.com/user-attachments/assets/a61e15c2-88b0-443b-8f65-083dcf806865" />
- ##### Code Flow
   - The user clicks the Favorite button on the recipe details page.
   - Flask receives the selected recipe's meal_id.
   - The save_recipe(meal_id) function is called.
   - The function retrieves the recipe details using get_recipe_details(meal_id).
   - The application checks the Supabase favorites table to determine whether the recipe has already been saved.
   - If the recipe already exists, a warning message is returned and a duplicate record is not created.
   - If the recipe does not exist, the recipe information is inserted into the Supabase favorites table.
   - A success message is returned and the recipe becomes available on the Favorites page.

#### Remove Favorites 
- ##### User Flow
    <img width="1160" height="7080" alt="Remove_Favorite_Flow" src="https://github.com/user-attachments/assets/63c1aff4-5f55-4407-97dd-67798e383603" />
- ##### Code Flow
   - The user clicks the Remove button on a favorited recipe.
   - Flask sends a POST request to the /favorites/remove/<meal_id> route.
   - The remove_favorites(meal_id) function is called.
   - The application deletes the matching recipe from the Supabase favorites table using the recipe's meal_id.
   - The updated favorites list is retrieved from Supabase.
   - The total number of saved recipes is recalculated.
   - A success message is generated to inform the user that the recipe was removed.
   - Flask renders favorites.html with the updated favorites list.

### Known Issues and Limitations
#### Minor Issues
Recipe Instruction Formatting
- Recipe instructions are retrieved directly from TheMealDB API. Because formatting varies between recipes, some instructions may appear inconsistently formatted.

Favorites Navigation Behavior
- When a user saves a recipe to their favorites, the application automatically redirects them to the Favorites page. While this confirms that the recipe was successfully saved, it interrupts the user's browsing flow by taking them away from the Recipe Details page.

Favorites Removal from Search Results
- Recipes that have already been favorited are indicated with a filled heart icon in the search results. Clicking this icon does not remove the recipe from favorites. Instead, the user is redirected to the Favorites page and informed that the recipe has already been saved. Users must remove recipes directly from the Favorites page.

#### Major Limitations
<ins> Dependence on External Services </ins>
- RecipeWise relies on both TheMealDB API and Supabase services. If either service is unavailable, has connectivity issues, or returns unexpected data, features may not work correctly.

<ins> Internet Connection Requirement </ins>
- The application requires an active internet connection to retrieve recipe information from TheMealDB and to access favorites stored in Supabase. Offline functionality is not currently supported.

<ins> Recipe Availability </ins>
- RecipeWise can only display recipes that exist within TheMealDB database. Searches for recipes that are not available through the API will return no results.

### Future Work 
Enhancements that could improve the functionality and user experience of RecipeWise in future versions of the application.

<ins> Improved Favorites Management </ins>
- Allow users to add and remove recipes directly from the search results page without being redirected to the Favorites page.

<ins> Enhanced Navigation Flow </ins>
- Provide users with the option to remain on the Recipe Details page after saving a favorite recipe, creating a smoother browsing experience.

<ins> Recipe Filtering and Sorting </ins>
- Integrate filtering options such as cuisine type, meal category, and ingredient-based searches to help users find recipes more efficiently.(Nice to have)

<ins> Improved Instruction Formatting </ins>
- Process recipe instructions before display to provide a more consistent and readable layout regardless of how the information is returned by TheMealDB API.

<ins> Additional Recipe Information </ins>
- Integrate external nutrition APIs to provide nutritional information, calorie counts, and dietary indicators for recipes when available.

## Author
Luisa Carolina Mota Romero
