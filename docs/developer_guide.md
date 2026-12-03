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
- Search for recipes. 
- View recipe details. 
- Save recipes to Favorites. 
- View and manage saved favorites.

## Code Walkthrough
### Recipe Search 
#### User Flow 
#### Code Flow 

### Recipe Details 
#### User Flow 
#### Code Flow 

### Save Favorites 
#### User Flow 
#### Code Flow 

### Remove Favorites 
#### User Flow 
#### Code Flow 


