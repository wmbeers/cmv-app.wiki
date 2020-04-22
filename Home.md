# Persistent Branches

* **estMap** The production branch published to www.fla-etat.org/est/secure/map
* **stage** The testing branch published to stage.fla-etat.org/est/secure/map
* **publicSite** The public-site branch with configuration to exclude editing capabilities and skip the logon/token/etc. used by the EST map. Published to both etdmpub.fla-etat.org/est/map and pubdev.fla-etat.org/est/map.

Branches for pre-prod, dev, and pubDev may be added at a later date. As of this writing feature branches (see below) are what are typically published to dev, and estMap is what is typically published to pre-prod (using preprod.bat) after feature branches are merged to estMap after testing is complete.

# Feature Branches
All bug fixes and enhancements should start on their own branch from estMap. When ready for testing, use merge or cherry-pick to migrate changes to the **stage** branch and deploy with stage.bat. When testing is complete, use merge or cherry-pick to migrate changes from the feature branch (NOT stage) to estMap, deploy with preprod.bat, verify on pre-prod, and when ready deploy to production with prod.bat.

# Typical Workflow
1. When an issue or enhancement is identified, create a bug in Bugzilla as well as a companion issue in GitHub. If the issue affects the public site, tag the GitHub issue with the **public site** tag.
2. Branch estMap into a new branch, named with some brief identifier and the GitHub issue number.
3. Switch to the new branch, make necessary changes, commit to new branch.
4. When ready for testing, merge or cherry-pick the changes from the new branch to the **stage** branch.
5. Migrate any Java-side changes to the Stage SVN branch.
6. Deploy to Stage with stage.bat, and usual routine for Java-side changes.
1. If issue also applies to the public site, merge/cherry pick changes to the **publicSite** branch and deploy with pubdev.bat.
7. Update Bugzilla and GitHub issue.
8. Test.
9. When verified, migrate any Java-side changes to Preprod SVN branch, merge or cherry-pick from the feature branch (NOT stage) to estMap. (Or create a pull request. I'm typically not doing these because it's a request from me to me.)
10. Deploy to pre-prod and verify changes are merged correctly.
11. Submit a Change Approval Request
12. On approval, or after COB (depending on whether changes will impact availability), publish to prod.
13. If issue also applies to the public site, deploy with pubprod.bat.