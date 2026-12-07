# Ex02 Django ORM Web Application
## Date: 7/12/2026

## AIM
To develop a Django Application to store and retrieve data from a Vehicle Service Database platform using Object Relational Mapping(ORM).

## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Detect changes and create migration files that describe how to modify the database schema

### STEP 5:
Execute the migration files and update the database schema to match your Django models

### STEP 6:
Create a superuser with full access rights to all models and data through the admin interface.

### STEP 7:
Apply the migration files of the created app to the database

### STEP 8:
Execute Django admin using localhost and create details for 10 entries

## PROGRAM
'''
admin.py

from django.contrib import admin
from .models import Employee, EmployeeAdmin

admin.site.register(Employee, EmployeeAdmin)


models.py
from django.db import models
from django.db import models
from django.contrib import admin

class Employee(models.Model):
    eid = models.CharField(max_length=20, help_text="Employee ID")
    name = models.CharField(max_length=100)
    salary = models.IntegerField()
    age = models.IntegerField()
    email = models.EmailField()

class EmployeeAdmin(admin.ModelAdmin):
    list_display = ('eid', 'name', 'salary', 'age', 'email')
'''


## OUTPUT

<img width="1076" height="787" alt="Screenshot 2026-12-01 222853" src="https://github.com/user-attachments/assets/4c62fefa-547d-41f5-a056-c748d0e0d469" />


## RESULT
Thus the program for creating vehicle service Database using ORM hss been executed successfully.
