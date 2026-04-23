This page contains a list of _breaking changes_, i.e. of changes in AuthMe that may require plugin users to make adjustments.

Version                       | Description
----------------------------- | ----------
6.0.0 ([2026-02-23](https://github.com/AuthMe/AuthMeReloaded/commit/5c9cd910cc4a1b201f933cdb5b538b570c7a929c)) | We replaced ProtocolLib with PacketEvents
5.6.0 ([2020-01-21](https://github.com/AuthMe/AuthMeReloaded/commit/a43127dd2b9f8eb47706d8df71336d8ebee13dc3)) | The MaxMind GeoIp database now requires a (free) license key, so protection will be disabled by default.
5.6.0 ([2019-12-12](https://github.com/AuthMe/AuthMeReloaded/commit/e05c07799db44de11fe7710af0df4645487dc4bf)) | LuckPerms 5 now supported; LuckPerms 4 no longer compatible.
5.6.0 ([2019-08-11](https://github.com/AuthMe/AuthMeReloaded/commit/d30580d5d45a33d17912b471c1956a050194d024)) | Removed support for CraftBukkit, use Paper or Spigot instead.
5.6.0 ([2019-05-02](https://github.com/AuthMe/AuthMeReloaded/commit/ce4bb43dee62c28746a09ecee259a07cc2c86b13)) | Removed support for bPermissions.
5.5.1 ([2018-11-30](https://github.com/AuthMe/AuthMeReloaded/commit/650a97647afd592fe429c02376ecec41a3a56474)) | Removed support for legacy Flat file storage. Use previous versions to convert beforehand.
5.5.1 ([2018-11-30](https://github.com/AuthMe/AuthMeReloaded/commit/c11e4b9f1554995b49baf840281564cfd95deb8c)) | Removed support for 1.7
5.4 ([2017-08-31](https://github.com/AuthMe/AuthMeReloaded/commit/b96ae61697f79c22c053dc174edfab4ff84a86c0)) | Removed hook for PermissionsBukkit
5.4 ([2017-08-31](https://github.com/AuthMe/AuthMeReloaded/commit/b96ae61697f79c22c053dc174edfab4ff84a86c0)) | Removed hook into CombatTagPlus
5.3 ([2017-04-14](https://github.com/AuthMe/AuthMeReloaded/commit/8ecdd1f4d3d325bebc64356f0d18d24ba6ac5fe8)) | API.java class has been removed; use the api.v3.AuthMeApi class instead.
5.3 ([2017-03-24](https://github.com/AuthMe/AuthMeReloaded/commit/2f90a45f4351d80c4b04d5ca9d07f3ebf2ed62d6)) | `removeSpeed` option no longer exists; speed is removed from unauthenticated players if `allowMovement` is `false`
5.3 ([2017-03-22](https://github.com/AuthMe/AuthMeReloaded/commit/7d4bfcd99d54f858974174e91fd53dfa89007a9f)) | Command `/email recovery <email> <code>` has been renamed to `/email code <code>`
5.3 ([2017-03-12](https://github.com/AuthMe/AuthMeReloaded/commit/8557621c02c13c9b172302f547ad0180d9fe64ac)) | `SaveQuitLocation: false` no longer restores the quit location for players (as the setting would suggest)
5.2 ([2017-01-07](https://github.com/AuthMe/AuthMeReloaded/commit/385f7d6b1d13cba58d7446cf6b7e9762fca88e09)) | In the messages file, `reg_email_msg` no longer exists. Update `reg_msg` with the proper arguments.
5.2 ([2016-11-13](https://github.com/AuthMe/AuthMeReloaded/commit/bb89a59a8a3db9be6a2c0a0f8eab5a22f1b10abb)) | To support old hashes, you now need to list the hashes in the setting `legacyHashes`
5.2 ([2016-09-04](https://github.com/AuthMe/AuthMeReloaded/commit/5efed1b697e03785bba5f96dbc3af69f82b0a28a)) | Dropped support for Java 7
5.2 ([2016-09-04](https://github.com/AuthMe/AuthMeReloaded/commit/7deb75ab856250ef84934d578960b4850a313ec8)) | Permissions: support for GroupManager (not via Vault) removed.
5.2 ([2016-08-11](https://github.com/AuthMe/AuthMeReloaded/commit/67d53d0c3c98282b645894a0e7eadaf8cbedcbc7)) | In messages_xx.yml files, `&n` is now the regular format code and `%nl%` is replaced to new line
5.2 ([2016-06-19](https://github.com/AuthMe/AuthMeReloaded/commit/e1d697d386a1cd94fd09a02654cd7d9eaf854cfe)) | Allowed nickname regex pattern now case-sensitive
5.2 ([2016-05-29](https://github.com/AuthMe/AuthMeReloaded/commit/52c0c7dd640217572d32587237abedb9cc35fca3)) | "Allow all commands if registration is optional" feature dropped
5.2 ([2016-05-03](https://github.com/AuthMe/AuthMeReloaded/commit/0ea95fb93c5b8408d6cb34c8de381dbce06060d5)) | Force spawn settings are grouped together (settings should migrate automatically)
5.2 ([2016-02-19](https://github.com/AuthMe/AuthMeReloaded/commit/715622826f1e67ec50c63fadab90ffdbef1c468f)) | Command /converter has been moved to /authme converter
5.2 ([2016-02-14](https://github.com/AuthMe/AuthMeReloaded/commit/b3734f40102466ef145e5361b6125ed96360ddef)) | Some permissions have been moved outside of `authme.player`. Please see the list below.
5.2 ([2016-02-12](https://github.com/Xephi/AuthMeReloaded/issues/512)) | `Settings.delayJoinLeaveMessages` has been split up in more granular configurations. Your config file will update automatically, search for options with "delay"
5.2 ([2015-12-28](https://github.com/AuthMe/AuthMeReloaded/commit/0688a8645a31e61f2055227e1bd63d2b5bb8859a)) | PlainText is automatically change to SHA256 HashAlgorithm
5.2 ([2015-12-26](https://github.com/AuthMe/AuthMeReloaded/commit/41e400e9dd9c6a5194bb739d022d81d004a4159d)) | Flatfile data source and converters _to_/_from_ flatfile no longer supported. Use Sqlite.
5.2 ([2015-12-23](https://github.com/AuthMe/AuthMeReloaded/commit/8bfb56f34e010a96107bd435b94ce7bd7fc527fd)) | Setting `settings.restrictions.enablePasswordVerifier` renamed to `enablePasswordConfirmation`
5.2 ([2015-12-22](https://github.com/AuthMe/AuthMeReloaded/commit/8f098933371767130b2a533ec9ad0f6075c2522b)) | email.html: Placeholders are like `<playername />`, not `<playername>` or `%playername%`. ([Template](https://github.com/AuthMe/AuthMeReloaded/blob/18dbcfde890ac2c756c3d3ff387007ae00733f52/src/main/resources/email.html))
5.1&nbsp;([2015‑12‑05](https://github.com/AuthMe/AuthMeReloaded/commit/f1c3eed0699e15640731c4cd06f5feb198ef6553)) | Changed permission nodes ([up-to-date list](https://github.com/AuthMe/AuthMeReloaded/blob/master/src/tools/docs/permission_nodes.md))
5.1 ([2015-12-04](https://github.com/AuthMe/AuthMeReloaded/commit/e781115d7cf66db57a436de8d21693aa05d50be3)) | Configurable text sent in email moved from config.yml to email.html
5.1 ([2015-11-27](https://github.com/AuthMe/AuthMeReloaded/commit/67244d5e7bf45b58323fdd9808afe5d245d67c66)) | Bug fix: Using /authme register no longer changes the password to all lower-case

---

### Addendum

##### Permissions change 2016-02-14
A few permissions were moved outside of the `authme.player` group. The reason was that assigning `authme.player.*` to players also gave them VIP status (`authme.player.vip`), for instance, which was undesired.

Old permission -> new permission
```
authme.player.allow2accounts      -> authme.allowmultipleaccounts
authme.player.bypassantibot       -> authme.bypassantibot
authme.player.bypassforcesurvival -> authme.bypassforcesurvival
authme.player.seeotheraccounts    -> authme.admin.seeotheraccounts
authme.player.vip                 -> authme.vip
```