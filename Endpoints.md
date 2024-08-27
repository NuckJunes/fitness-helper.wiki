### GET /Workout/{profile}/
* Retrieves all workouts associated with the profile ID.
* Body: 
* Response: WorkoutDTO

### POST /Workout/{profile}/
* Posts a workout to the profile.
* Body: WorkoutDTO
* Response: WorkoutDTO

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

