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
* exercises: List\<ExerciseResponseDTO\>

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