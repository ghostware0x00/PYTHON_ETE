
## STUDENT INFO

```
SOURAV BOSE
MCA A 
PYTHON ETE
```


## 1. File and Folder Structure

- Below is the screenshot of the file folder structure showing that the `student_performance.db` database file was created.

```powershell
PS C:\Users\soura\OneDrive\Desktop\PYTHON_ETE> dir


    Directory: C:\Users\soura\OneDrive\Desktop\PYTHON_ETE


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----        12/10/2026   2:36 PM                .obsidian
d-----        12/10/2026   1:50 PM                venv
d-----        12/10/2026   2:19 PM                __pycache__
-a----        12/10/2026   2:35 PM             24 .gitignore
-a----        12/10/2026   2:40 PM          24863 2647153_PYTHON_ETE.md
-a----        12/10/2026   2:33 PM          25292 prog1.py
-a----        12/10/2026   2:17 PM           2504 question.txt
-a----        12/10/2026   2:30 PM             61 README.md
-a----        12/10/2026   2:11 PM             38 requirements.txt
-a----        12/10/2026   1:50 PM         641949 StudentPerformanceFactors.csv
-a----        12/10/2026   2:21 PM         688128 student_performance.db
```


## 2. SOURCE CODE

### `prog1.py`

```python
from contextlib import closing
from io import StringIO
from pathlib import Path
import sqlite3

import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import streamlit as st


DATASET_PATH = Path(__file__).with_name("StudentPerformanceFactors.csv")
DATABASE_PATH = Path(__file__).with_name("student_performance.db")
PERFORMANCE_ORDER = ["excellent", "good", "needs improvement"]


@st.cache_data(show_spinner=False)
def load_dataset(path: str) -> pd.DataFrame:
    return pd.read_csv(path)


def quote_identifier(identifier: str) -> str:
    return '"' + identifier.replace('"', '""') + '"'


def initialize_database(source: pd.DataFrame) -> None:
    reserved_columns = {"student_id", "age"}
    if reserved_columns.intersection(source.columns):
        raise ValueError("The CSV uses a column name reserved by the student database.")

    column_definitions = []
    for column, dtype in source.dtypes.items():
        if pd.api.types.is_integer_dtype(dtype):
            sqlite_type = "INTEGER"
        elif pd.api.types.is_numeric_dtype(dtype):
            sqlite_type = "REAL"
        else:
            sqlite_type = "TEXT"
        required = " NOT NULL" if column in {
            "Gender",
            "Hours_Studied",
            "Attendance",
            "Exam_Score",
        } else ""
        column_definitions.append(
            f"{quote_identifier(column)} {sqlite_type}{required}"
        )

    create_students = f"""
        CREATE TABLE IF NOT EXISTS students (
            student_id INTEGER PRIMARY KEY AUTOINCREMENT,
            age INTEGER,
            {", ".join(column_definitions)}
        )
    """
    insert_columns = ["age", *source.columns]
    insert_sql = (
        "INSERT INTO students ("
        + ", ".join(quote_identifier(column) for column in insert_columns)
        + ") VALUES ("
        + ", ".join("?" for _ in insert_columns)
        + ")"
    )

    with closing(sqlite3.connect(str(DATABASE_PATH))) as connection:
        with connection:
            connection.execute("BEGIN IMMEDIATE")
            connection.execute(create_students)
            connection.execute(
                """
                CREATE TABLE IF NOT EXISTS app_metadata (
                    key TEXT PRIMARY KEY,
                    value TEXT NOT NULL
                )
                """
            )
            seed_marker = connection.execute(
                "SELECT value FROM app_metadata WHERE key = ?", ("csv_seeded",)
            ).fetchone()
            if seed_marker is None:
                row_count = connection.execute(
                    "SELECT COUNT(*) FROM students"
                ).fetchone()[0]
                if row_count == 0:
                    rows = (
                        (
                            None,
                            *(
                                None
                                if pd.isna(value)
                                else value.item()
                                if isinstance(value, np.generic)
                                else value
                                for value in row
                            ),
                        )
                        for row in source.itertuples(index=False, name=None)
                    )
                    connection.executemany(insert_sql, rows)
                connection.execute(
                    "INSERT INTO app_metadata (key, value) VALUES (?, ?)",
                    ("csv_seeded", "1"),
                )


def read_student_records() -> pd.DataFrame:
    with closing(sqlite3.connect(str(DATABASE_PATH))) as connection:
        return pd.read_sql_query(
            "SELECT * FROM students ORDER BY student_id", connection
        )


def find_student(student_id: int) -> dict[str, object] | None:
    with closing(sqlite3.connect(str(DATABASE_PATH))) as connection:
        connection.row_factory = sqlite3.Row
        row = connection.execute(
            "SELECT * FROM students WHERE student_id = ?", (student_id,)
        ).fetchone()
    return dict(row) if row is not None else None


def add_student(
    gender: str,
    age: int,
    hours_studied: int,
    attendance: int,
    exam_score: int,
    parental_involvement: str,
    access_to_resources: str,
    motivation_level: str,
) -> int:
    with closing(sqlite3.connect(str(DATABASE_PATH))) as connection:
        with connection:
            cursor = connection.execute(
                """
                INSERT INTO students (
                    age, Gender, Hours_Studied, Attendance, Exam_Score,
                    Parental_Involvement, Access_to_Resources, Motivation_Level
                ) VALUES (?, ?, ?, ?, ?, ?, ?, ?)
                """,
                (
                    age,
                    gender,
                    hours_studied,
                    attendance,
                    exam_score,
                    parental_involvement,
                    access_to_resources,
                    motivation_level,
                ),
            )
            return int(cursor.lastrowid)


def update_student(
    student_id: int,
    gender: str,
    age: int | None,
    hours_studied: int,
    attendance: int,
    exam_score: int,
) -> bool:
    with closing(sqlite3.connect(str(DATABASE_PATH))) as connection:
        with connection:
            cursor = connection.execute(
                """
                UPDATE students
                SET Gender = ?, age = ?, Hours_Studied = ?,
                    Attendance = ?, Exam_Score = ?
                WHERE student_id = ?
                """,
                (
                    gender,
                    age,
                    hours_studied,
                    attendance,
                    exam_score,
                    student_id,
                ),
            )
            return cursor.rowcount > 0


def delete_student(student_id: int) -> bool:
    with closing(sqlite3.connect(str(DATABASE_PATH))) as connection:
        with connection:
            cursor = connection.execute(
                "DELETE FROM students WHERE student_id = ?", (student_id,)
            )
            return cursor.rowcount > 0


def prepare_dataset(source: pd.DataFrame) -> pd.DataFrame:
    data = source.copy()

    for column in data.select_dtypes(include=np.number).columns:
        if column != "age" and data[column].isna().any():
            data[column] = data[column].fillna(data[column].median())

    for column in data.select_dtypes(exclude=np.number).columns:
        if data[column].isna().any():
            modes = data[column].mode(dropna=True)
            replacement = modes.iloc[0] if not modes.empty else "Unknown"
            data[column] = data[column].fillna(replacement)

    scores = data["Exam_Score"].to_numpy(dtype=np.float64)
    hours = data["Hours_Studied"].to_numpy(dtype=np.float64)
    data["study_efficiency"] = np.divide(
        scores,
        hours,
        out=np.full(scores.shape, np.nan),
        where=hours != 0,
    )
    data["performance_category"] = np.select(
        [scores >= 80, scores >= 60],
        ["excellent", "good"],
        default="needs improvement",
    )
    return data


def dataset_info(data: pd.DataFrame) -> str:
    buffer = StringIO()
    data.info(buf=buffer)
    return buffer.getvalue()


def render_dashboard(data: pd.DataFrame, missing_before: pd.Series) -> None:
    st.set_page_config(page_title="Student Performance", page_icon="📚", layout="wide")
    message = st.session_state.pop("crud_message", None)
    if message:
        st.success(message)
    st.title("Student Performance Dashboard")
    st.caption(
        "Explore exam outcomes, study habits, and student-level records from "
        "the SQLite database seeded from StudentPerformanceFactors.csv."
    )

    if data.empty:
        st.info("There are no student records yet. Add a record in Database CRUD below.")
        return

    with st.sidebar:
        st.header("Filter students")
        genders = sorted(data["Gender"].dropna().unique().tolist())
        selected_genders = st.multiselect("Gender", options=genders, default=genders)
        involvement_levels = sorted(
            data["Parental_Involvement"].dropna().unique().tolist()
        )
        selected_involvement = st.multiselect(
            "Parental involvement",
            options=involvement_levels,
            default=involvement_levels,
        )
        resource_levels = sorted(data["Access_to_Resources"].dropna().unique().tolist())
        selected_resources = st.multiselect(
            "Access to resources",
            options=resource_levels,
            default=resource_levels,
        )
        motivation_levels = sorted(data["Motivation_Level"].dropna().unique().tolist())
        selected_motivation = st.multiselect(
            "Motivation level",
            options=motivation_levels,
            default=motivation_levels,
        )

    filtered = data
    if selected_genders:
        filtered = filtered[filtered["Gender"].isin(selected_genders)]
    if selected_involvement:
        filtered = filtered[
            filtered["Parental_Involvement"].isin(selected_involvement)
        ]
    if selected_resources:
        filtered = filtered[filtered["Access_to_Resources"].isin(selected_resources)]
    if selected_motivation:
        filtered = filtered[filtered["Motivation_Level"].isin(selected_motivation)]

    average_score = filtered["Exam_Score"].mean() if not filtered.empty else None
    average_attendance = filtered["Attendance"].mean() if not filtered.empty else None
    average_hours = filtered["Hours_Studied"].mean() if not filtered.empty else None

    student_metric, score_metric, attendance_metric, hours_metric = st.columns(4)
    student_metric.metric("Students in view", f"{len(filtered):,}")
    score_metric.metric(
        "Average exam score",
        f"{average_score:.1f}" if average_score is not None else "—",
    )
    attendance_metric.metric(
        "Average attendance",
        f"{average_attendance:.1f}" if average_attendance is not None else "—",
    )
    hours_metric.metric(
        "Average study hours",
        f"{average_hours:.1f}" if average_hours is not None else "—",
    )

    st.subheader("NumPy summary (full cleaned dataset)")
    scores = data["Exam_Score"].to_numpy(dtype=np.float64)
    hours = data["Hours_Studied"].to_numpy(dtype=np.float64)
    stats = st.columns(6)
    stats[0].metric("Score mean", f"{np.mean(scores):.2f}")
    stats[1].metric("Score median", f"{np.median(scores):.2f}")
    stats[2].metric("Score std. dev.", f"{np.std(scores):.2f}")
    stats[3].metric("Minimum study hours", f"{np.min(hours):.0f}")
    stats[4].metric("Maximum study hours", f"{np.max(hours):.0f}")
    stats[5].metric("Scores above 80", f"{np.count_nonzero(scores > 80):,}")

    st.subheader("Visualizations")
    first_row_left, first_row_right = st.columns(2)
    with first_row_left:
        st.markdown("#### Average exam score by gender")
        gender_scores = filtered.groupby("Gender")["Exam_Score"].mean()
        figure, axis = plt.subplots()
        if gender_scores.empty:
            axis.text(0.5, 0.5, "No students match these filters", ha="center")
            axis.set_axis_off()
        else:
            axis.bar(gender_scores.index, gender_scores.values, color="#5479A8")
            axis.set_xlabel("Gender")
            axis.set_ylabel("Average exam score")
            axis.grid(axis="y", alpha=0.2)
        st.pyplot(figure, width="stretch")
        plt.close(figure)

    with first_row_right:
        st.markdown("#### Students by performance category")
        category_counts = (
            filtered["performance_category"]
            .value_counts()
            .reindex(PERFORMANCE_ORDER, fill_value=0)
        )
        figure, axis = plt.subplots()
        if category_counts.sum() == 0:
            axis.text(0.5, 0.5, "No students match these filters", ha="center")
            axis.set_axis_off()
        else:
            wedges, _, _ = axis.pie(
                category_counts,
                autopct="%1.1f%%",
                startangle=90,
                colors=["#2F8F73", "#D99A36", "#C65B57"],
            )
            axis.axis("equal")
            figure.subplots_adjust(bottom=0.3)
            axis.legend(
                wedges,
                category_counts.index,
                loc="upper center",
                bbox_to_anchor=(0.5, -0.05),
                frameon=False,
            )
        st.pyplot(figure, width="stretch")
        plt.close(figure)

    second_row_left, second_row_right = st.columns(2)
    with second_row_left:
        st.markdown("#### Exam score distribution")
        figure, axis = plt.subplots()
        if filtered.empty:
            axis.text(0.5, 0.5, "No students match these filters", ha="center")
            axis.set_axis_off()
        else:
            axis.hist(
                filtered["Exam_Score"],
                bins=18,
                color="#5479A8",
                edgecolor="white",
            )
            axis.set_xlabel("Exam score")
            axis.set_ylabel("Number of students")
            axis.grid(axis="y", alpha=0.2)
        st.pyplot(figure, width="stretch")
        plt.close(figure)

    with second_row_right:
        st.markdown("#### Study hours and exam scores")
        figure, axis = plt.subplots()
        if filtered.empty:
            axis.text(0.5, 0.5, "No students match these filters", ha="center")
            axis.set_axis_off()
        else:
            for category, color in zip(
                PERFORMANCE_ORDER, ["#2F8F73", "#D99A36", "#C65B57"]
            ):
                students = filtered[
                    filtered["performance_category"] == category
                ]
                if not students.empty:
                    axis.scatter(
                        students["Hours_Studied"],
                        students["Exam_Score"],
                        label=category,
                        color=color,
                        alpha=0.6,
                    )
            axis.set_xlabel("Hours studied")
            axis.set_ylabel("Exam score")
            axis.legend(title="Performance")
            axis.grid(alpha=0.2)
        st.pyplot(figure, width="stretch")
        plt.close(figure)

    st.subheader("Average exam score by parental involvement")
    parental_summary = (
        filtered.groupby("Parental_Involvement")["Exam_Score"]
        .agg(average_exam_score="mean", students="size")
        .reindex(["Low", "Medium", "High"])
        .rename_axis("Parental involvement")
        .reset_index()
    )
    parental_summary["average_exam_score"] = parental_summary[
        "average_exam_score"
    ].round(2)
    st.dataframe(
        parental_summary.rename(
            columns={
                "average_exam_score": "Average exam score",
                "students": "Students",
            }
        ),
        width="stretch",
        hide_index=True,
    )

    st.subheader("Student records from SQLite (filtered)")
    st.dataframe(filtered, width="stretch", hide_index=True)
    st.download_button(
        "Download filtered records",
        data=filtered.to_csv(index=False).encode("utf-8"),
        file_name="student_performance_filtered.csv",
        mime="text/csv",
    )

    with st.expander("Dataset details and missing values"):
        if missing_before.sum() == 0:
            st.success("No missing values were found in the source dataset.")
        else:
            st.write("Missing values before handling:")
            st.dataframe(
                missing_before[missing_before > 0].rename("missing values"),
                width="stretch",
            )
            st.caption(
                "Numeric missing values are filled with their column median; "
                "categorical missing values use the column mode."
            )
        st.markdown("**First 10 student records (cleaned)**")
        st.dataframe(data.head(10), width="stretch", hide_index=True)
        st.markdown("**DataFrame information (cleaned dataset)**")
        st.code(dataset_info(data), language="text")


def category_options(
    source: pd.DataFrame,
    column: str,
    fallback: list[str],
    current: str | None = None,
) -> list[str]:
    options = (
        sorted(source[column].dropna().unique().tolist())
        if column in source.columns
        else []
    )
    if current is not None and current not in options:
        options.append(current)
    return options or fallback


def render_database_crud(source: pd.DataFrame) -> None:
    st.header("SQLite database CRUD")
    st.caption(
        f"Records are stored in {DATABASE_PATH.name}. The CSV has no age column, "
        "so age is blank for imported students and can be entered here."
    )
    add_tab, search_tab, update_tab, delete_tab = st.tabs(
        ["Add student", "Search by ID", "Update by ID", "Delete by ID"]
    )

    with add_tab:
        st.markdown("#### Create a student record")
        with st.form("create_student_form"):
            first_row = st.columns(3)
            gender = first_row[0].selectbox(
                "Gender",
                category_options(source, "Gender", ["Female", "Male"]),
            )
            age = first_row[1].number_input(
                "Age (years)", min_value=1, max_value=120, value=18, step=1
            )
            hours_default = (
                int(source["Hours_Studied"].median()) if not source.empty else 0
            )
            hours_studied = first_row[2].number_input(
                "Hours studied", min_value=0, value=hours_default, step=1
            )

            second_row = st.columns(3)
            attendance_default = (
                int(source["Attendance"].median()) if not source.empty else 80
            )
            attendance = second_row[0].number_input(
                "Attendance", min_value=0, max_value=100,
                value=attendance_default, step=1,
            )
            score_default = (
                int(source["Exam_Score"].median()) if not source.empty else 70
            )
            exam_score = second_row[1].number_input(
                "Exam score", min_value=0, value=score_default, step=1
            )
            parental_involvement = second_row[2].selectbox(
                "Parental involvement",
                category_options(
                    source, "Parental_Involvement", ["High", "Low", "Medium"]
                ),
            )

            access_to_resources = st.selectbox(
                "Access to resources",
                category_options(
                    source, "Access_to_Resources", ["High", "Low", "Medium"]
                ),
            )
            motivation_level = st.selectbox(
                "Motivation level",
                category_options(
                    source, "Motivation_Level", ["High", "Low", "Medium"]
                ),
            )
            create_submitted = st.form_submit_button("Add student")

        if create_submitted:
            student_id = add_student(
                gender,
                int(age),
                int(hours_studied),
                int(attendance),
                int(exam_score),
                parental_involvement,
                access_to_resources,
                motivation_level,
            )
            st.session_state["crud_message"] = (
                f"Student record {student_id} was added."
            )
            st.rerun()

    with search_tab:
        st.markdown("#### Find a student by ID")
        with st.form("search_student_form"):
            search_id = st.number_input(
                "Student ID", min_value=1, value=1, step=1, key="search_student_id"
            )
            search_submitted = st.form_submit_button("Search")
        if search_submitted:
            record = find_student(int(search_id))
            if record is None:
                st.info(f"No student was found with ID {int(search_id)}.")
            else:
                st.dataframe(
                    pd.DataFrame([record]), width="stretch", hide_index=True
                )

    with update_tab:
        st.markdown("#### Update a student by ID")
        update_id = st.number_input(
            "Student ID to update",
            min_value=1,
            value=1,
            step=1,
            key="update_student_id",
        )
        record = find_student(int(update_id))
        if record is None:
            st.info(f"No student was found with ID {int(update_id)}.")
        else:
            with st.form("update_student_form"):
                gender_options = category_options(
                    source,
                    "Gender",
                    ["Female", "Male"],
                    current=str(record["Gender"]),
                )
                gender = st.selectbox(
                    "Gender",
                    options=gender_options,
                    index=gender_options.index(str(record["Gender"])),
                )
                age_value = (
                    int(record["age"]) if record["age"] is not None else None
                )
                age = st.number_input(
                    "Age (years)",
                    min_value=1,
                    max_value=120,
                    value=age_value,
                    step=1,
                    key="update_age",
                )
                hours_studied = st.number_input(
                    "Hours studied",
                    min_value=0,
                    value=int(record["Hours_Studied"]),
                    step=1,
                    key="update_hours",
                )
                attendance = st.number_input(
                    "Attendance",
                    min_value=0,
                    max_value=100,
                    value=int(record["Attendance"]),
                    step=1,
                    key="update_attendance",
                )
                exam_score = st.number_input(
                    "Exam score",
                    min_value=0,
                    value=int(record["Exam_Score"]),
                    step=1,
                    key="update_exam_score",
                )
                update_submitted = st.form_submit_button("Save changes")

            if update_submitted:
                saved = update_student(
                    int(update_id),
                    gender,
                    int(age) if age is not None else None,
                    int(hours_studied),
                    int(attendance),
                    int(exam_score),
                )
                if saved:
                    st.session_state["crud_message"] = (
                        f"Student record {int(update_id)} was updated."
                    )
                    st.rerun()
                st.error(f"Student record {int(update_id)} no longer exists.")

    with delete_tab:
        st.markdown("#### Delete a student by ID")
        with st.form("delete_student_form"):
            delete_id = st.number_input(
                "Student ID to delete",
                min_value=1,
                value=1,
                step=1,
                key="delete_student_id",
            )
            confirmed = st.checkbox("Confirm permanent deletion")
            delete_submitted = st.form_submit_button("Delete student")
        if delete_submitted:
            if not confirmed:
                st.warning("Confirm deletion before removing a student record.")
            elif delete_student(int(delete_id)):
                st.session_state["crud_message"] = (
                    f"Student record {int(delete_id)} was deleted."
                )
                st.rerun()
            else:
                st.info(f"No student was found with ID {int(delete_id)}.")


def main() -> None:
    try:
        csv_source = load_dataset(str(DATASET_PATH))
        initialize_database(csv_source)
        source = read_student_records()
    except (
        OSError,
        sqlite3.Error,
        pd.errors.ParserError,
        UnicodeDecodeError,
        ValueError,
    ) as error:
        st.error(f"Could not load the student database: {error}")
        st.stop()

    missing_before = source.drop(
        columns=["student_id", "age"], errors="ignore"
    ).isna().sum()
    data = prepare_dataset(source)
    render_dashboard(data, missing_before)
    render_database_crud(source)


if __name__ == "__main__":
    main()
```

## 3. Screenshots of Visualizations

### NUMPY, PANDAS, MATPLOTLIB


![img1](./images/img1.png)


![img2](./images/img2.png)

![img3](./images/img3.png)

![img4](./images/img4.png)

### SQL OPERATIONS

#### CREATE

![img5](./images/img5.png)

#### READ

![img6](./images/img6.png)

#### UPDATE

![[img7.png]]

#### DELETE

![[img8.png]]

- Below is the state of the database after the `UPDATE` and `DELETE` queries were run.

![[img9.png]]
## 4. Instructions to Run the App Locally

- Install the requirements.txt using the below command first
### `requirements.txt`

```powershell
pip install -r requirements.txt
```

- Now execute the below command to start the application

```powershell
python.exe -m streamlit run prog1.py
```

**OR**

```powershell
streamlit run prog1.py
```


## 5. Github Repo Link

[Github_Link](https://github.com/ghostware0x00/PYTHON_ETE)

