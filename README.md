# Ex08 CAMU Schedule using Bootstrap
## Date:18-11-2026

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
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>CAMU Schedule</title>

    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">

    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>

    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
</head>

<body>

    <!-- Navigation Bar -->
    <nav class="navbar navbar-inverse">
        <div class="container-fluid">
            <div class="navbar-header">
                <a class="navbar-brand" href="#">CAMU Schedule</a>
            </div>
        </div>
    </nav>

    <div class="container-fluid">

        <h2 class="text-center text-primary">
            TIME TABLE - Magesh M
        </h2>

        <br>

        <!-- Main Timetable -->
        <div class="table-responsive">

            <table class="table table-bordered table-striped table-hover">

                <tr class="bg-primary">
                    <th class="bg-primary">DAY/TIME</th>
                    <th class="bg-primary">MONDAY</th>
                    <th class="bg-primary">TUESDAY</th>
                    <th class="bg-primary">WEDNESDAY</th>
                    <th class="bg-primary">THURSDAY</th>
                    <th class="bg-primary">FRIDAY</th>
                    <th class="bg-primary">SATURDAY</th>
                </tr>

                <tr>
                    <th class="bg-warning">8.00am TO 9.30am</th>
                    <td class="bg-danger">FREE SLOT</td>
                    <td>EDM</td>
                    <td>SNM</td>
                    <td>PP</td>
                    <td>PP</td>
                    <td>SNM</td>
                </tr>

                <tr>
                    <th class="bg-warning">9.45am TO 11.15am</th>
                    <td>PP</td>
                    <td>EDM</td>
                    <td class="bg-danger">FREE SLOT</td>
                    <td>FWAD </td>
                    <td class="bg-danger">FREE SLOT</td>
                    <td>CDS </td>
                </tr>

                <tr>
                    <th class="bg-warning">11.30am TO 12.15pm</th>
                    <td class="bg-danger">FREE SLOT</td>
                    <td class="bg-danger">FREE SLOT</td>
                    <td class="bg-danger">FREE SLOT</td>
                    <td class="bg-danger">FREE SLOT</td>
                    <td>MENTOR MEET</td>
                    <td class="bg-danger">FREE SLOT</td>
                </tr>

                <tr>
                    <th class="bg-warning">12.15pm TO 1.00pm</th>
                    <td>MENTOR MEET</td>
                    <td>MENTOR MEET</td>
                    <td>MENTOR MEET</td>
                    <td>MENTOR MEET</td>
                    <td class="bg-danger">FREE SLOT</td>
                    <td class="bg-danger">FREE SLOT</td>
                </tr>

                <tr>
                    <th class="bg-warning">1.00pm TO 2.45pm</th>
                    <td>FWAD</td>
                    <td>EMP </td>
                    <td class="bg-danger">FREE SLOT</td>
                    <td class="bg-danger">FREE SLOT</td>
                    <td>FWAD </td>
                    <td>BEEE </td>
                </tr>

                <tr>
                    <th class="bg-warning">3.00pm TO 4.30pm</th>
                    <td class="bg-danger">FREE SLOT</td>
                    <td class="bg-danger">FREE SLOT</td>
                    <td>EMP</td>
                    <td class="bg-danger">FREE SLOT</td>
                    <td class="bg-danger">FREE SLOT</td>
                    <td class="bg-danger">FREE SLOT</td>
                </tr>

            </table>

        </div>

        <br>

        <!-- Subject Details -->
        <h2 class="text-center text-primary">
            SUBJECT DETAILS
        </h2>

        <div class="table-responsive">

            <table class="table table-bordered table-striped table-hover">

                <tr class="bg-primary">
                    <th class="bg-primary">S. No.</th>
                    <th class="bg-primary">Subject Code</th>
                    <th class="bg-primary">Subject Name</th>
                </tr>

                <tr>
                    <td>1.</td>
                    <td>19Al301</td>
                    <td>Python Programming</td>
                </tr>

                <tr>
                    <td>2.</td>
                    <td>19Al414</td>
                    <td>Fundamental of Web Application</td>
                </tr>

                <tr>
                    <td>3.</td>
                    <td>19Al302</td>
                    <td>Engineering Design and Modelling</td>
                </tr>

                <tr>
                    <td>4.</td>
                    <td>19MA211</td>
                    <td>Statistics and Numerical Method</td>
                </tr>

                <tr>
                    <td>5.</td>
                    <td>19EE404</td>
                    <td>Digital Electronics</td>
                </tr>

                <tr>
                    <td>6.</td>
                    <td>19EN101</td>
                    <td>Communicative English</td>
                </tr>

                <tr>
                    <td>8.</td>
                    <td>ECA-SCOFT-M</td>
                    <td>Mentor Meeting</td>
                </tr>

            </table>

        </div>

    </div>

    <!-- Footer -->
    <footer class="navbar-inverse text-center">
        <p class="text-center text-muted">
            Designed by Magesh M | B.Tech Artificial Intelligence and Machine Learning
        </p>
    </footer>

</body>
</html>
```
## OUTPUT:

<img width="1280" height="491" alt="WhatsApp Image 2026-12-11 at 10 08 32 AM" src="https://github.com/user-attachments/assets/049d4514-f9b4-4a8f-8d88-1aee01ce4be5" />

w<img width="1600" height="844" alt="WhatsApp Image 2026-12-11 at 9 52 11 AM" src="https://github.com/user-attachments/assets/521e6387-9b94-4d64-912c-2e6af08642b3" />

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
