# Deployment

|                             Staging                              | Production |
| :--------------------------------------------------------------: | :--------: |
| [http://vtuberland.commude.biz/](http://vtuberland.commude.biz/) |   -soon-   |

## Staging Server Specifications

> Deployed in AWS EC2 - with AWS CodeDeploy & CodePipeline

| Requirements | Versions |
| :----------: | :------: |
|   LARAVEL    |   7.x    |
|     PHP      |  ^7.2.5  |
|    MYSQL     |   ^8.0   |
|    UBUNTU    |  18.04   |

## Production Server Specifications

> Deployed in -soon-

| Requirements | Versions |
| :----------: | :------: |
|   LARAVEL    |   7.x    |
|     PHP      |  ^7.2.5  |
|    MYSQL     |   ^8.0   |

## Troubleshooting

1. If AWS CodePipeline takes too long to complete (max. 5 mins)
   1. Terminate / Cancel the current active deployment from CodeDeploy.
   2. Open SSH, go to `/var/www/app`.
   3. Execute `php artisan up` to make the server live.
   4. *RETRY* the latest cancelled / terminated deployment.