Accuracy
Dataset Description
The accuracy.csv file is a simple, dummy dataset containing information about a set of user trials. It includes the following columns:
user_id: Identifier for the user.
trial_number: Sequential number of each trial attempt.
correct_answer: The expected correct answer for each trial.
user_response: The answer provided by the user.
response_time: Time taken by the user to respond (in seconds).
is_correct: Boolean value indicating whether the user's response was correct (True) or incorrect (False).

Behavioral Varibility
Dataset Description
It is a dataset that records behavioral performance on a trial-by-trial basis. It contains the following columns:
user_id: A unique identifier for each user or participant.
trial_number: The sequential number of each trial for the user.
reaction_time_sec: Reaction time for each trial, in seconds.
accuracy: Indicates whether the user's response in each trial was correct (1 = correct, 0 = incorrect).

Cognitive Load
Dataset Description
The dataset input_cognitive_load_data.csv is a simulated example designed to represent user typing behavior across multiple trials. It includes the following columns:
user_id: Unique identifier for the user (e.g., participant ID).
trial_number: Sequential number of each typing trial.
input_length: Number of characters typed in each trial.
backspace_count: Number of backspace key presses in each trial, indicating corrections or errors.
typing_duration: Total time taken to complete typing in each trial (in seconds).
pause_count: Number of pauses detected during typing, indicating breaks or hesitations.

Distraction
Dataset Description
The file distraction_mind_wandering_data.csv is a synthetic dataset representing trial-level behavioral data aimed at detecting distraction or mind-wandering events. It contains the following columns:
user_id: Participant identifier.
trial_number: Sequential trial index.
stimulus_time: Timestamp when the stimulus was presented.
response_time: Timestamp when the response was made.
reaction_time_sec: Reaction time in seconds for each trial.
missed_response: Boolean indicating whether the response was missed.
accuracy: Binary indicator of whether the response was correct (1 = correct, 0 = incorrect).

Engagement
Dataset Description
The file engagement_data.csv contains synthetic trial-level data representing user engagement during task performance. The dataset includes:
user_id: Identifier for the participant.
trial_number: Sequential number for each trial.
interaction_count: Number of interactions (e.g., clicks, key presses) during the trial.
response_time_sec: Time in seconds taken to respond in the trial (may contain missing values).
response_submitted: Boolean indicating if a response was submitted.
time_on_task_sec: Total time spent on the task during the trial, in seconds.
