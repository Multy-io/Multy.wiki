We conducted a study for two most popular DataBases with encryption: [Realm](https://realm.io/docs/swift/latest/) and
[SQLite + SQLCipher](https://github.com/stephencelis/SQLite.swift).

In our study we make 100 0000 of inserts for both db.

### _**Results of Realm for writing:**_
iPhone 6
1595.26757625 seconds ≈ 26.5 minutes

iPhone 5s
1712.079746083 seconds ≈ 28.5 minutes


### _**Realm reading(100K objects):**_
iPhone 6
63.889594291 seconds ≈ 1.02 minute

iPhone 5s
66.468130708 seconds ≈ 1.04 minute

----------------------------------------------------------------------------------------------------
 Also Realm is the most popular db and has nice support of dev comunity.

----------------------------------------------------------------------------------------------------

### Results of SQLite + SQLCipher

## Writing:

iPhone 6
1627.521456 seconds ≈ 27 minutes

iPhone 6s
1504.579757208 seconds ≈ 25 minutes


## Reading

iPhone 6
120.184145834 seconds ≈ 2 minutes

iPhone 6s
100.734026542 seconds ≈ 1.8 minute

------------------------------------------------------------------------------------------------------------

This db was very not user friendly for developer and get many time for install.