AI Feature Design

1. Selected AI Feature

The selected AI feature for the Smart Team Task Manager is AI-Based Task Priority Suggestion.

This feature analyzes a task's title and description and suggests whether the task should have high, medium, or low priority.

2. Prompt

The AI model receives the following instruction:

"You are an assistant for a task management system. Analyze the task title and description. Suggest one priority: high, medium, or low. Return only a valid JSON object."

3. Input

The input contains the task title and description.

Example:

{
  "title": "Fix login security issue",
  "description": "Users may access accounts without proper authentication."
}

4. Output

The AI model should return a JSON response.

Example:

{
  "priority": "high"
}

5. Output Validation

Before using the AI response, the server must check:

- The response is valid JSON.
- The priority field exists.
- The priority value is only high, medium, or low.
- The response is not empty.

If the response is invalid, the server should reject it and use a safe default or ask the user to select a priority manually.

The AI suggestion should not automatically change the task without user confirmation.

6. Demo Plan

To demonstrate this feature:

1. Open the Task Manager application.
2. Enter a task title and description.
3. Send the information to the AI service.
4. Display the suggested priority.
5. Let the user accept or reject the suggestion.

7. Conclusion

AI-Based Task Priority Suggestion can help users organize their tasks more effectively.

The AI provides a recommendation, but the final decision belongs to the user.

This feature is a proposed design and is not currently implemented or connected to a real AI service in the project.
