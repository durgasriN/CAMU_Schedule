# Ex08 CAMU Schedule using Bootstrap
## Date:10.12.2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<html>
    <head>
        <title>Schedule</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
       </head>
          <body >
            <h3>timetable:durgasriN</h3>
           <table  class="table" cellpadding="5"cellspacing="6" border="6">
            <tr class="bg-primary">
                <th>Day/Time</th>
                <th>Monday</th>
                <th>Tuesday</th>
                <th>Wednesday</th>
                <th>Thursday</th>
                <th>Friday</th>
                <th>Saturday</th>
            </tr>
            <tr class="bg-warning">
                <th >8-9.30</th>
                <th >software</th>
                <th >FREE</th>
                <th >MAT</th>
                <th >python</th>
                <th >python</th>
                <th >MAT</th>
            </tr>
            <tr class="bg-danger">
                <th >9.45-11.15</th>
                <th >python</th>
                <th>WEB</th>
                <th >FREE</th>
                <th >software</th>
                <th >WEB</th>
                <th >EDM</th>
            </tr>
            <tr class="bg-success">
                <th >11.30-12.15</th>
                <th colspan="6">MENTOR MEET</th>
            </tr>
            <tr class="bg-danger">
                <th >1.15-2.45</th>
                <th >WEB</th>
                <th >FREE</th>
                <th>FREE</th>
                <th >EDM</th>
                <th colspan="1" >FREE</th>
                <th>BEEE</th>
            </tr>
            
         </table>
        <br><br>

           <table class="table" cellpadding="5"cellspacing="8" border="6" align="center">
            <tr class="bg-primary">
                <th>S. No.</th>
                <th>Subject Code</th>
                <th align="center">Subject Name</th>
             </tr>
            <tr class="bg-success">
                <th>1.</th>
                <th>19AI201</th>
                <th>Calculus and matrix algebra(MAT)</th>
            </tr>
            <tr  class="bg-danger">
                <th>2.</th>
                <th>19AI414</th>
                <th>Fundamentals of web application develpoment</th>
            </tr>
            <tr class="bg-warning">
                <th>3.</th>
                <th>19CS408</th>
                <th>software engineering(SE)</th>
            </tr>
            <tr  class="bg-success">
                <th>4.</th>
                <th>19MA201</th>
                <th>Python programming(Python)</th>
            </tr >
            <tr class="bg-danger">
                <th>5.</th>
                <th>19AI302</th>
                <th>Engineering design and modelling(EDM)</th>
            </tr>
             <tr  class="bg-warning">
                <th>6.</th>
                <th>19EEE305</th>
                <th>Basic electrical, electronics and measurement engineering(BEEE)</th>
             
             </tr>
        </table>
    </body>
</html>
```

## OUTPUT:
![alt text](image.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
