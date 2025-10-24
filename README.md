# function-to-view-page
# todo.py def show_tasks():     with open("tasks.txt", "r") as f:         tasks = f.readlines()     if not tasks:         print("No tasks yet.")     else:         for i, t in enumerate(tasks, 1):             print(f"{i}. {t.strip()}")  show_tasks()
