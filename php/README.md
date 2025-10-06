# Setup for php development in a linux environment

- `sudo add-apt-repository ppa:ondrej/php`
- `sudo apt update && sudo apt upgrade -y`
- `sudo apt install -y php8.4-fpm php8.4-mbstring php8.4-curl php8.4-bz2 php8.4-zip php8.4-xml php8.4-gd php8.4-mysql php8.4-pgsql php8.4-intl php8.4-sqlite3 php8.4-soap php8.4-bcmath php8.4-memcached php8.4-redis php8.4-xmlrpc php8.4-imagick php-pcov`
- run the `composer-installer.sh`
- `composer global require laravel/installer`

## Additional

- <https://github.com/krakjoe/pcov>
