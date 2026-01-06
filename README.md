import time

# Quiz questions stored as a list of dictionaries
questions = [
    {
        "question": "What is the output of print(2 ** 3)?",
        "options": ["A. 6", "B. 8", "C. 9", "D. 12"],
        "answer": "B"
    },
    {
        "question": "Which keyword is used to define a function in Python?",
        "options": ["A. func", "B. define", "C. def", "D. function"],
        "answer": "C"
    },
    {
        "question": "Which data type is immutable?",
        "options": ["A. List", "B. Set", "C. Dictionary", "D. Tuple"],
        "answer": "D"
    },
    {
        "question": "What does len() do?",
        "options": ["A. Adds elements", "B. Counts elements", "C. Removes elements", "D. Sorts elements"],
        "answer": "B"
    }
]

def start_quiz():
    score = 0
    total_questions = len(questions)

    print("\n🧠 Welcome to the Python Quiz!")
    print("You have 30 seconds to complete the quiz.\n")

    start_time = time.time()
    time_limit = 30  # seconds

    for q in questions:
        # Check timer
        elapsed_time = time.time() - start_time
        if elapsed_time > time_limit:
            print("\n⏰ Time's up!")
            break

        print(q["question"])
        for option in q["options"]:
            print(option)

        user_answer = input("Enter your answer (A/B/C/D): ").upper()

        if user_answer == q["answer"]:
            print("✅ Correct!\n")
            score += 1
        else:
            print(f"❌ Wrong! Correct answer is {q['answer']}\n")

    print("📊 Quiz Completed!")
    print(f"Your Score: {score}/{total_questions}")

    percentage = (score / total_questions) * 100
    print(f"Percentage: {percentage:.2f}%")

    if percentage >= 70:
        print("🎉 Great job!")
    elif percentage >= 40:
        print("🙂 Good effort!")
    else:
        print("😕 Needs improvement!")

# Run the quiz
start_quiz()
