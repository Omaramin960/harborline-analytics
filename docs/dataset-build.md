# DATA-4 Dataset build – 2026-11-25
Size: Medium, 24 months
Databases: 3
Tables: 76
Database_Size: 6.3 GB Database, Seed 20261031
Number_of_Landing_Files: 11881
Landing_Size: 400.8MB
Data_Sources:
    - WMS: psql db (28 Table, 22,142,333 rows)
    - AX 2012: psql db(30 Table, 2,338,723 rows)
    - IOT: psql db(3 Tables, 1,672,879 rows)
    - Salesforce: MOCK REST API (14 Tables, 38,196 Records)
    - Carrier: Mock tracking API (1 Table,  5,639,302 rows)
Build_Time: Not recorded
Notes: Build total includes ~248k rows not shown per system; source unknown
in WMS the numbers doesn't match
upon calcilating total - deleted it was 22,152,569 (current are 22,142,333) 10236 row difference
AX 12 was 2,338,726 (current are 2,338,723) 3 row difference


Total Orders Before and After 1 day (sim Nov 25 00:00 → Nov 26 00:00 UTC)

WH	before	after	diff
ATL1	284131	284951	820
CHI1	102993	103230	237
DFW1	209733	210351	618
LAX1	95260	95655	395
MTY1	19587	19629	42
NJ1	92454	92695	241
RNO1	131891	132270	379
TOR1	50789	50955	166
