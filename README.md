# Login-page-
This is my first' repositary 

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Welcome | Login</title>

<!-- Beautiful Google Font -->
<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display&family=Poppins:wght@300;400;500;600&display=swap" rel="stylesheet">

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background: #f6efdf;
    font-family: 'Poppins', sans-serif;
    padding: 25px;
}

.container {
    width: 100%;
    max-width: 430px;
    background: #fffaf0;
    padding: 40px 35px;
    border-radius: 25px;
    box-shadow: 0 15px 40px rgba(75, 45, 100, 0.15);
    border: 1px solid #e8ddc9;
}

h1 {
    font-family: 'DM Serif Display', serif;
    text-align: center;
    color: #583477;
    font-size: 38px;
    margin-bottom: 8px;
}

.subtitle {
    text-align: center;
    color: #927d9c;
    font-size: 13px;
    margin-bottom: 30px;
}

.input-group {
    margin-bottom: 18px;
}

label {
    display: block;
    color: #593b70;
    font-size: 13px;
    font-weight: 500;
    margin-bottom: 8px;
}

input {
    width: 100%;
    padding: 13px 15px;
    border: 1px solid #ded0e7;
    border-radius: 10px;
    background: #fffdf8;
    font-family: 'Poppins', sans-serif;
    font-size: 13px;
    color: #4d3262;
    outline: none;
    transition: 0.3s;
}

input:focus {
    border-color: #7950a0;
    box-shadow: 0 0 8px rgba(121, 80, 160, 0.15);
}

input::placeholder {
    color: #b5a8bc;
}

button {
    width: 100%;
    padding: 14px;
    border: none;
    border-radius: 10px;
    background: #69438a;
    color: #fffaf0;
    font-family: 'Poppins', sans-serif;
    font-size: 15px;
    font-weight: 500;
    cursor: pointer;
    margin-top: 12px;
    transition: 0.3s;
}

button:hover {
    background: #50316e;
    transform: translateY(-2px);
}

.footer {
    text-align: center;
    margin-top: 22px;
    font-size: 12px;
    color: #9988a0;
}

.footer span {
    color: #69438a;
    font-weight: 600;
}

#message {
    text-align: center;
    margin-top: 15px;
    color: #69438a;
    font-size: 13px;
}

@media (max-width: 480px) {
    .container {
        padding: 30px 23px;
    }

    h1 {
        font-size: 32px;
    }
}
</style>
</head>

<body>

<div class="container">

    <h1>Welcome!</h1>
    <p class="subtitle">Create your little space ✨</p>

    <form id="loginForm">

        <div class="input-group">
            <label>Full Name</label>
            <input type="text" placeholder="Enter your full name" required>
        </div>

        <div class="input-group">
            <label>Email Address</label>
            <input type="email" placeholder="Enter your email" required>
        </div>

        <div class="input-group">
            <label>Date of Birth</label>
            <input type="date" required>
        </div>

        <div class="input-group">
            <label>Password</label>
            <input type="password" placeholder="Create a password"
            minlength="8" required>
        </div>

        <button type="submit">Create Account</button>

        <p id="message"></p>

    </form>

    <div class="footer">
        Made with <span>♥</span> and a little magic
    </div>

</div>

<script>
document.getElementById("loginForm").addEventListener("submit",
function(event) {
    event.preventDefault();

    document.getElementById("message").textContent =
    "Your form has been submitted successfully! ✨";
});
</script>

</body>
</html>
