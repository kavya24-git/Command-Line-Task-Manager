# Command-Line-Task-Manager
A clean and simple command-line interface (CLI) task manager built in Python to add, view, complete, and manage tasks with local persistent storage using JSON.

---

## 📌 Features
- **Add Tasks**: Quickly create new tasks.
- **View Tasks**: Display all pending and completed tasks.
- **Persistent Storage**: Saves task status automatically in a `tasks.json` file.
- **Error Handling**: Friendly messages for missing files or invalid options.

---

## 🛠️ Python Version & Libraries Used
- **Python Version**: Python 3.10+
- **Libraries**: 
  - Standard Python libraries (`json`, `os`, `sys`, `argparse`)

---

## 🚀 How to Install and Run

### 1. Clone the Repository
```bash
git clone [https://github.com/kavya24-git/Command-Line-Task-Manager.git](https://github.com/kavya24-git/Command-Line-Task-Manager.git)
cd Command-Line-Task-Manager
2. Set Up Virtual Environment
python
``` -m venv venv
# On Windows:
.\venv\Scripts\activate
# On Mac/Linux:
source venv/bin/activate
3. Run the Program
python tasks.py
💻 Example Input & Output
Terminal Output:
=== CLI TASK MANAGER ===
1. View Tasks
2. Add Task
3. Exit
Enter choice (1-3): 1

--- YOUR TASKS ---
[1] Complete Python Assignment - Status: Pending
------------------

Formula result:

💡 What I Learned
Practised using functions, lists, and dictionaries in Python.
Learned how to read and write persistent data using JSON files.
Understood CLI flow control and handling user input gracefully without app crashes.

---

### `README.md` ని Save చేసి GitHub కి Push చేయడానికి ఈ కమాండ్స్ రన్ చేయండి:

```bash
git add README.md
git commit -m "Update README with project details and output"
git push origin main
