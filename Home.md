Welcome to the tiger_jmeter wiki!

|   | 90%  | median  | error%  |  95% |
|---|---|---|---|---|
| /results  | 50  |  20 |  20 | 2  |
|  /users/data |  30 | 10  |  15 | 0  |
| /contacts  |  88 | 10  |  0 | 4  |


| KPI  |   |  
|---|---|
| /results  | error%=4  |  
| /users/data  | median=7 error%=2  |  
|  /contacts | 90%=90 median=20  error%=5  | 



@red_threshold_violations_count = 4 (1 1 1 1)


Total_count = transaction_count(/results,/contcts...) * checks_count(**Number of red trasholds checks/defined KPIs**)   ( 3*4 )

error_perc = (red_threshold_violations_count / Total_count) * 100    (4/12 *100)