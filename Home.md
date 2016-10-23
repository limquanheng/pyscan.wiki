Welcome to the pyscan wiki!

![1](https://cloud.githubusercontent.com/assets/5868501/19626839/7d2388d4-996c-11e6-82d4-39e0171ec0bf.png)

Simple menu for function selection. Place any .log files to be read in the same folder as time.py, and results will be generated in the same directory.

For speed, IP country matching feature will require ./data/ GeoLite2City.mmdb, and will revert to ip-api.com if address is not listed.

Regex detection patterns are combined in ./data/default_filter_fixed.xml and will require that file. Regexes from the PHPIDS project was used (https://dev.itratos.de/projects/php-ids), along with my own additions.

This product includes GeoLite2 data created by MaxMind, available from http://www.maxmind.com.