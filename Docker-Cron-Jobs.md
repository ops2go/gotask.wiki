Purpose
The purpose of this post is to help developers/sysadmins to run their programmed tasks very easily using docker. These are some examples that could be useful:

Backup databases creating dumps weekly, every x days or even every x hours.
Run database/OS maintenance tasks periodically.
Retrieving data from a 3rd party making API calls periodically.
Keeping distributed content synced using Rsync.. and many more.
Before you begin
In this tutorial will learn how to run tasks periodically on a Docker Alpine container. A Linux/Mac OS/Windows machine with Docker installed is required to follow this tutorial.

Execute cron tasks hourly
By default crond installation on Alpine Linux contains the following folders:

$ docker run -it alpine ls /etc/periodic
>
15min    daily    hourly   monthly  weekly
Where you can choose when to run a task placing scripts on each folder.

Following previous conventions, you can use the following docker-compose example to run tasks placed in your cron_tasks_folder folder hourly:
```
version: '2'

services:
  cron:
    image: alpine:3.6
    command: crond -f -l 8
    volumes:
      - ./cron_tasks_folder:/etc/periodic/hourly/:ro
```
Scripts inside of cron_tasks_folder have to be without extension and with +x permissions.

Finally:
```
docker-compose build
docker-compose run -d
```
 