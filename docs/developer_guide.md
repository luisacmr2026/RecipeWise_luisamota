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
- #### Search for recipes.
  - Users enter a search keyword (input string).
  - RecipeWise sends the search keyword to TheMealDB API.
  - TheMealDB returns recipe data.
  - RecipeWise displays the search results to the user (output). 
   
- #### View recipe details.
   - hola
     

- #### Save recipes to Favorites.
   - User selects saved recipe.
   - RecipeWise retrieves the user ID and recipe ID.
   - RecipeWise sends the information to Supabase.
   - Supabase stores information (user ID and recipe ID).
   - The recipe ID is used to retrieve the saved recipe list.  
     
- #### View and manage saved favorites.
   - hola
     


### Code Walkthrough
#### Recipe Search 
- ##### User Flow
   - <img width="2841" height="5896" alt="Search-Recipe" src="https://github.com/user-attachments/assets/62224f24-107b-4017-ba41-cd82a70cafcd" />
- ##### Code Flow 

#### Recipe Details 
- ##### User Flow
    <img width="1160" height="4796" alt="View_Recipe_Details_Flow" src="https://github.com/user-attachments/assets/18b79bdd-66a1-455c-93f9-111b4d009244" />
- ##### Code Flow 

#### Save Favorites 
- ##### User Flow 
    <img width="1160" height="4524" alt="Save_Favorite_Flow" src="https://github.com/user-attachments/assets/a61e15c2-88b0-443b-8f65-083dcf806865" />
- ##### Code Flow
#### Remove Favorites 
- ##### User Flow
    <img width="1160" height="7080" alt="Remove_Favorite_Flow" src="https://github.com/user-attachments/assets/63c1aff4-5f55-4407-97dd-67798e383603" />
- ##### Code Flow 


