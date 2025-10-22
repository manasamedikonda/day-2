# todo.py
# ---------------------------------------
# Simple Console-Based To-Do List Application
# ---------------------------------------

# This application allows the user to:
# 1. Add new tasks
# 2. View all tasks
# 3. Remove completed tasks
# 4. Automatically save tasks in a text file for persistence

# File name where tasks are stored
TASK_FILE = "tasks.txt"

# Function to load tasks from the file
def load_tasks():
    try:
        with open(TASK_FILE, "r") as file:
            tasks = [line.strip() for line in file.readlines()]
        return tasks
    except FileNotFoundError:
        return []  # Return empty list if file doesn't exist

# Function to save tasks to the file
def save_tasks(tasks):
    with open(TASK_FILE, "w") as file:
        for ta…
