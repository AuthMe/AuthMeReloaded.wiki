This page contains a list of _breaking changes_, i.e. of changes in AuthMe that may require plugin users to make adjustments.

Version                       | Description
----------------------------- | ----------
5.2 ([2015-12-28](https://github.com/AuthMe-Team/AuthMeReloaded/commit/0688a8645a31e61f2055227e1bd63d2b5bb8859a)) | 
PlainText is automatically changed to SHA256 HashAlgorithm and all password are hashed
5.2 ([2015-12-26](https://github.com/AuthMe-Team/AuthMeReloaded/commit/41e400e9dd9c6a5194bb739d022d81d004a4159d)) | Flatfile data source and converters _to_ flatfile no longer supported. Use Sqlite.
5.2 ([2015-12-23](https://github.com/AuthMe-Team/AuthMeReloaded/commit/8bfb56f34e010a96107bd435b94ce7bd7fc527fd)) | Setting `settings.restrictions.enablePasswordVerifier` renamed to `enablePasswordConfirmation`
5.2 ([2015-12-22](https://github.com/AuthMe-Team/AuthMeReloaded/commit/8f098933371767130b2a533ec9ad0f6075c2522b)) | email.html: Placeholders are like `<playername />`, not `<playername>` or `%playername%`. ([Template](https://github.com/AuthMe-Team/AuthMeReloaded/blob/8f098933371767130b2a533ec9ad0f6075c2522b/src/main/resources/email.html))
5.1&nbsp;([2015‑12‑05](https://github.com/AuthMe-Team/AuthMeReloaded/commit/f1c3eed0699e15640731c4cd06f5feb198ef6553)) | Changed permission nodes ([up-to-date list](https://github.com/AuthMe-Team/AuthMeReloaded/blob/master/src/tools/docs/permission_nodes.md))
5.1 ([2015-12-04](https://github.com/AuthMe-Team/AuthMeReloaded/commit/e781115d7cf66db57a436de8d21693aa05d50be3)) | Configurable text sent in email moved from config.yml to email.html
5.1 ([2015-11-27](https://github.com/AuthMe-Team/AuthMeReloaded/commit/67244d5e7bf45b58323fdd9808afe5d245d67c66)) | Bug fix: Using /authme register no longer changes the password to all lower-case