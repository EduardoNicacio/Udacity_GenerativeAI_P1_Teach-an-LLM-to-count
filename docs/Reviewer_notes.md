# Reviewer Notes

Congratulations! You have successfully completed the project! It has been a pleasure reviewing your work, and I am thrilled to see such a high-quality submission.

For your format_reward_func The logic is sound, the regex is robust for this use case, and the final reward distribution [-0.5, 0.25, 0.25, 0.5, 1.0] exactly matches the expected behavior for training an R1-style reasoning model.

You have demonstrated a strong grasp of LLM fine-tuning and prompt engineering. This is a significant milestone - take a moment to celebrate! I’m looking forward to seeing how you apply these skills in your next challenge.

## Model Setup

### Configure the LoRA model with valid parameters

- The submission includes code that applies LoRA (e.g., via PEFT) to the chosen base LLM.
- LoRA hyperparameters are explicitly set and valid
  - `lora_rank` one of 8, 16, 32, 64, 128
  - target modules includes `q_proj`, `k_proj`, `v_proj`, `o_proj` and/or `gate_proj`, `up_proj`, `down_proj`
  - The configuration is used to successfully instantiate a trainable model without runtime errors prior to training.

## Baseline Prompting

### Establish a baseline solution using prompting only (CoT with one example)

- The submission demonstrates a single-example Chain-of-Thought (CoT) prompt attempting the letter-counting task without additional fine-tuning.
- At least one concrete input–output example (one-show) is shown, with the model’s reasoning (step-by-step) visible in the output.

## Reward Design & Validation

### Implement and validate rewards function for the task

The code you provided is Correct. It meets all the requirements outlined in the prompt specifications. You have correctly filled in the TODO sections with logic that provides positive rewards for desired behaviors (correct numbering, exact spelling matches, correct formatting) and negative rewards/penalties for undesired behaviors.

Here is a validation of your submission against the requirements:

- a. Positive/Negative Rewards defined: Yes. You used += for matches and -= for mismatches across the functions.
- b. Covers all aspects:
  - **Numbering: numbering_reward_func checks sequence and length.
  - **Spelling: spelling_reward_func checks exact match and character set differences.
  - **Counting: counting_reward_func verifies the "X so far" logic.
  - **Formatting: format_reward_func checks for XML tags and integer answers.
  - **Correctness: correct_answer_reward_func compares the final extraction to the ground truth.
    - Validation Assertions: The logic in your functions guarantees that the "Better" response yields a higher score than the "Worse" response in the provided examples.
- The submission defines rewards that are positive for correct/desired behavior and negative for incorrect/undesired behavior.
- Rewards cover, at minimum, the following aspects: numbering, spelling, counting, formatting, correctness
- The validation at the ends of the cells demonstrates that the reward(s) have a higher value for a correct sample and a lower value for an incorrect sample.

## Training & Monitoring

### Execute a longer training session and monitor progress

- A longer training run is executed (more steps/epochs than the quick pass).
- The submission reports mean correctness reward over time (table, log, or plot).
- The mean correctness reward shows an increasing trend over training (as required in the instructions), or the learner explains anomalies with evidence (e.g., unstable runs, GPU limits) and attempts a remedial configuration.

## Final Comparison

### Demonstrate the baseline model and the fine-tuned model on the letter-counting task

The submission shows both the fine-tuned and the original (pretrained) model on at least one example from the project dataset.
