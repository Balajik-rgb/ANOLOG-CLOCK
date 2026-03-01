# ANOLOG-CLOCK
⏰ Project Title
Analog Clock using HTML, CSS & JavaScript
📖 Description
This project is a real-time Analog Clock built using HTML, CSS, and JavaScript.
It displays the current system time with moving hour, minute, and second hands.
The clock updates automatically every second using JavaScript.
🛠 Technologies Used
HTML – To create the structure of the clock
CSS – To design the circular clock and style the hands
JavaScript – To fetch current time and rotate the hands dynamically
⚙️ How It Works
HTML creates the clock container and hands.
CSS styles the clock into a circular shape.
JavaScript uses the Date() object to get current time.
The hands rotate using degree calculations.
setInterval() updates the clock every second.
✨ Features
Real-time working clock
Smooth hand movement
Simple and clean design
Beginner-friendly project
Runs in any browser
▶️ How to Run
Create a file named index.html.
Copy the complete code below.
Save the file.
Open it in any web browser.
The clock will start automatically.
🧩 Complete Code with Step-by-Step Explanation
🔹 Step 1: HTML Structure
Html
Copy code
<!DOCTYPE html>
<html>
<head>
    <title>Analog Clock</title>
Explanation:
<!DOCTYPE html> → Defines HTML5 document
<html> → Root element
<head> → Contains title and styles
<title> → Browser tab name
🔹 Step 2: CSS Styling
Html
Copy code
<style>
body {
    background: black;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}
Explanation:
display: flex → Center content
justify-content: center → Horizontal center
align-items: center → Vertical center
height: 100vh → Full screen height
Clock Design
Css
Copy code
.clock {
    width: 300px;
    height: 300px;
    border: 8px solid white;
    border-radius: 50%;
    position: relative;
}
Explanation:
width & height → Size of clock
border-radius: 50% → Makes circle
position: relative → Allows hands to position inside
Hands Design
Css
Copy code
.hand {
    position: absolute;
    bottom: 50%;
    left: 50%;
    transform-origin: bottom;
}
Explanation:
position: absolute → Precise placement
bottom: 50% → Start from center
transform-origin: bottom → Rotate from bottom
Individual Hands
Css
Copy code
.hour {
    width: 6px;
    height: 80px;
    background: white;
}

.minute {
    width: 4px;
    height: 110px;
    background: white;
}

.second {
    width: 2px;
    height: 130px;
    background: red;
}
Explanation:
Hour → Short & thick
Minute → Medium
Second → Long & thin
🔹 Step 3: HTML Body
Html
Copy code
</head>
<body>

<div class="clock">
    <div class="hand hour" id="hour"></div>
    <div class="hand minute" id="minute"></div>
    <div class="hand second" id="second"></div>
</div>
Explanation:
Main clock container
Three hands with unique IDs for JavaScript
🔹 Step 4: JavaScript Logic
Html
Copy code
<script>
function updateClock() {
    const now = new Date();
Explanation:
new Date() → Gets current system time
Javascript
Copy code
const hour = now.getHours();
    const minute = now.getMinutes();
    const second = now.getSeconds();
Explanation:
Fetch hour, minute, second separately
Degree Calculation
Javascript
Copy code
const hourDeg = (hour % 12) * 30 + minute * 0.5;
    const minuteDeg = minute * 6;
    const secondDeg = second * 6;
Explanation:
360° ÷ 12 = 30° per hour
360° ÷ 60 = 6° per minute
360° ÷ 60 = 6° per second
minute * 0.5 makes hour hand move smoothly
Apply Rotation
Javascript
Copy code
document.getElementById("hour").style.transform =
        `translateX(-50%) rotate(${hourDeg}deg)`;

    document.getElementById("minute").style.transform =
        `translateX(-50%) rotate(${minuteDeg}deg)`;

    document.getElementById("second").style.transform =
        `translateX(-50%) rotate(${secondDeg}deg)`;
}
Explanation:
Select each hand
Rotate using calculated degrees
Auto Update Every Second
Javascript
Copy code
setInterval(updateClock, 1000);
updateClock();
</script>
Explanation:
Runs function every 1000 milliseconds (1 second)
Clock updates continuously
Html
Copy code
</body>
</html>
👨‍💻 Author
Balaji

Please check my LinkedIn profile and explain clearly : - www.linkedin.com/in/
balaji-kamasani-544b62320

OUT PUT : -

<img width="1338" height="762" alt="image" src="https://github.com/user-attachments/assets/338f30cb-08cc-4ff0-8e1b-84f4f4c63f28" /> 


<img width="1365" height="757" alt="image" src="https://github.com/user-attachments/assets/0014d3f9-be10-4150-8e46-f6cb496dc852" />



