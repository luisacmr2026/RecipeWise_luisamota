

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
  - RecipeWise uses TheMealDB API to retrieve recipe information. No additional installation or API key is required from the user.
- Supabase
  - RecipeWise uses Supabase for data storage. The application reads the Supabase URL and API key from environment variables stored in a .env
    file. The .env file is not included in the GitHub repository because it contains project-specific credentials and is excluded through
    .gitignore.
  
## Installation 
### Prerequisites 
Before installing and running RecipeWise, ensure you have the following: 
- Python 3.14 
- Internet access (required to retrieve recipe data from TheMealDB and connect to Supabase)
### Installation Steps 
1. Download or clone the RecipeWise project files to your computer. 
2. Open a terminal and navigate to the project folder.
3. Install the required packages: _pip install -r requirements.txt_
4. Create a .env file in the project root folder and add:
    - Supabase_URL= ”https://abjgsrimmsyjgvjxezyy.supabase.co”
    - Supabase_Key= “sb_publishable_pKS7XPkqFelBFTbtlDX20w_0cPvVaj2”
  
  > [!IMPORTANT]
  > For security reasons, the .env file is not included in the GitHub repository because it is listed in .gitignore. The Supabase
    credentials must be provided separately.

## Project Structure
- main.py
- supabase_client.py
- docs 
    - project-spec.pdf
    - review-document.pdf
    - sketch.pdf
- templates
    - index.html
    - recipe_details.html
    - favorites.html

5. Run the application: _python3 main.py_
6. Open a web browser and go to: http://127.0.0.1:5001/
7. The RecipeWise homepage should appear. You can now search for recipes, view recipe details, and save favorite recipes.

## Using RecipeWise 
### Search for Recipes 
1. Open RecipeWise.
2. Enter a recipe name in the search bar.
3. Click Search.
4. Matching recipes are displayed.
5. If no matching recipes are found, RecipeWise displays a message prompting the user to try a different search term.
   <img width="1510" height="745" alt="Search-Page" src="https://github.com/user-attachments/assets/fa4f642c-7ca6-431c-a7b4-a811acb35802" />
   <img width="1505" height="752" alt="Search-Results" src="https://github.com/user-attachments/assets/93a00cd3-a78e-4b2f-a5fb-b0a59e6805e6" />
   <img width="1511" height="745" alt="Error" src="https://github.com/user-attachments/assets/a6f05ec8-1238-4700-a521-5ef4a4f31523" />

### View Recipe Details 
1. From the results list, click a recipe card.
2. The Recipe Details page opens.
3. Review ingredients and instructions.
   <img width="1512" height="765" alt="Recipe Detail Page" src="https://github.com/user-attachments/assets/ee80d1a4-dbbc-41a4-af41-2eb39f9ea1cd" />

### Save Favorites 
1. Click the Add to Favorites button on the recipe details page.
2. The application redirects you to the Favorites page, where the saved recipe is displayed. 
3. A confirmation message is displayed, and the recipe appears on the Favorites page.
   <img width="1496" height="715" alt="Save-Favorites" src="https://github.com/user-attachments/assets/55e09721-374a-43c4-83ba-e52928d9d7b8" />

### Remove Favorites 
1. Open the Favorites page. 
2. Click the filled-heart icon. 
3. The recipe disappears from the list. 
4. A notification will confirm the recipe was removed from Favorites.
   <img width="1512" height="733" alt="Favorite-Removed" src="https://github.com/user-attachments/assets/2062a96c-730c-4bca-bb70-eaa36ede37f1" />
   <img width="1502" height="760" alt="No-Favorites" src="https://github.com/user-attachments/assets/5476ebba-a02d-4790-9229-51ea8bb5b514" />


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
- If favorites are not being saved, verify that the Supabase credentials in the .env file are correct and that an internet connection is available.

 
## Author
Luisa Carolina Mota Romero
