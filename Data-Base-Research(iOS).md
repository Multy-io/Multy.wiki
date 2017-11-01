We conducted a study for two most popular DataBases with encryption: [Realm](https://realm.io/docs/swift/latest/) and
[SQLite + SQLCipher](https://github.com/stephencelis/SQLite.swift).

*If your project requires encryption or speed, then Realm is an obvious choice. If your project has a complex data model that changes frequently, then Core Data might be a better choice.
[Proof of concept](https://cocoacasts.com/core-data-or-realm/)


In our study we make 100 0000 of inserts for both db.

# REALM

|Device|Write 100K|Read 100K|get id = 25000|get id = 50000|get id = 750000|
|-------|----------|---------|--------------|--------------|---------------|
|iPhone-6|1595.26757625 seconds ≈ 26.5 minutes|63.889594291 seconds ≈ 1.02 minute|0.024680166 seconds|0.000911209 seconds|0.00061875 seconds|
|iPhone-5s|1712.079746083 seconds ≈ 28.5 minutes|66.468130708 seconds ≈ 1.04 minute|0.023555917 seconds|0.0009235 seconds|0.000887458 seconds|


Also Realm is the most popular db and has nice support of dev comunity.
-----------------------------------------------------------------------------------------------------------------

# SQLite + SQLCipher

|Device|Write 100K|Read 100K|get id = 25000|get id = 50000|get id = 750000|
|-------|----------|---------|--------------|--------------|---------------|
|iPhone 6|1627.521456 seconds ≈ 27 minutes|120.184145834 seconds ≈ 2 minutes|0.005854 seconds|0.00222675 seconds|0.003761292 seconds|
|iPhone 6s|1504.579757208 seconds ≈ 25 minutes|100.734026542 seconds ≈ 1.8 minute|0.022970333 seconds|0.000941875 seconds|0.000759333 seconds|


This db was very not user friendly for developer and get many time for install.
