### POST /Login
* Logs the user into the system
* Body: ProfileRequestDTO
* Response: ProfileResponseDTO

### GET /Workout/{profileID}/
* Retrieves all workouts associated with the profile ID.
* Body: 
* Response: WorkoutResponseDTO

### POST /Workout/{profileID}/
* Posts a workout to the profile.
* Body: WorkoutRequestDTO
* Response: WorkoutResponseDTO

### PATCH /Workout/{workoutID}
* Updates a workout with new information
* Body: WorkoutRequestDTO
* Response: WorkoutResponseDTO

### DELETE /Workout/{workoutID}
* Deletes the workout from the DB
* Body: 
* Response: 

### GET /All/Exercises
* Retrieves all possible exercises
* Body:
* Response: All_ExerciseDTO

### GET /All/Food
* Retrieves all rows in the all_food table
* Body: 
* Response: All_Food_DTO

### GET /Pantry/{profileID}
* Retrieve all food items in the pantry
* Body: 
* Response: PantryResponseDTO

### POST /Pantry/{profileID}
* Add a new pantry item to the pantry table
* Body: PantryRequestDTO
* Response: PantryResponseDTO

### PATCH /Pantry/{pantryID}
* Edits the current pantry entry with new values
* Body: PantryRequestDTO
* Response: PantryResponseDTO

### DELETE /Pantry/{pantryID}
* Deletes the current pantry item
* Body: 
* Response: 

### PATCH /Grocery
* Adds selected grocery items to the pantry
* Body: GroceryDTO
* Response: 

### GET /Recipe/{profileID}
* Retrieves all recipes associated with the profile id
* Body: 
* Response: RecipeResponseDTO

### POST /Recipe/{profileID}
* Adds a new recipe to the given profile
* Body: RecipeRequestDTO
* Response: RecipeResponseDTO

### PATCH /Recipe/{recipeID}
* Edits the current recipe with new values
* Body: RecipeRequestDTO
* Response: RecipeResponseDTO

### DELETE /Recipe/{recipeID}
* Deletes the recipe from the table
* Body:
* Response: 