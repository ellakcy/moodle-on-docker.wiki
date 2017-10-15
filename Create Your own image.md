# Create your own moodle image

The best way to have custom functionality is to extend one of the images we provide. You can do it via:

```dockerfile
FROM ellakcy/moodle:^tag^
```

To your Dockerfile as seen [there]().

## Which image to choose?

If you need to have custom batabase support then choose either `ellakcy/moodle:apache_base` or `ellakcy/moodle:alpine_fpm_base` that have a basic moodle installation WITHOUT database support where you can procide your own. In that case you may need to put and your own `entrypoint.sh` file in order to have ping support into it.

If you want specific database support eg mysql/postgresql then you can choose one of theese:


How php executed | MYSQL/MariaDB | postgresql
--- | --- | ---
**apache** | `ellakcy/moodle:mysql_maria_apache` | `ellakcy/moodle:postgresql_apache`
**fpm** | `ellakcy/moodle:mysql_maria_fpm_alpine` | `ellakcy/moodle:postgresql_fpm_alpine`

## Differences between apache based image and fpm based ones

Furthermore the images tagged as `apline_fpm_*` are based on alpine gnu/linux images providing small image size where as the `apache_*` ones are based over debian and provide relatively bigger image size.
