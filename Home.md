```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Grading Information System</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, Helvetica, sans-serif;
        }

        body {
            background: #f5f7fb;
            color: #1f2937;
        }

        /* SIDEBAR */
        .sidebar {
            position: fixed;
            left: 0;
            top: 0;
            width: 240px;
            height: 100vh;
            background: #111827;
            color: white;
            padding: 25px 15px;
        }

        .logo {
            text-align: center;
            margin-bottom: 40px;
        }

        .logo h2 {
            font-size: 20px;
        }

        .logo p {
            font-size: 12px;
            color: #9ca3af;
            margin-top: 5px;
        }

        .nav-item {
            display: block;
            padding: 14px 15px;
            margin-bottom: 8px;
            border-radius: 8px;
            color: #d1d5db;
            text-decoration: none;
            cursor: pointer;
        }

        .nav-item:hover,
        .nav-item.active {
            background: #2563eb;
            color: white;
        }

        /* MAIN CONTENT */
        .main {
            margin-left: 240px;
            padding: 30px;
        }

        .topbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 30px;
        }

        .topbar h1 {
            font-size: 28px;
        }

        .topbar p {
            color: #6b7280;
            margin-top: 5px;
        }

        .profile {
            background: white;
            padding: 10px 15px;
            border-radius: 8px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.05);
        }

        /* DASHBOARD CARDS */
        .cards {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
            margin-bottom: 30px;
        }

        .card {
            background: white;
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.06);
        }

        .card-title {
            color: #6b7280;
            font-size: 14px;
        }

        .card-number {
            font-size: 30px;
            font-weight: bold;
            margin-top: 10px;
        }

        .blue {
            color: #2563eb;
        }

        .green {
            color: #16a34a;
        }

        .red {
            color: #dc2626;
        }

        /* FORM */
        .section {
            background: white;
            padding: 25px;
            border-radius: 12px;
            margin-bottom: 30px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.06);
        }

        .section-title {
            font-size: 20px;
            margin-bottom: 20px;
        }

        .form-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 18px;
        }

        .form-group {
            display: flex;
            flex-direction: column;
        }

        .form-group label {
            font-weight: bold;
            font-size: 14px;
            margin-bottom: 7px;
        }

        input,
        select {
            padding: 12px;
            border: 1px solid #d1d5db;
            border-radius: 7px;
            font-size: 14px;
            outline: none;
        }

        input:focus,
        select:focus {
            border-color: #2563eb;
        }

        .full {
            grid-column: span 2;
        }

        .btn {
            background: #2563eb;
            color: white;
            border: none;
            padding: 12px 20px;
            border-radius: 7px;
            cursor: pointer;
            font-weight: bold;
            margin-top: 10px;
        }

        .btn:hover {
            background: #1d4ed8;
        }

        /* SEARCH */
        .search-box {
            margin-bottom: 20px;
        }

        .search-box input {
            width: 100%;
        }

        /* TABLE */
        .table-container {
            overflow-x: auto;
        }

        table {
            width: 100%;
            border-collapse: collapse;
        }

        th {
            background: #f9fafb;
            text-align: left;
            padding: 14px;
            font-size: 13px;
            color: #6b7280;
        }

        td {
            padding: 14px;
            border-top: 1px solid #e5e7eb;
            font-size: 14px;
        }

        tr:hover {
            background: #f9fafb;
        }

        .status {
            padding: 5px 10px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: bold;
        }

        .status-passed {
            background: #dcfce7;
            color: #15803d;
        }

        .status-failed {
            background: #fee2e2;
            color: #b91c1c;
        }

        .delete-btn {
            background: #ef4444;
            color: white;
            border: none;
            padding: 7px 10px;
            border-radius: 5px;
            cursor: pointer;
        }

        .delete-btn:hover {
            background: #dc2626;
        }

        .error {
            color: #dc2626;
            margin-top: 10px;
            font-size: 14px;
        }

        /* MOBILE */
        @media (max-width: 900px) {

            .sidebar {
                width: 70px;
                padding: 20px 8px;
            }

            .logo h2 {
                font-size: 14px;
            }

            .logo p {
                display: none;
            }

            .nav-item {
                text-align: center;
                font-size: 0;
            }

            .nav-item::first-letter {
                font-size: 18px;
            }

            .main {
                margin-left: 70px;
                padding: 20px;
            }

            .cards {
                grid-template-columns: 1fr;
            }

            .form-grid {
                grid-template-columns: 1fr;
            }

            .full {
                grid-column: span 1;
            }
        }

        @media (max-width: 600px) {

            .topbar {
                flex-direction: column;
                align-items: flex-start;
                gap: 15px;
            }

            .topbar h1 {
                font-size: 22px;
            }

            .main {
                padding: 15px;
            }
        }
    </style>
</head>

<body>

    <!-- SIDEBAR -->

    <div class="sidebar">

        <div class="logo">
            <h2>GRADING SYS</h2>
            <p>Student Management</p>
        </div>

        <a class="nav-item active">📊 Dashboard</a>
        <a class="nav-item">👨‍🎓 Students</a>
        <a class="nav-item">📝 Grades</a>
        <a class="nav-item">⚙️ Settings</a>

    </div>


    <!-- MAIN -->

    <div class="main">

        <!-- TOP BAR -->

        <div class="topbar">

            <div>
                <h1>Grading Dashboard</h1>
                <p>Manage student information and academic grades.</p>
            </div>

            <div class="profile">
                👤 Administrator
            </div>

        </div>


        <!-- DASHBOARD CARDS -->

        <div class="cards">

            <div class="card">
                <div class="card-title">
                    TOTAL STUDENTS
                </div>

                <div class="card-number blue" id="totalStudents">
                    0
                </div>
            </div>


            <div class="card">
                <div class="card-title">
                    PASSED
                </div>

                <div class="card-number green" id="passedStudents">
                    0
                </div>
            </div>


            <div class="card">
                <div class="card-title">
                    FAILED
                </div>

                <div class="card-number red" id="failedStudents">
                    0
                </div>
            </div>

        </div>


        <!-- ADD STUDENT -->

        <div class="section">

            <h2 class="section-title">
                Add Student
            </h2>

            <form id="studentForm">

                <div class="form-grid">

                    <div class="form-group">

                        <label>Username</label>

                        <input
                            type="text"
                            id="username"
                            placeholder="Enter username"
                            required
                        >

                    </div>


                    <div class="form-group">

                        <label>Student Name</label>

                        <input
                            type="text"
                            id="name"
                            placeholder="Enter student name"
                            required
                        >

                    </div>


                    <div class="form-group">

                        <label>Subject</label>

                        <select id="subject" required>

                            <option value="">
                                Select Subject
                            </option>

                            <option value="Mathematics">
                                Mathematics
                            </option>

                            <option value="Science">
                                Science
                            </option>

                            <option value="English">
                                English
                            </option>

                        </select>

                    </div>


                    <div class="form-group">

                        <label>Course</label>

                        <input
                            type="text"
                            id="course"
                            placeholder="Example: Computer Science"
                            required
                        >

                    </div>


                    <div class="form-group">

                        <label>School</label>

                        <input
                            type="text"
                            id="school"
                            placeholder="Enter senior high school"
                            required
                        >

                    </div>


                    <div class="form-group">

                        <label>Quiz Score (20%)</label>

                        <input
                            type="number"
                            id="quiz"
                            min="0"
                            max="100"
                            placeholder="0 - 100"
                            required
                        >

                    </div>


                    <div class="form-group">

                        <label>Exam Score (50%)</label>

                        <input
                            type="number"
                            id="exam"
                            min="0"
                            max="100"
                            placeholder="0 - 100"
                            required
                        >

                    </div>


                    <div class="form-group">

                        <label>Activities Score (30%)</label>

                        <input
                            type="number"
                            id="activities"
                            min="0"
                            max="100"
                            placeholder="0 - 100"
                            required
                        >

                    </div>


                    <div class="form-group full">

                        <button
                            type="submit"
                            class="btn"
                        >
                            + Add Student
                        </button>

                    </div>

                </div>

                <p id="errorMessage" class="error"></p>

            </form>

        </div>


        <!-- STUDENT RECORDS -->

        <div class="section">

            <h2 class="section-title">
                Student Records
            </h2>


            <div class="search-box">

                <input
                    type="text"
                    id="search"
                    placeholder="Search student name, username, course, or subject..."
                >

            </div>


            <div class="table-container">

                <table>

                    <thead>

                        <tr>

                            <th>#</th>
                            <th>Student</th>
                            <th>Username</th>
                            <th>Subject</th>
                            <th>Course</th>
                            <th>Quiz</th>
                            <th>Exam</th>
                            <th>Activities</th>
                            <th>Final Grade</th>
                            <th>Status</th>
                            <th>Action</th>

                        </tr>

                    </thead>

                    <tbody id="studentRecords">

                    </tbody>

                </table>

            </div>

        </div>

    </div>


<script>

    // =========================================
    // STUDENT ARRAY
    // =========================================

    let students = [];


    // =========================================
    // PRE-ADDED STUDENT
    // =========================================

    students.push({

        username: "020063347",

        name: "Juan Dela Cruz",

        subject: "5 Subjects",

        course: "Computer Science",

        school: "Osias Academy",

        quiz: 5
```

