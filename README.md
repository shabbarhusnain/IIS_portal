# Ilm Board – Academic & Student Record Portal

**Ilm Board** is a full-stack academic and student record management system built with **Django**. It streamlines department organization, student enrollment, course assignment, automated GPA calculation, and rule-based semester progression.

🔗 **Live Demo:** [https://vercel.app](https://iisportal-core-61fl.vercel.app/)
**username** "shabar_husnain"
**password**  "12345678"
---

## ✨ Key Features

* **Department & Semester Management:** Organize academic programs by department with structured 8-semester tracking.
* **Student Directory & Profiles:** Manage complete student profiles including unique auto-generated Student IDs (`ST-YYYY-XXX`), profile photos, contact details, and age calculation.
* **Course Management:** Assign and manage courses per department and semester with custom course codes and credit hours.
* **Automated Result & GPA Engine:**
  * Calculates **Quality Points (Q.P)**, **Grades**, **Percentages**, **SGPA**, and cumulative **CGPA** automatically upon result entry.
  * **Auto-Promotion Logic:** Automatically promotes students to the next semester once semester results are recorded.
* **Printable Academic Transcripts:** Generate clean, print-ready student academic record cards with semester-wise breakdowns.
* **Role-Based Access & Search:** Secure authentication with teacher/staff registration and instant search across students, departments, and courses.

---

## 🛠️ Tech Stack

* **Backend:** Python, Django 6
* **Frontend:** HTML5, CSS3, JavaScript, Django Templates
* **Database:** PostgreSQL (Neon Serverless) / SQLite (Local Development)
* **Media Storage:** Cloudinary
* **Deployment:** Vercel

---

## 🚀 Local Setup & Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd IIS_portal/core
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Apply database migrations:**
   ```bash
   python manage.py migrate
   ```

5. **Create an admin user:**
   ```bash
   python manage.py createsuperuser
   ```

6. **Run the development server:**
   ```bash
   python manage.py runserver
   ```
   Open `http://127.0.0.1:8000` in your browser.

---

## 🌐 Environment Variables (Production)

To deploy in production (e.g., Vercel), configure the following environment variables:

| Variable | Description |
| :--- | :--- |
| `DATABASE_URL` | PostgreSQL connection URI (e.g., Neon or Supabase) |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name for media storage |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret |

---

## 👤 Author

**Shabbar Husnain**
* GitHub: [@shabbarhusnain](https://github.com)
