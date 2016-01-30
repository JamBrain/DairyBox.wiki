Here are a list of known issues with the DairyBox VM.

These issues are given that it doesn't run the same software as the server.

## *VM:* Apache 2.x (*Server:* OpenLiteSpeed 1.4.x)
- `.htaccess` files have no effect on main server

## *VM:* MySQL 5.5 (*Server:* MariaDB 10.1.x)
- `DATETIME DEFAULT CURRENT_TIMESTAMP` was added in MySQL 5.6.5

**NOTE:** This will be updated. Other issues came up during Ludum Dare 34 that required MariaDB. Fortunately, installing MariaDB only required uninstalling MySQL and installing MariaDB. At this time the changes have not been applied to the Vagrant setup script.

## *VM:* PHP 5.6 (*Server:* PHP 7.0.x)
- Missing Features: http://php.net/manual/en/migration70.new-features.php
  - Additional Type Declarations (int, float, string, bool)
  - Return Type Declarations (all)
  - Null coalesce operator `$_GET['user'] ?? 'nobody'`
  - intdiv

## *VM:* Ubuntu 14.04 (*Server:* Ubuntu 14.04.x)
- Using same version. No known issues.