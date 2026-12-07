# Ex08 Event Registration Web Application
## Date: 07-12-2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
index.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>EventX - Event Registration</title>

    <!-- Bootstrap CDN -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">

    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- Navigation Bar -->
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark">
        <div class="container">
            <a class="navbar-brand fw-bold" href="#">EventX</a>

            <button class="navbar-toggler" type="button"
                data-bs-toggle="collapse" data-bs-target="#navbarNav">
                <span class="navbar-toggler-icon"></span>
            </button>

            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item">
                        <a class="nav-link" href="#home">Home</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#events">Events</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#register">Register</a>
                    </li>
                </ul>
            </div>
        </div>
    </nav>

    <!-- Home Section -->
    <section id="home" class="hero text-center text-white">
        <div class="container">
            <h1 class="display-4 fw-bold">Welcome to EventX</h1>
            <p class="lead">Discover. Connect. Participate.</p>
            <a href="#register" class="btn btn-warning btn-lg mt-3">
                Register Now
            </a>
        </div>
    </section>

    <!-- Events Section -->
    <section id="events" class="container my-5">
        <h2 class="text-center mb-4">Upcoming Events</h2>

        <div class="row g-4">

            <div class="col-md-4">
                <div class="card h-100 shadow">
                    <div class="card-body text-center">
                        <h4 class="card-title">AI Workshop</h4>
                        <p>Explore Artificial Intelligence and Machine Learning.</p>
                        <p><strong>Date:</strong> 15 January 2027</p>
                        <p><strong>Venue:</strong> Seminar Hall</p>
                        <a href="#register" class="btn btn-primary">Join Event</a>
                    </div>
                </div>
            </div>

            <div class="col-md-4">
                <div class="card h-100 shadow">
                    <div class="card-body text-center">
                        <h4 class="card-title">Web Development</h4>
                        <p>Learn modern website development technologies.</p>
                        <p><strong>Date:</strong> 20 January 2027</p>
                        <p><strong>Venue:</strong> Computer Lab</p>
                        <a href="#register" class="btn btn-primary">Join Event</a>
                    </div>
                </div>
            </div>

            <div class="col-md-4">
                <div class="card h-100 shadow">
                    <div class="card-body text-center">
                        <h4 class="card-title">Tech Fest</h4>
                        <p>Participate in exciting technical competitions.</p>
                        <p><strong>Date:</strong> 25 January 2027</p>
                        <p><strong>Venue:</strong> College Auditorium</p>
                        <a href="#register" class="btn btn-primary">Join Event</a>
                    </div>
                </div>
            </div>

        </div>
    </section>

    <!-- Registration Form -->
    <section id="register" class="container my-5">
        <div class="registration-box shadow p-4 mx-auto">

            <h2 class="text-center mb-4">Event Registration</h2>

            <form id="registrationForm">

                <div class="mb-3">
                    <label class="form-label">Full Name</label>
                    <input type="text" id="name" class="form-control"
                        placeholder="Enter your name" required>
                </div>

                <div class="mb-3">
                    <label class="form-label">Email Address</label>
                    <input type="email" id="email" class="form-control"
                        placeholder="Enter your email" required>
                </div>

                <div class="mb-3">
                    <label class="form-label">Phone Number</label>
                    <input type="tel" id="phone" class="form-control"
                        placeholder="Enter your phone number"
                        pattern="[0-9]{10}" required>
                </div>

                <div class="mb-3">
                    <label class="form-label">College Name</label>
                    <input type="text" id="college" class="form-control"
                        placeholder="Enter your college name" required>
                </div>

                <div class="mb-3">
                    <label class="form-label">Select Event</label>
                    <select id="event" class="form-select" required>
                        <option value="">Choose an event</option>
                        <option>AI Workshop</option>
                        <option>Web Development</option>
                        <option>Tech Fest</option>
                    </select>
                </div>

                <button type="submit" class="btn btn-primary w-100">
                    Submit Registration
                </button>

            </form>

            <div id="successMessage" class="alert alert-success mt-3 d-none">
                Registration submitted successfully!
            </div>

        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-dark text-white text-center p-3">
        <p class="mb-0">
            © 2026 EventX | Designed by Harish Amal S.
        </p>
    </footer>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
    <script src="script.js"></script>

</body>
</html>
```
style.css
```

body {
    font-family: Arial, sans-serif;
    background-color: #f4f6f9;
    scroll-behavior: smooth;
}

.hero {
    background: linear-gradient(135deg, #141e30, #243b55);
    padding: 100px 20px;
}

.registration-box {
    max-width: 550px;
    background-color: white;
    border-radius: 12px;
}

.card {
    transition: transform 0.3s;
}

.card:hover {
    transform: translateY(-5px);
}

footer {
    margin-top: 50px;
}
```
script.js
```

document.getElementById("registrationForm")
.addEventListener("submit", function(event) {

    event.preventDefault();

    let name = document.getElementById("name").value;
    let email = document.getElementById("email").value;
    let phone = document.getElementById("phone").value;
    let college = document.getElementById("college").value;
    let selectedEvent = document.getElementById("event").value;

    if (name && email && phone && college && selectedEvent) {

        document.getElementById("successMessage")
        .classList.remove("d-none");

        this.reset();

    }
});
```
## OUTPUT:

<img width="1917" height="1007" alt="image" src="https://github.com/user-attachments/assets/f8900af2-43b7-44d2-9582-7d239ffd8b3a" />
<img width="1887" height="901" alt="image" src="https://github.com/user-attachments/assets/adeabac7-75a6-44d1-b8f6-b312a56e00ee" />

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
