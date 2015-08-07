# Running the extractor

The extractor is written in PHP and uses composer to .

## Installation

### Install PHP

Gets a version of PHP 5.3.3 of higher from http://www.php.net/downloads.php (for Windows, this works with a x86 NTS version ; do not forget the get a VRC redist).

Ensure the directory where you installed it in the PATH variable.

### Install dependencies

    cd extractor
    php ./composer.phar install

## Usage

    php extractor.php

This should update the database fill.

The extractor builds a cache of the page, so the first run should a bit long but any subsequent run should be faster. In the event the page are outdated, remove the cache/ directory.