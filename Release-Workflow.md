1. Merge all feature branches
2. Up `Build` and `Version` numbers
3. Up `Soft`(if need `Hard`) versions
4. Test previous build with new server features
5. Test update from previous -> new build(get some money on previous build and then instal new)
6. Check localization on new features
7. Add new analytics events(if needed)
8. Regression test from Tester(developer test on iPad)
9. Regression BugFix
10. Create pull request to Multy/master with tag `RELEASE %version% %buildNumber%`
11. Create `Release_%version%_%buildNumber%_BugFix` branch
12. If need! Change description, upload new screenshots in AppStore/Play Market
13. Add `What's new` to AppStore/Play Market
14. Upload
