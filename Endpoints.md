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

### GET /All_Exercises
* Retrieves all possible exercises
* Body:
* Response: All_ExerciseDTO

### POST /All_Exercises
* Adds a workout to the all_exercises table
* Body: All_ExerciseDTO
* Response: All_ExerciseDTO

### DELETE /All_Exercises/{All_ExerciseID}
* Deletes the exercise from the all_exercises table
* Body: 
* Response: 
