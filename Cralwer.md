- [To run the server as a daemon run:](http://luigi.readthedocs.io/en/stable/central_scheduler.html)
  ```shell
  LUIGI_CONFIG_PATH={LUIGI_CONFIG_PATH} luigid --background
  ```
  For better understanding of `LUIGI_CONFIG_PATH`, you can refer [Luigi configuration](http://luigi.readthedocs.io/en/stable/configuration.html#configuration)

- Then you can monitor tasks from your browser by `http://localhost:8082` (Firefox does not work :(

- Send the crawler task by `PYTHONPATH=. luigi --module tasks.crawl AgentCrawlTask` under `{PROJECT_ROOT}/apple/app`

- Currently `jsonl` files are stored in `{PROJECT_ROOT}/apple/app/data` folder.

- You can setup `crontab` to run it periodically.