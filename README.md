
# Battle of Brain Online Judge

A web-based online judge for competitive-programming practice and contests.
Users solve problems, submit solutions in **C, C++ or Python**, and receive an
automatic verdict after their code is compiled and run against hidden test data.

Final-year project (ICT-4000), Department of Information and Communication
Technology, **Mawlana Bhashani Science and Technology University (MBSTU)**,
Bangladesh. Approved by the examination committee on 14 November 2021.

- **Authors:** Md. Sohag Ali (IT-16030) and Md. Al Amin (IT-15019)
- **Supervisor:** Prof. Dr. Muhammad Shahin Uddin, Dept. of ICT, MBSTU

## Features

**For users**
- Sign up, sign in, password change and password recovery
- Problem archive with search by tag and filtering by difficulty level
- Solution submission in C, C++ and Python
- Automatic judging with verdicts: Accepted, Wrong Answer, Compilation Error,
  Time Limit Exceeded and Runtime Error
- Status page with colour-coded verdicts and full submission history
- Standings, filterable by user handle, institution or country
- Contests with live rank lists
- Training section with learning resources (basic training)
- User profiles

**For administrators**
- Add, edit and delete problems, test data and training resources
- Create and manage contests
- Block users

## Tech stack

| Layer     | Technology           |
|-----------|----------------------|
| Language  | Python 3, HTML, CSS  |
| Framework | Django               |
| Database  | PostgreSQL           |

The database (`ojdb`) has three core tables: **Users**, **Problems** and
**Submissions**.

## Getting started

```bash
# 1. Clone the repository
git clone https://github.com/sohag16030/BattleOfBrainOnlineJudgeProject.git
cd BattleOfBrainOnlineJudgeProject/Project

# 2. Create and activate a virtual environment
python3 -m venv venv
source venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Create a PostgreSQL database named ojdb, then set your
#    database credentials in the Django settings (or environment variables)

# 5. Apply migrations and create an admin account
python manage.py migrate
python manage.py createsuperuser

# 6. Run the development server
python manage.py runserver
```

To judge submissions, the server needs `gcc`, `g++` and `python3` installed.

## Background

This project extends **ByteOJ**, an earlier open-source online judge started by
students of another Bangladeshi university, which lacked contests, training,
standings, search and password recovery. Battle of Brain adds these features
to make a complete practice and contest platform.

## Future work

- Support for more programming languages
- In-browser code editor
- Downloading of submitted solutions
- User-to-user messaging and live chat
- Contest divisions (as on Codeforces)

## License

Academic project. Please contact the authors before reuse.
