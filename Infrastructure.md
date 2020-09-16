Here are Zoltar's major underlying components:

# Sites
The zoltar "ecosystem" has these sites:

- [zoltar app](https://www.zoltardata.com/)
- [user documentation](https://docs.zoltardata.com/)
- [zoltar source code](https://github.com/reichlab/forecast-repository)
- [zoltpy source](https://github.com/reichlab/zoltpy)
- [zoltr source](https://github.com/reichlab/zoltr), [zoltr pkgdown site](http://reichlab.io/zoltr/)
- [user mailing list group](https://groups.io/g/zoltardata/topics)


# Software
- Language: The app is written in Python, currently [3.6](https://docs.python.org/release/3.6.12/whatsnew/changelog.html#changelog).
- Web app: Zoltar runs on [Django](https://docs.djangoproject.com/en/2.2/).
- Data storage: We use Django's ORM to represent all project-oriented information (users, projects, models, forecasts, etc.) We also use it to store the forecast data itself, along with the corresponding scores.
- REST API: We use [Django REST framework](https://www.django-rest-framework.org/).
- Asynchronous message queue: We use [RQ (Redis Queue)](https://github.com/rq/rq), which is backed by [Redis](https://redis.io/). [This doc page](https://docs.zoltardata.com/jobs/) describes the user-facing representation of asynchronous jobs.
- Libraries: As listed in the [Pipfile](https://github.com/reichlab/forecast-repository/blob/master/Pipfile).


# Zoltar user libraries
We've written two libraries to simplify using the API: [zoltpy](https://github.com/reichlab/zoltpy/) (Python) and [zoltr](https://github.com/reichlab/zoltr) (R).


# Hosting
We are hosting web app all components on [Heroku](https://www.heroku.com/), including:
- Production app Heroku [dashboard](https://dashboard.heroku.com/apps/reichlab-forecast-repository). 
- Staging app Heroku [dashboard](https://dashboard.heroku.com/apps/rl-zoltar-staging).
- SQL database: Heroku Postgres: Plan: [Standard-2](https://devcenter.heroku.com/articles/heroku-postgres-plans#standard-tier) ([dashboard](https://data.heroku.com/datastores/b1733680-09b7-49d7-b090-2f5607f91e21)). 
- Redis database: Redis Cloud. Plan: [Redis Cloud 100MB](https://elements.heroku.com/addons/rediscloud). ([dashboard](https://app.redislabs.com/#/bdb/tabs/conf/9521090)).
- Scheduler: [Heroku Scheduler](https://devcenter.heroku.com/articles/scheduler). ([dashboard](https://dashboard.heroku.com/apps/reichlab-forecast-repository/scheduler)).
- Logging: Papertrail. Plan: [Ludvig](https://elements.heroku.com/addons/papertrail). ([dashboard](https://my.papertrailapp.com/systems/reichlab-forecast-repository/events)).
- Dynos: From the [Procfile](https://github.com/reichlab/forecast-repository/blob/master/Procfile) ([Procfile](https://devcenter.heroku.com/articles/procfile) docs): One Web dyno (Hobby) running [Gunicorn](https://gunicorn.org/) and seven worker [dynos](https://www.heroku.com/dynos) (Hobby) running rq. Currently the workers are always on, i.e., they are not dynamically spun up as needed (a post-consulting todo). The issue for it: [Research adding Heroku dyno auto-scaling #256](https://github.com/reichlab/forecast-repository/issues/256). ([dashboard](https://dashboard.heroku.com/apps/reichlab-forecast-repository/resources)).


# Documentation generation
Here are the auto-built documentation sites:


## Zoltar developer wiki
- Language: Markdown
- Static site generator: [GitHub wiki](https://guides.github.com/features/wikis/).
- Source: [https://github.com/reichlab/forecast-repository.wiki.git](https://github.com/reichlab/forecast-repository.wiki.git).
- Served at: [https://github.com/reichlab/forecast-repository/wiki](https://github.com/reichlab/forecast-repository/wiki).
- Build: Triggered by commit.


## Zoltar user documentation
- Language: Markdown
- Source: [https://github.com/reichlab/docs.zoltardata](https://github.com/reichlab/docs.zoltardata).
- Static site generator: [MkDocs](https://www.mkdocs.org/).
- Served at: [https://docs.zoltardata.com/](https://docs.zoltardata.com/) (and [http://reichlab.io/docs.zoltardata/](http://reichlab.io/docs.zoltardata/)).
- Build:
    - [http://reichlab.io/docs.zoltardata/](http://reichlab.io/docs.zoltardata/): Triggered by commit via via [GitHub Pages](https://pages.github.com/).
    - [https://docs.zoltardata.com/](https://docs.zoltardata.com/): Currently triggered _manually_ via [gh-deploy.sh](https://github.com/reichlab/docs.zoltardata/blob/master/gh-deploy.sh). See the [docs.zoltardata readme.md](https://github.com/reichlab/docs.zoltardata/blob/master/readme.md) for details.
- Domain configuration: See [[CustomDomain]] for details (Heroku, Namecheap, and DNSimple).


## zoltr user documentation
- Language: Rmd
- Static site generator: [pkgdown](https://pkgdown.r-lib.org/).
- Source: Generated from [README.md](https://github.com/reichlab/zoltr/blob/master/README.md), [https://github.com/reichlab/zoltr/tree/master/vignettes](https://github.com/reichlab/zoltr/tree/master/vignettes), and R comments in [https://github.com/reichlab/zoltr/tree/master/R](https://github.com/reichlab/zoltr/tree/master/R).
- Served at: [zoltr pkgdown site](http://reichlab.io/zoltr/).
- Build: Triggered by commit via via [GitHub Pages](https://pages.github.com/). See [zoltr.R](https://github.com/reichlab/zoltr/blob/master/R/zoltr.R) for a reminder of the build steps, e.g., `pkgdown::build_site()`.


## zoltpy user documentation
TBD, say via a [Jupyter Notebook](https://jupyter.org/).
