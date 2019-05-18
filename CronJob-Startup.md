To have videos fetch trending & recent videos, add this line to the Cron entry on your server:

`* * * * * cd /path-to-your-project && php artisan schedule:run >> /dev/null 2>&1`

Laravel Forge will be able to help with managing these Cron entries.