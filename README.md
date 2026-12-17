# Ex07 Smiley Drawing using HTML5 Canvas
## Date:17/12/2026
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
<html>
    <head>
        <title>WEB SMILLY</title>
        <style>
            canvas
            {
                border: 25px solid brown;
                background-color: lavender;
            }
        </style>
    </head>
    <body>
        <canvas id="graph" height="570" width="840"></canvas>
        <script>
            var c = document.getElementById('graph');
            var ctx = c.getContext('2d');

            ctx.beginPath();
            ctx.arc(400,250,190,0,2*Math.PI);
            ctx.fillStyle='yellow';
            ctx.strokeStyle='black';
            ctx.lineWidth=4;
            ctx.stroke();
            ctx.fill();

            ctx.beginPath();
            ctx.arc(480,210,20,0,2*Math.PI);
            ctx.fillStyle='black';
            ctx.strokeStyle='black';
            ctx.lineWidth=3;
            ctx.stroke();
            ctx.fill();

            ctx.beginPath();
            ctx.arc(320,210,20,0,2*Math.PI);
            ctx.fillStyle='black';
            ctx.strokeStyle='black';
            ctx.lineWidth=3;
            ctx.stroke();
            ctx.fill();

            ctx.beginPath();
            ctx.arc(400,300,80,0,Math.PI);
            ctx.fillStyle='yellow';
            ctx.strokeStyle='darked';
            ctx.lineWidth=5;
            ctx.fill();
            ctx.stroke();

            ctx.beginPath();
            ctx.arc(465, 338, 35, 1.6*Math.PI, 0.6*Math.PI);
            ctx.fillStyle='red';
            ctx.strokeStyle='darked';
            ctx.lineWidth=3;
            ctx.fill();
            ctx.stroke();

            ctx.font = '50px Arial';
            ctx.fillStyle='brown';
            ctx.fillText('GOKUL K - 26017366', 180, 500);
        </script>
    </body>
</html>
```
          
## OUTPUT
<img width="1915" height="1077" alt="Screenshot 2026-12-17 205339" src="https://github.com/user-attachments/assets/1ee0c97f-526f-4bee-ad74-f1a7086c8891" />


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
