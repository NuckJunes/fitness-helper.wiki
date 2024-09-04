### ProfileRequestDTO
* username: String
* password: String

### ProfileResponseDTO
* id: int
* username: String

### WorkoutRequestDTO
* name: String
* muscle_group: String
* time_minutes: int
* imageUrl: String
* exercises: List\<ExerciseDTO\>

### WorkoutResponseDTO
* id: int
* name: String
* muscle_group: String
* time_minutes: int
* imageUrl: String
* exercises: List\<ExerciseDTO\>

### All_Exercise_DTO
* name: String
* muscle: String
* description: String

### ExerciseDTO
* weight: double
* time_seconds: int
* reps: int
* image: String
* All_Exercise: All_Exercise_DTO

### PantryRequestDTO
* amount: double
* measurement: String
* All_Food: All_Food_DTO

### PantryResponseDTO
* id: int
* amount: double
* measurement: String
* All_Food: All_Food_DTO

### GroceryDTO
* Grocieries: List\<PantryRequestDTO\>

### All_Food_DTO
* name: String
* description: String
* type: String
* image: String

### RecipeRequestDTO
* name: String
* course: String
* instructions: List<String>
* ingredients: List<IngredientDTO>
* image: String

### RecipeResponseDTO
* id: int
* name: String
* course: String
* instructions: List<String>
* ingredients: List<IngredientDTO>
* image: String

### IngredientRequestDTO
* amount: double
* measurement: String
* All_Food: All_Food_DTO

### IngredientResponseDTO
* id: int
* amount: double
* measurement: String
* All_Food: All_Food_DTO