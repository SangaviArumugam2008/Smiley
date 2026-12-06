# Ex07 Smiley Drawing using HTML5 Canvas
## Date:06.12.2026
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
    <title>Canvas</title>
</head>
<body>

<canvas id="outerCanvas" width="400" height="300"
        style="border:2px solid black;">

    

</canvas>

<script>
    var canvas = document.getElementById("outerCanvas");
    var ctx = canvas.getContext("2d");

    //  canvas background
    ctx.fillStyle = "lightblue";
    ctx.fillRect(0, 0, 400, 300);

    // Smiley face
    ctx.beginPath();
    ctx.arc(200, 120, 50, 0, 2 * Math.PI);
    ctx.fillStyle = "yellow";
    ctx.fill();
    ctx.stroke();

    // Eyes
    ctx.beginPath();
    ctx.arc(185, 105, 5, 0, 2 * Math.PI);
    ctx.arc(215, 105, 5, 0, 2 * Math.PI);
    ctx.fillStyle = "black";
    ctx.fill();

    // Smile
    ctx.beginPath();
    ctx.arc(200, 120, 25, 0, Math.PI);
    ctx.stroke();

    // Name at bottom
    ctx.font = "20px Arial";
    ctx.fillStyle = "black";
    ctx.textAlign = "center";
    ctx.fillText("A.Sangavi 26017697", 200, 260);

</script>

</body>
</html>

```
## OUTPUT

![alt text](<Screenshot (54).png>)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
