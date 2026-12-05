
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <title>Student Registration Form</title>
</head>

<body>

    <h1>Student Registration Form</h1>

    <p>Welcome! Please register below.</p>

    <form>

        <label>Full Name:</label>
        <input type="text" placeholder="Enter your name" required>

        <br><br>

        <label>Email:</label>
        <input type="email" placeholder="Enter your email" required>

        <br><br>

        <label>Phone Number:</label>
        <input type="tel" placeholder="Enter your phone number" required>

        <br><br>

        <label>Password:</label>
        <input type="password" placeholder="Enter password" required>

        <br><br>

        <label>Gender:</label>

        <input type="radio" name="gender" value="Male">
        Male

        <input type="radio" name="gender" value="Female">
        Female

        <input type="radio" name="gender" value="Other">
        Other

        <br><br>

        <label>Select Course:</label>

        <select required>
            <option value="">Choose a course</option>
            <option>BCA</option>
            <option>BBA</option>
            <option>BCom</option>
            <option>MCA</option>
        </select>

        <br><br>

        <button type="submit">Register</button>

    </form>

</body>
</html>
# student-registration-form
My first web development project using HTML, CSS and JavaScript.
