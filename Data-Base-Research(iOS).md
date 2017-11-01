We conducted a study for two most popular DataBases with encryption: [Realm](https://realm.io/docs/swift/latest/) and
[SQLite + SQLCipher](https://github.com/stephencelis/SQLite.swift).

In our study we make 100 0000 of inserts for both db.

## **Results of Realm for writing:**
### iPhone 6
1595.26757625 seconds ≈ 26.5 minutes

### iPhone 5s
1712.079746083 seconds ≈ 28.5 minutes


## **Realm reading:**
### iPhone 6
63.889594291 seconds ≈ 1.02 minute   --- All objects one by one

Object id = 25000 -----    0.024680166 seconds

Object id = 50000 -----    0.000911209 seconds

Object id = 75000 -----    0.00061875  seconds

### iPhone 5s
66.468130708 seconds ≈ 1.04 minute   --- All objects one by one

Object id = 25000 -----    0.023555917 seconds

Object id = 50000 -----    0.0009235 seconds

Object id = 75000 -----    0.000887458  seconds

----------------------------------------------------------------------------------------------------
 Also Realm is the most popular db and has nice support of dev comunity.

----------------------------------------------------------------------------------------------------

## Results of SQLite + SQLCipher

### ---**Writing:**

### iPhone 6
1627.521456 seconds ≈ 27 minutes

### iPhone 6s
1504.579757208 seconds ≈ 25 minutes


### ---**Reading**

### iPhone 6
120.184145834 seconds ≈ 2 minutes    --- All objects one by one

Object id = 25000 -----    0.005854 seconds

Object id = 50000 -----    0.00222675 seconds

Object id = 75000 -----    0.003761292 seconds

### iPhone 6s
100.734026542 seconds ≈ 1.8 minute   --- All objects one by one

Object id = 25000 -----    0.022970333 seconds

Object id = 50000 -----    0.000941875 seconds

Object id = 75000 -----    0.000759333 seconds

------------------------------------------------------------------------------------------------------------

This db was very not user friendly for developer and get many time for install.




# REALM

|Device|Write 100K|Read 100K|get id = 25000|get id = 50000|get id = 750000|
|-------|----------|---------|--------------|--------------|---------------|
|iPhone-6|1595.26757625 seconds ≈ 26.5 minutes|63.889594291 seconds ≈ 1.02 minute|0.024680166 seconds|0.000911209 seconds|0.00061875 seconds|
|iPhone-5s|1712.079746083 seconds ≈ 28.5 minutes|66.468130708 seconds ≈ 1.04 minute|0.023555917 seconds|0.0009235 seconds|0.000887458 seconds|

-----------------------------------------------------------------------------------------------------------------

# SQLite + SQLCipher

|Device|Write 100K|Read 100K|get id = 25000|get id = 50000|get id = 750000|
|-------|----------|---------|--------------|--------------|---------------|
|iPhone 6|1627.521456 seconds ≈ 27 minutes|120.184145834 seconds ≈ 2 minutes|0.005854 seconds|0.00222675 seconds|0.003761292 seconds|
|iPhone 6s|1504.579757208 seconds ≈ 25 minutes|100.734026542 seconds ≈ 1.8 minute|0.022970333 seconds|0.000941875 seconds|0.000759333 seconds|
