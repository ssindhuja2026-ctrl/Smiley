# Ex07 Smiley Drawing using HTML5 Canvas
## Date:7.12.2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```
<!DOCTYPE html>
<html>
<head>
    <title>Smiley Drawing</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #89f7fe, #66a6ff);
            text-align: center;
            margin: 0;
            padding: 40px;
        }

        h1 {
            color: #222;
        }

        .container {
            background: white;
            width: 450px;
            margin: auto;
            padding: 25px;
            border-radius: 15px;
            box-shadow: 0 5px 15px #555;
        }

        canvas {
            border: 3px solid #333;
            border-radius: 10px;
            background: #fff;
        }
    </style>
</head>

<body>

    <div class="container">
        <h1>Smiley Face Drawing</h1>

        <canvas id="smileyCanvas"
                width="350"
                height="300">
        </canvas>

        <h3>Have a Nice Day!</h3>
    </div>

    <script>
        const canvas = document.getElementById("smileyCanvas");
        const ctx = canvas.getContext("2d");

        // Draw face
        ctx.beginPath();
        ctx.arc(175, 145, 100, 0, 2 * Math.PI);
        ctx.fillStyle = "yellow";
        ctx.fill();
        ctx.strokeStyle = "black";
        ctx.lineWidth = 4;
        ctx.stroke();

        // Draw left eye
        ctx.beginPath();
        ctx.arc(140, 115, 10, 0, 2 * Math.PI);
        ctx.fillStyle = "black";
        ctx.fill();

        // Draw right eye
        ctx.beginPath();
        ctx.arc(210, 115, 10, 0, 2 * Math.PI);
        ctx.fill();

        // Draw nose
        ctx.beginPath();
        ctx.arc(175, 150, 7, 0, 2 * Math.PI);
        ctx.fillStyle = "orange";
        ctx.fill();

        // Draw smiling mouth
        ctx.beginPath();
        ctx.arc(175, 145, 60, 0.2 * Math.PI, 0.8 * Math.PI);
        ctx.strokeStyle = "red";
        ctx.lineWidth = 5;
        ctx.stroke();

    </script>

</body>
</html>
```


## OUTPUT
![alt text](<Screenshot 2026-12-07 223238.png>)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
