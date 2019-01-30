
***
DEPRECATED/ARCHIVE: page superceded by RELEASING.md in the repo itself
***



Step to release:
* update the code:
  * ```$VERSION```
  * update the VERSION section of the POD doc
* update the CHANGELOG.md file
* update the check_pgactivity.spec file
  * ```%global _tag```
  * ```Version:```
  * ```%changelog```
* update the README.rst file
  * ```cat check_pgactivity | pod2rst | sed -r 's/\s*$//' > README.rst```
* build RPM file
  * ```git pull```
  * ```spectool -R -g check_pgactivity.spec```
  * ```rpmbuild -ba check_pgactivity.spec```
* edit the release page on github
  * https://github.com/OPMDG/check_pgactivity/releases