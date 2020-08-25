## 1. Database setup
Enter the MySQL database credentials from your own database.(user, password, host).
! Make sure that the database_NIPT.sql file is present in the current working directory.
**Run the script**
## 2. Import of data
Adjust the nipt_input or nipt_ouput variable to the correct directory: the nipt_output or nipt_input directory.
Next update all the MySQL credentials to the credentials of step 1.
Run the scripts in this order:
1. Quant_report_automated_insert.py
2. Reagent_report_automated_insert.py
3. Run_parameters_automated_insert.py
4. Sequencing_report_automated_insert.py
## 3. Setting up the web application
