

<img width="259" height="72" alt="LOGO" src="https://github.com/user-attachments/assets/4629f865-d179-4dcc-8127-bc5a6a289e70" />

## Introduction
RecipeWise is a web application designed to make cooking easier and more enjoyable every day. Users can search for recipes, view detailed recipe information, and save favorite recipes for easy access. 
### Features
- Search recipes
- Save favorite recipes
- View saved recipes

### Technologies
- Python
- Flask
- TheMealDB API
- Supabase
  
## Installation 
### Prerequisites 
Before installing and running RecipeWise, ensure you have the following: 
- Python 3.14 
- Internet access (required to retrieve recipe data from TheMealDB and connect to Supabase)
### Installation Steps 
1. Download or clone the RecipeWise project files to your computer. 
2. Open a terminal and navigate to the project folder.
3. Install the required packages: pip install flask requests supabase python-dotenv
4. Ensure the .env file is included in the project directory and contains the necessary Supabase credentials. 
    - Supabase_URL= ”https://abjgsrimmsyjgvjxezyy.supabase.co”
    - Supabase_Key= “sb_publishable_pKS7XPkqFelBFTbtlDX20w_0cPvVaj2”
5. Run the application: python3 main.py
6. Open a web browser and go to: http://127.0.0.1:5001/
7. The RecipeWise homepage should appear. You can now search for recipes, view recipe details, and save favorite recipes. 

## Using RecipeWise 
### Search for Recipes 
1. Open RecipeWise.
2. Enter a recipe name in the search bar.
3. Click Search.
4. Matching recipes are displayed.
5. If no matching recipes are found, RecipeWise displays a message prompting the user to try a different search term. 
### View Recipe Details 
1. From the results list, click a recipe card.
2. The Recipe Details page opens.
3. Review ingredients and instructions. 
### Save Favorites 
1. Click the <Add to Favorites> button on the recipe you want to save. 
2. The application redirects you to the Favorites page, where the saved recipe is displayed. 
3. A notification will confirm that the recipe was saved.
### Remove Favorites 
1. Open the Favorites page. 
2. Click the filled-heart icon. 
3. The recipe disappears from the list. 
4. A notification will confirm the recipe was deleted.

## Known Limitations 
- Recipe data is provided by TheMealDB. If the API is unavailable, recipe searches may not return results. 
- Search results are limited to recipes available through TheMealDB. 
- Recipe instructions may appear differently between recipes because RecipeWise displays the instruction format provided by TheMealDB. Some recipes may have inconsistent spacing, line breaks, or formatting. 
- When a recipe is added to Favorites, the application automatically redirects the user to the Favorites page. Users may expect to remain on the Recipe Details page, which can make the navigation behavior unexpected. 
- Favorited recipes cannot be removed directly from the search results page; clicking the filled Favorites icon redirects users to the Favorites page instead. 
- An internet connection is required to search for recipes and access favorite recipes. 

## What if something breaks? 
- If the application does not start, verify Python 3.14 and all required packages are installed. 
- If the webpage does not load, confirm that the Flask application is running and visit http://127.0.0.1:5001/. 
- If recipe searches return no results, check your internet connection and try a different search term. 
- If favorites are not saved, verify the Supabase credentials in the .env file are correct. 

 
## Author
Luisa Carolina Mota Romero
