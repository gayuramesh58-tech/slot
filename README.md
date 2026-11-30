# Ex03 Time Table
## Date:30/11/2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
~~~
<!DOCTYPE html>
<html>
<head>
<title>Time Table</title>
</head>
<body>
<centre>
<img src ="/static/logo.png" height="100" width="540" > 
</centre>
<br>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f2f4f7;
            padding: 20px;
        }

        h1 {
            text-align: center;
            color: #123c69;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            background: white;
        }

        th, td {
            border: 1px solid #777;
            padding: 12px;
            text-align: center;
        }

        th {
            background: #1769aa;
            color: white;
        }

        td:first-child {
            background: #dceaf7;
            font-weight: bold;
        }
    </style>
</head>

<body>

<h1>TIME TABLE</h1>

<table>

<tr>
    <th>DAY</th>
    <th>08:00 - 09:29 AM</th>
    <th>09:45 - 11:14 AM</th>
    <th>11:30 AM - 12:14 PM</th>
    <th>12:15 - 12:59 PM</th>
    <th>01:15 - 02:44 PM</th>
    <th>03:00 - 04:29 PM</th>
</tr>

<tr>
    <td>MONDAY</td>
    <td>Computer Architecture</td>
    <td>Python Programming</td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
    <td>Fundamentals of Web Application Development</td>
</tr>

<tr>
    <td>TUESDAY</td>
    <td>Software Engineering</td>
    <td>Calculus and Matrix Algebra</td>
    <td>-</td>
    <td>SCOFT Mentor Meet</td>
    <td>Calculus and Matrix Algebra</td>
    <td>Engineering Design and Modelling</td>
</tr>

<tr>
    <td>WEDNESDAY</td>
    <td>Software Engineering</td>
    <td>-</td>
    <td>SCOFT Mentor Meet</td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
</tr>

<tr>
    <td>THURSDAY</td>
    <td>Python Programming</td>
    <td>-</td>
    <td>SCOFT Mentor Meet</td>
    <td>-</td>
    <td>Fundamentals of Web Application Development</td>
    <td>-</td>
</tr>

<tr>
    <td>FRIDAY</td>
    <td>Career Development Skills</td>
    <td>-</td>
    <td>SCOFT Mentor Meet</td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
</tr>

<tr>
    <td>SATURDAY</td>
    <td>Python Programming</td>
    <td>Computer Architecture</td>
    <td>SCOFT Mentor Meet</td>
    <td>-</td>
    <td>Fundamentals of Web Application Development</td>
    <td>Engineering Design and Modelling</td>
</tr>

</table>

</body>
</html>
~~~

## OUTPUT!
<img width="1449" height="501" alt="Screenshot 2026-11-30 181638" src="https://github.com/user-attachments/assets/a6f48b42-fc94-41b4-b4ea-e3fc4cf4e682" />


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
