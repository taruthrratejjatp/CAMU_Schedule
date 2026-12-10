# Ex08 CAMU Schedule using Bootstrap
## Date:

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
```<html>
<head>
    <title>Slot Time Table</title>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>
<body>
    <div class="container">
        <h4 align="center">SLOT TIME TABLE - TARUTHRRA TEJJA TP (26010324)</h4>

        <table class="table table-hover table-bordered">
            <tr align="center" class="bg-info">
                <th>Day/Time</th>
                <th>Monday</th>
                <th>Tuesday</th>
                <th>Wednesday</th>
                <th>Thursday</th>
                <th>Friday</th>
                <th>Saturday</th>
            </tr>
            <tr align="center" class="bg-danger">
                <th>8-10</th>
                <td>CA</td>
                <td>FCC</td>
                <td>CAL</td>
                <td>PY</td>
                <td>FCC</td>
                <td>FREE SLOT</td>
            </tr>
            <tr align="center" class="bg-success">
                <th>10-11</th>
                <td>PY</td>
                <td>FWAD</td>
                <td>FREE SLOT</td>
                <td>FREE SLOT</td>
                <td>FWAD</td>
                <td>CA</td>
            </tr>
            <tr align="center" class="bg-warning">
                <th>11-12</th>
                <td colspan="3">MENTOR MEET</td>
                <td>FREE SLOT</td>
                <td colspan="2">MENTOR MEET</td>
            </tr>
            <tr class="bg-primary">
                <th>11-12</th>
                <td align="center" colspan="6">LUNCH</td>
            </tr>
            <tr align="center" class="bg-danger">
                <th>1-3</th>
                <td>FWAD</td>
                <td>CAL</td>
                <td>FREE SLOT</td>
                <td>CDS</td>
                <td>FREES SLOT</td>
                <td>BEEE</td>
            </tr>
            <tr align="center" class="bg-success">
                <th>3-5</th>
                <td>FREE SLOT</td>
                <td>PY</td>
                <td colspan="4">FREE SLOT</td>
            </tr>
        </table>

        <br><br>

        <table class="table table-hover table-bordered">
            <tr class="bg-info">
                <th>S. No.</th>
                <th>Subject Code</th>
                <th>Subject Name</th>
            </tr>
            <tr>
                <td align="center">1.</td>
                <td align="center">19AI414</td>
                <td align="center">Fundamentals of Web Application Development (FWAD)</td>
            </tr>
            <tr>
                <td align="center">3.</td>
                <td align="center">19AI301</td>
                <td align="center">Python Programming (PY)</td>
            </tr>
            <tr>
                <td align="center">2.</td>
                <td align="center">19CS305</td>
                <td align="center">Computer Architure (CA)</td>
            </tr>
            <tr>
                <td align="center">4.</td>
                <td align="center">19CS547</td>
                <td align="center">Fundamentals Of Cryptocurrency (FCC)</td>
            </tr>
            <tr>
                <td align="center">5.</td>
                <td align="center">19MA201</td>
                <td align="center">Calculus and Matrix Algebra (CAL)</td>
            </tr>
            <tr>
                <td align="center">6.</td>
                <td align="center">19EY78</td>
                <td align="center">Career Development Skills (CDS)</td>
            </tr>
            <tr>
                <td align="center">6.</td>
                <td align="center">19EE305</td>
                <td align="center">Basic Electrical Electronic And Measurement Engineering (BEEE)</td>
            </tr>
        </table>
    </div>
</body>
</html>
```

## OUTPUT:

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/abf274a5-41ca-41d8-bdad-50dcd841a746" />

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
