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

Hesitation Based Confidence
Dataset Description
The file hesitation_based_confidence_data.csv is a synthetic dataset capturing user response behavior on a trial-by-trial basis. It includes:
user_id: Participant identifier.
trial_number: Sequential trial index.
stimulus_display_time: Timestamp when the stimulus was presented.
first_action_time: Timestamp of the user's first action during the trial.
final_response: The user's final response for the trial.
accuracy: Indicator of whether the response was correct (1 = correct, 0 = incorrect).
hesitation_time_sec: Duration (in seconds) from stimulus display to first action, representing hesitation.

Reaction time
Dataset Description
The file reaction_time_sample.csv contains synthetic trial-level data recording task stimulus and response times. The dataset includes the following columns:
trial_id: Unique identifier for each trial.
stimulus_time: Timestamp when the stimulus was presented.
response_time: Timestamp when the response was recorded.
reaction_time_ms: Reaction time in milliseconds (may be pre-calculated).

Task Completion
Dataset Description
The file task_completion_data.csv contains synthetic trial-level data capturing user task presentation and completion status. The dataset includes the following columns:
user_id: Identifier for the user.
trial_number: Sequential index of each trial.
task_presented: Boolean indicating whether a task was presented in the trial.
response_submitted: Boolean showing if the user submitted a response for the task.
completion_time_sec: Time in seconds taken by the user to complete the task (may be blank if not completed).

Working Memory Capacity
Dataset Description
The file working_memory_capacity_data.csv contains synthetic trial-level data from an n-back working memory task. The dataset includes the following columns:
user_id: Identifier for the participant.
trial_number: Sequential number of each trial.
n_back_level: The n-back difficulty level for the trial (e.g., 1-back, 2-back, 3-back).
stimulus: The stimulus presented in the trial.
correct_answer: The expected correct response (boolean).
user_response: The response given by the user (boolean).
response_time_sec: Time taken to respond in seconds.
