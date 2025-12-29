# student-way
student way
student-portal/
├── index.html
├── login.html
├── signup.html
├── dashboard.html
├── profile.html
├── css/
│   └── style.css
├── js/
│   ├── auth.js
│   ├── dashboard.js
│   └── profile.js
└── README.md
<!DOCTYPE html>
<html>
<head>
    <title>Student Way - Home</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <nav>
        <h1>Student Way</h1>
        <div class="nav-links">
            <a href="login.html">Login</a>
            <a href="signup.html">Sign Up</a>
        </div>
    </nav>
    <div class="container">
        <h2>Welcome to Student Way</h2>
        <p>Your academic companion</p>
    </div>
</body>
</html>
<!DOCTYPE html>
<html>
<head>
    <title>Student Way - Login</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <div class="auth-container">
        <h2>Login to Student Way</h2>
        <form id="loginForm">
            <input type="email" placeholder="Email" required>
            <input type="password" placeholder="Password" required>
            <button type="submit">Login</button>
        </form>
        <p>Don't have an account? <a href="signup.html">Sign up</a></p>
    </div>
    <script src="js/auth.js"></script>
</body>
</html>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background-color: #f5f5f5;
}

nav {
    background: #007bff;
    color: white;
    padding: 1rem;
    display: flex;
    justify-content: space-between;
}

.auth-container {
    max-width: 400px;
    margin: 100px auto;
    