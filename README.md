# Ex03 Time Table
## Date: 4/12/2026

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
### views.py
```python
from django.shortcuts import render


def timetable(request):
    return render(request, 'timetable/timetable.html')
```

### urls.py
```python
from django.contrib import admin
from django.urls import path
from timetable import views

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', views.timetable, name='timetable'),
]
```

### timetable.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Semester Timetable</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 30px; }
    h1 { text-align: center; }
    table { border-collapse: collapse; width: 100%; text-align: center; }
    th, td { border: 1px solid #333; padding: 10px; }
    th { background: #2c3e50; color: #fff; }
    td.lunch { background: #f5e6a8; font-weight: bold; }
  </style>
</head>
<body>
  <h1>Semester Slot Timetable</h1>
  <table>
    <tr>
      <th>Day / Time</th>
      <th>8:00 - 8:50</th>
      <th>8:50 - 9:40</th>
      <th>9:50 - 10:40</th>
      <th>10:40 - 11:30</th>
      <th>11:30 - 12:20</th>
      <th>12:20 - 1:10</th>
      <th>1:10 - 2:00</th>
      <th>2:00 - 2:50</th>
    </tr>
    <tr>
      <th>Monday</th>
      <td>A1 - Course 1</td><td>B1 - Course 2</td><td>C1 - Course 3</td>
      <td>D1 - Course 4</td><td>E1 - Course 5</td><td class="lunch">Lunch</td>
      <td>L1 - Lab</td><td>L2 - Lab</td>
    </tr>
    <tr>
      <th>Tuesday</th>
      <td>B1 - Course 2</td><td>C1 - Course 3</td><td>D1 - Course 4</td>
      <td>E1 - Course 5</td><td>A1 - Course 1</td><td class="lunch">Lunch</td>
      <td>-</td><td>-</td>
    </tr>
    <tr>
      <th>Wednesday</th>
      <td>C1 - Course 3</td><td>D1 - Course 4</td><td>E1 - Course 5</td>
      <td>A1 - Course 1</td><td>B1 - Course 2</td><td class="lunch">Lunch</td>
      <td>-</td><td>-</td>
    </tr>
    <tr>
      <th>Thursday</th>
      <td>D1 - Course 4</td><td>E1 - Course 5</td><td>A1 - Course 1</td>
      <td>B1 - Course 2</td><td>C1 - Course 3</td><td class="lunch">Lunch</td>
      <td>-</td><td>-</td>
    </tr>
    <tr>
      <th>Friday</th>
      <td>E1 - Course 5</td><td>A1 - Course 1</td><td>B1 - Course 2</td>
      <td>C1 - Course 3</td><td>D1 - Course 4</td><td class="lunch">Lunch</td>
      <td>-</td><td>-</td>
    </tr>
  </table>
</body>
</html>
```

## OUTPUT
<img width="1907" height="952" alt="image" src="https://github.com/user-attachments/assets/1e8f7612-ac8a-4ca1-b0e4-e4fcd6d6942d" />


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
