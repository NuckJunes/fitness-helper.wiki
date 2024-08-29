### ProfileRequestDTO
* username: String
* password: String

### ProfileResponseDTO
* id: int
* username: String

### WorkoutDTO
* name: String
* muscle_group: String
* time: Interval
* imageUrl: String
* exercises: List\<ExerciseDTO\>

### All_Exercise_DTO
* name: String
* muscle: String
* description: String

### ExerciseDTO
* weight: double
* time: interval
* reps: int
* image: String
* All_Exercise: All_Exercise_DTO

### PantryDTO
* amount: double
* measurement: String
* All_Food: All_Food_DTO

### All_Food_DTO
* name: String
* description: String
* type: String
* image: String

### RecipeDTO
* name: String
* course: String
* instructions: List<String>
* ingredients: List<IngredientDTO>
* image: String

### IngredientDTO
* amount: double
* measurement: String
* All_Food: All_Food_DTO