# Ex09 Event Registration Web Application
## Date:

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:
**PROCEDURE:**

**Step 1:** Open Figma and create a new design file.

**Step 2:** Set the frame size according to the desktop or mobile screen.

**Step 3:** Create the home page for the event registration application.

**Step 4:** Add the event title, logo, banner image, and event details.

**Step 5:** Design a navigation bar with Home, About, Events, and Contact options.

**Step 6:** Create an event registration form with fields such as Name, Email ID, Phone Number, and Event Name.

**Step 7:** Add a Submit or Register button to the registration form.

**Step 8:** Design a confirmation page to display successful registration details.

**Step 9:** Apply suitable colors, fonts, icons, and images to improve the user interface.

**Step 10:** Create interactive prototypes by connecting buttons and pages using Figma Prototype mode.

**Step 11:** Test the design and check the navigation between different screens.

**Step 12:** Make necessary changes to improve the design and user experience.

**Step 13:** Share or publish the final design using the Figma sharing option.

**Step 14:** Deploy the developed web application using a suitable hosting platform.

**Step 15:** Stop the process.


## CODE:

<!DOCTYPE html>
<html>
<head>
    <title>Event Registration</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f0f2f5;
            margin: 0;
            padding: 0;
        }

        header {
            background: #4b4ded;
            color: white;
            text-align: center;
            padding: 25px;
        }

        .container {
            width: 400px;
            max-width: 85%;
            background: white;
            margin: 40px auto;
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 4px 10px #ccc;
        }

        h2 {
            text-align: center;
            color: #333;
        }

        label {
            display: block;
            margin-top: 15px;
            font-weight: bold;
        }

        input, select {
            width: 100%;
            padding: 10px;
            margin-top: 5px;
            border: 1px solid #ccc;
            border-radius: 5px;
            box-sizing: border-box;
        }

        button {
            width: 100%;
            background: #4b4ded;
            color: white;
            padding: 12px;
            border: none;
            border-radius: 5px;
            margin-top: 20px;
            cursor: pointer;
            font-size: 16px;
        }

        button:hover {
            background: #3333bb;
        }

        #message {
            text-align: center;
            color: green;
            margin-top: 15px;
        }

        footer {
            text-align: center;
            background: #333;
            color: white;
            padding: 15px;
            margin-top: 40px;
        }
    </style>
</head>

<body>

<header>
    <h1>Event Registration</h1>
    <p>Register Now and Be Part of the Event!</p>
</header>

<div class="container">

    <h2>Registration Form</h2>

    <form id="registrationForm">

        <label>Full Name</label>
        <input type="text" id="name"
               placeholder="Enter your name" required>

        <label>Email Address</label>
        <input type="email" id="email"
               placeholder="Enter your email" required>

        <label>Phone Number</label>
        <input type="tel" id="phone"
               placeholder="Enter phone number"
               pattern="[0-9]{10}" required>

        <label>Select Event</label>
        <select id="event" required>
            <option value="">Choose an Event</option>
            <option>Technical Symposium</option>
            <option>Workshop</option>
            <option>Hackathon</option>
            <option>Cultural Event</option>
        </select>

        <label>Event Date</label>
        <input type="date" id="date" required>

        <button type="submit">Register Now</button>

    </form>

    <p id="message"></p>

</div>

<footer>
    <p>&copy; 2026 Event Registration. All Rights Reserved.</p>
</footer>

<script>
    document.getElementById("registrationForm")
    .addEventListener("submit", function(event) {

        event.preventDefault();

        let name = document.getElementById("name").value;
        let selectedEvent = document.getElementById("event").value;

        document.getElementById("message").innerHTML =
            "Registration Successful!<br>Welcome " +
            name + "!<br>Event: " + selectedEvent;

        this.reset();
    });
</script>

</body>
</html>


## OUTPUT:
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/4491733c-d442-4b78-bad6-ccfbc8484574" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
