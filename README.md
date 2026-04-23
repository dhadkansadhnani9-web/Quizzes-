# Quizzes-# --- STUDENT QUIZ APP ---
# A list called 'questions' stores our quiz data.
# Each question is a dictionary with 3 keys: 'question', 'choices', and 'answer'
questions = [
    {
        "question": "What is the capital of France?",
        "choices": ["A) Berlin", "B) Madrid", "C) Paris", "D) Rome"],
        "answer": "C"   # The correct choice letter
    },
    {
        "question": "What is 7 x 8?",
        "choices": ["A) 54", "B) 56", "C) 63", "D) 48"],
        "answer": "B"
    },
    {
        "question": "Which planet is closest to the Sun?",
        "choices": ["A) Venus", "B) Earth", "C) Mars", "D) Mercury"],
        "answer": "D"
    },
    {
        "question": "What color do you get mixing blue and yellow?",
        "choices": ["A) Orange", "B) Purple", "C) Green", "D) Brown"],
        "answer": "C"
    },
    {
        "question": "How many sides does a hexagon have?",
        "choices": ["A) 5", "B) 7", "C) 8", "D) 6"],
        "answer": "D"
    }
]

# 'score' starts at 0. We add 1 every time the student gets one right.
score = 0

# Print a welcome message so the student knows the quiz is starting
print("=== WELCOME TO THE QUIZ! ===")
print("Answer each question by typing A, B, C, or D.\n")

# 'enumerate' gives us both the index number (i) AND the question (q)
# We start counting from 1 (instead of 0) so it shows "Question 1" not "Question 0"
for i, q in enumerate(questions, start=1):

    # Print the question number and the question text
    print(f"Question {i}: {q['question']}")

    # Loop through the list of choices and print each one
    for choice in q["choices"]:
        print("  ", choice)   # Two spaces indent to make it look neat

    # Ask the student to type their answer, then convert it to UPPERCASE
    # so "c" and "C" are both treated the same way
    student_answer = input("Your answer (A/B/C/D): ").strip().upper()

    # Check if the student's answer matches the correct answer
    if student_answer == q["answer"]:
        print("✅ Correct!\n")   # Tell them they got it right
        score += 1              # Add 1 point to their score
    else:
        # Tell them the right answer so they can learn from the mistake
        print(f"❌ Wrong! The correct answer was {q['answer']}.\n")

# --- SHOW FINAL SCORE ---
# After all 5 questions, print a divider line and the final score
print("============================")
print(f"Quiz Over! Your score: {score} / {len(questions)}")
# len(questions) gives us the total number of questions (5), automatically

# Give a message based on how well they did using if/elif/else
if score == 5:
    print("🏆 Perfect score! Outstanding!")
elif score >= 3:
    print("👍 Good job! Keep practicing!")
else:
    print("📚 Keep studying — you'll do better next time!")