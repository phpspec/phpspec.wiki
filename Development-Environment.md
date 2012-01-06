Development Environment
=======================

Requirements
============

- PHP 5.3 or greater
- Apache Ant (optional)

Workflow
========
PHPSpec runs it's own tests.

    phpspec ./spec

If you have PHPSpec installed using PEAR, you will face the problem of PHP including the PHPSpec classes twice, or only loading the PHPSpec files installed using PEAR.

For this reason currently the development is done with no PEAR installation of the library, and putting the PHPSpec bin file and library in the system environment and PHP include path manually. The following instructions will work on Ubuntu.

    sudo rm /usr/bin/phpspec
    sudo rm -rf /usr/share/php/PHPSpec/
    sudo ln -s /path/to/dev/phpspec/scripts/phpspec.php /usr/bin/phpspec
    sudo ln -s /path/to/dev/phpspec/src/PHPSpec /usr/share/php/PHPSpec