# python_capstone
"""
SMART ATTENDANCE TRACKER
CSE101 Python Capstone Mini Project
Author: Kavyansh Tiwari (Roll No.: 2601840015)
Programme: B.Sc. (Hons.) Data Science, K.R. Mangalam University

Usage:
    python smart_attendance_tracker.py

Optional analytics dependencies:
    pip install pandas numpy matplotlib
"""

import csv
import os
from datetime import date, datetime

STUDENTS_FILE = "students.csv"
COURSES_FILE = "courses.csv"
ATTENDANCE_FILE = "attendance.csv"
INSIGHTS_FILE = os.path.join("reports", "insights.txt")

VALID_STATUSES = {"P", "A", "L"}  # Present, Absent, Late
ATTENDANCE_THRESHOLD = 75.0


class InvalidRollNumberError(Exception):
    """Raised when a roll number is not registered in students.csv."""


class Student:
    """Represents an enrolled student."""

    def __init__(self, roll_no, name, section="DS-A"):
        self.roll_no = str(roll_no).strip()
        self.name = name.strip()
        self.section = section.strip()

    def to_dict(self):
        return {
            "roll_no": self.roll_no,
            "student_name": self.name,
            "section": self.section,
        }


class Course:
    """Represents an academic course."""

    def __init__(self, course_id, course_name):
        self.course_id = str(course_id).strip().upper()
        self.course_name = course_name.strip()

    def to_dict(self):
        return {
            "course_id": self.course_id,
            "course_name": self.course_name,
        }


class AttendanceRecord:
    """Base attendance entry demonstrating inheritance and polymorphism."""

    def __init__(self, attendance_date, roll_no, course_id, status):
        self.attendance_date = attendance_date
        self.roll_no = str(roll_no).strip()
        self.course_id = str(course_id).strip().upper()
        self.status = status.upper().strip()

    def status_description(self):
        return "Attendance recorded"

    def to_dict(self):
        return {
            "date": self.attendance_date,
            "roll_no": self.roll_no,
            "course_id": self.course_id,
            "status": self.status,
        }


class PresentRecord(AttendanceRecord):
    def status_description(self):
        return "Marked Present (P)"


class AbsentRecord(AttendanceRecord):
    def status_description(self):
        return "Marked Absent (A)"


class LateRecord(AttendanceRecord):
    def status_description(self):
        return "Marked Late (L)"


def write_csv(filename, headers, rows):
    """Serialize a list of dictionaries to a UTF-8 CSV file."""
    with open(filename, "w", newline="", encoding="utf-8") as file:
        writer = csv.DictWriter(file, fieldnames=headers)
        writer.writeheader()
        writer.writerows(rows)


def read_csv(filename):
    """Load rows from a CSV file as a list of dictionaries."""
    if not os.path.exists(filename):
        return []
    with open(filename, "r", newline="", encoding="utf-8") as file:
        return list(csv.DictReader(file))


def ensure_files():
    """Bootstrap initial CSV files on first execution."""
    if not os.path.exists(STUDENTS_FILE):
        starter_students = [
            Student("2601840015", "Kavyansh Tiwari", "DS-A"),
            Student("2601840016", "Aarav Sharma", "DS-A"),
            Student("2601840017", "Ishita Verma", "DS-A"),
            Student("2601840018", "Rohan Singh", "DS-A"),
            Student("2601840019", "Meera Gupta", "DS-A"),
        ]
        write_csv(
            STUDENTS_FILE,
            ["roll_no", "student_name", "section"],
            [s.to_dict() for s in starter_students],
        )

    if not os.path.exists(COURSES_FILE):
        starter_courses = [
            Course("CSE101", "Programming with Python"),
            Course("MAT101", "Linear Algebra & Calculus"),
            Course("STA101", "Probability & Statistics"),
            Course("DS101", "Foundations of Data Science"),
        ]
        write_csv(
            COURSES_FILE,
            ["course_id", "course_name"],
            [c.to_dict() for c in starter_courses],
        )

    if not os.path.exists(ATTENDANCE_FILE):
        write_csv(ATTENDANCE_FILE, ["date", "roll_no", "course_id", "status"], [])


def load_students():
    return read_csv(STUDENTS_FILE)


def load_courses():
    return read_csv(COURSES_FILE)


def load_attendance():
    return read_csv(ATTENDANCE_FILE)


def find_student(roll_no):
    roll_no = str(roll_no).strip()
    for student in load_students():
        if student["roll_no"] == roll_no:
            return student
    raise InvalidRollNumberError(f"Roll number '{roll_no}' not found in roster.")


def find_course(course_id):
    course_id = str(course_id).strip().upper()
    for course in load_courses():
        if course["course_id"].upper() == course_id:
            return course
    return None


def save_attendance_record(record):
    """Append a validated attendance entry while blocking duplicate composite keys."""
    existing = load_attendance()
    for row in existing:
        if (
            row["date"] == record.attendance_date
            and row["roll_no"] == record.roll_no
            and row["course_id"] == record.course_id
        ):
            raise ValueError("Duplicate entry: attendance already logged for this date and course.")

    existing.append(record.to_dict())
    write_csv(ATTENDANCE_FILE, ["date", "roll_no", "course_id", "status"], existing)


def record_attendance():
    print("\n--- Log Daily Attendance ---")
    attendance_date = input(f"Date (YYYY-MM-DD) [{date.today()}]: ").strip()
    if not attendance_date:
        attendance_date = str(date.today())
    datetime.strptime(attendance_date, "%Y-%m-%d")

    course_id = input("Course ID (e.g., CSE101): ").strip().upper()
    course = find_course(course_id)
    if not course:
        print(f"Course '{course_id}' does not exist.")
        return

    roll_no = input("Student Roll Number: ").strip()
    student = find_student(roll_no)

    status = input("Status (P=Present, A=Absent, L=Late): ").strip().upper()
    if status not in VALID_STATUSES:
        print("Invalid status code. Enter P, A, or L.")
        return

    record_map = {"P": PresentRecord, "A": AbsentRecord, "L": LateRecord}
    record = record_map[status](attendance_date, student["roll_no"], course["course_id"], status)
    save_attendance_record(record)
    print(f"Saved: {student['student_name']} ({course['course_id']}) -> {record.status_description()}")


def show_students():
    print("\n--- Registered Students ---")
    for s in load_students():
        print(f"{s['roll_no']} | {s['student_name']:<20} | {s['section']}")


def show_courses():
    print("\n--- Semester Courses ---")
    for c in load_courses():
        print(f"{c['course_id']:<8} | {c['course_name']}")


def calculate_percentage(roll_no, course_id=None, late_counts_present=False):
    """Compute attendance percentage with configurable policy for Late entries."""
    records = [
        row for row in load_attendance()
        if row["roll_no"] == str(roll_no)
        and (course_id is None or row["course_id"] == course_id)
    ]
    if not records:
        return 0.0

    attended = sum(
        1 for row in records
        if row["status"] == "P" or (late_counts_present and row["status"] == "L")
    )
    return (attended / len(records)) * 100


def show_student_summary():
    roll_no = input("Enter Roll Number: ").strip()
    student = find_student(roll_no)
    print(f"\nAttendance Breakdown: {student['student_name']} ({roll_no})")
    for course in load_courses():
        pct = calculate_percentage(roll_no, course["course_id"])
        print(f"  {course['course_name']:<30}: {pct:6.2f}%")
    overall = calculate_percentage(roll_no)
    print(f"  {'Overall Cumulative':<30}: {overall:6.2f}%")


def show_defaulters():
    print(f"\n--- Defaulter Audit (Threshold < {ATTENDANCE_THRESHOLD:.0f}%) ---")
    all_records = load_attendance()
    found = False
    for student in load_students():
        stu_rows = [r for r in all_records if r["roll_no"] == student["roll_no"]]
        if not stu_rows:
            continue
        overall_pct = calculate_percentage(student["roll_no"])
        if overall_pct < ATTENDANCE_THRESHOLD:
            found = True
            print(f"{student['roll_no']} | {student['student_name']:<20} | Overall: {overall_pct:.2f}%")
    if not found:
        print("No students are currently below the 75% threshold.")


def search_student():
    roll_no = input("Roll Number to Search: ").strip()
    student = find_student(roll_no)
    print(f"Found: {student['roll_no']} | {student['student_name']} | Section {student['section']}")


def generate_insights():
    """Run Pandas/NumPy analysis, export 3 Matplotlib charts, and write insights.txt."""
    try:
        import pandas as pd
        import numpy as np
        import matplotlib.pyplot as plt
    except ImportError:
        print("Missing analytics packages. Run: pip install pandas numpy matplotlib")
        return

    attendance = pd.read_csv(ATTENDANCE_FILE)
    students = pd.read_csv(STUDENTS_FILE)
    courses = pd.read_csv(COURSES_FILE)

    if attendance.empty:
        print("No attendance records available to analyse.")
        return

    df = attendance.merge(students, on="roll_no", how="left").merge(courses, on="course_id", how="left")
    df["date"] = pd.to_datetime(df["date"], errors="coerce")
    df["present_value"] = (df["status"] == "P").astype(int)

    os.makedirs("reports", exist_ok=True)

    # 1. Subject-wise bar chart
    subject_summary = df.groupby("course_name")["present_value"].mean() * 100
    ax = subject_summary.plot(kind="bar", ylim=(0, 100), color="#1B365D", title="Course-wise Attendance (%)")
    ax.axhline(ATTENDANCE_THRESHOLD, color="red", linestyle="--", linewidth=1)
    plt.ylabel("Attendance (%)")
    plt.xticks(rotation=15, ha="right")
    plt.tight_layout()
    plt.savefig("reports/attendance_by_subject.png", dpi=200)
    plt.close()

    # 2. Weekday trend line chart
    day_order = ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"]
    day_summary = df.groupby(df["date"].dt.day_name())["present_value"].mean() * 100
    day_summary = day_summary.reindex([d for d in day_order if d in day_summary.index])
    day_summary.plot(kind="line", marker="o", ylim=(0, 100), color="#2E7D32", title="Day-of-Week Attendance Trend")
    plt.ylabel("Attendance (%)")
    plt.tight_layout()
    plt.savefig("reports/attendance_trend.png", dpi=200)
    plt.close()

    # 3. Status distribution chart
    df["status"].value_counts().plot(kind="pie", autopct="%1.1f%%", title="Attendance Status Breakdown")
    plt.ylabel("")
    plt.tight_layout()
    plt.savefig("reports/attendance_status.png", dpi=200)
    plt.close()

    overall = float(np.mean(df["present_value"]) * 100)
    highest_subj = subject_summary.idxmax()
    lowest_subj = subject_summary.idxmin()

    low_students = []
    for (roll_no, name), grp in df.groupby(["roll_no", "student_name"]):
        pct = grp["present_value"].mean() * 100
        if pct < ATTENDANCE_THRESHOLD:
            low_students.append((roll_no, name, pct))

    with open(INSIGHTS_FILE, "w", encoding="utf-8") as f:
        f.write("SMART ATTENDANCE TRACKER - INSIGHTS\n")
        f.write(f"Total attendance records: {len(df)}\n")
        f.write(f"Overall attendance: {overall:.2f}%\n")
        f.write(f"Highest attendance subject: {highest_subj} ({subject_summary[highest_subj]:.2f}%)\n")
        f.write(f"Lowest attendance subject: {lowest_subj} ({subject_summary[lowest_subj]:.2f}%)\n")
        f.write(f"Students below {ATTENDANCE_THRESHOLD:.0f}%: {len(low_students)}\n")
        for r_no, s_name, pct in low_students:
            f.write(f"  {r_no} ({s_name}): {pct:.2f}%\n")

    print("Charts and summary report saved to 'reports/'.")


def menu():
    ensure_files()
    while True:
        print("\n========== SMART ATTENDANCE TRACKER ==========")
        print("1. View Registered Students")
        print("2. View Semester Courses")
        print("3. Search Student by Roll No.")
        print("4. Log Daily Attendance")
        print("5. View Student Attendance Summary")
        print("6. Audit Defaulters (<75%)")
        print("7. Generate Charts & Insights Report")
        print("0. Exit")
        choice = input("Select option: ").strip()

        try:
            if choice == "1":
                show_students()
            elif choice == "2":
                show_courses()
            elif choice == "3":
                search_student()
            elif choice == "4":
                record_attendance()
            elif choice == "5":
                show_student_summary()
            elif choice == "6":
                show_defaulters()
            elif choice == "7":
                generate_insights()
            elif choice == "0":
                print("Session closed.")
                break
            else:
                print("Invalid option. Please choose between 0 and 7.")
        except InvalidRollNumberError as err:
            print(f"[Lookup Error] {err}")
        except ValueError as err:
            print(f"[Validation Error] {err}")
        except OSError as err:
            print(f"[File I/O Error] {err}")


if __name__ == "__main__":
    menu()

