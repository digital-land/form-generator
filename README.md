# Forms Generator

This project is a prototype to demonstrate an example implementation of the [planning application data specification](https://github.com/digital-land/planning-application-data-specification). 

This project demonstrates-

1. A transform from the [schema specification files](https://github.com/digital-land/planning-application-data-specification/tree/main/specification) written in YML to Python classes. This step makes the other parts of the project easier to understand as Python is more widely understood by developers and tooling.  
1. How changes to the specification can be incorporated into the software. In many cases this is analogous to a compilation step so is without further software development.
1. A [Flask](https://flask.palletsprojects.com/en/stable/) app to build HTML forms (using [WTForms](https://wtforms.readthedocs.io/en/3.2.x/)).
1. A PDF generator - To demonstrate how paper based forms could be built.
1. A payload validator - to determine if a JSON document conforms with the specification


The forms produced have not had input from a content designer and the validator hasn't been through quality assurance.

This project is hosted publically at [https://form-generator.prototype.development.planning.data.gov.uk/](https://form-generator.prototype.development.planning.data.gov.uk/).


## Running Locally

Install Python packages and a Python virtual environment. Stay in this pipenv shell for the steps below.

```shell
cp env_example .env
pipenv shell
pipenv install --dev
```


Check it works by running the unittests-

```shell
python -m unittest discover
```

To run the [Builder](builder), web app or PDF generator, start by creating a local settings file. The `ln -s` symlink makes your settings file easily available as the default when running code locally-

```shell
cd settings
cp local_config_template.py local_config_YOURNAME.py
ln -s local_config_YOURNAME.py local_config.py
```

Update the parameters in `local_config_YOURNAME.py`. This only parameter likely to need an update is `PLANNING_APPLICATION_DATA_SPECIFICATION_REPO` and this is only needed if you are using the builder to update the Python classes derived from the specification.


To run the web app-

```shell
python web_viewer/app.py
```

Point a web browser at [http://127.0.0.1:2121](http://127.0.0.1:2121) and you should see a list of 'Planning application types'.


## Overview

The [builder](builder/README.md) package creates a simplified pythonic representation of the [planning application data schema](https://github.com/digital-land/planning-application-data-specification). The pythonic representation is a Python module of base schema classes which are intended to be intuative and simple. These classes are ready to be extended or used just like any other Python code in other parts of this project.

The [web app](web_client) is a Flask app for navigating planning applications. HTML forms are auto-built on demand from the *base schema classes* created by *builder*.

[PDFs](pdf_builder) are also built with the *base schema classes*. The web app has a link alongside each application type which dynamically builds a PDF.

The [technical overview](technical_overview.md) goes into greater depth.


## Deployment

A Dockerfile builds the web_viewer into deployable container.

The web_viewer uses the [schema/planning_application_specification.py](schema/planning_application_specification.py) included in this repo (i.e. it doesn't build from the external [schema specification github repo](https://github.com/digital-land/planning-application-data-specification/tree/main/specification).

The web_viewer does include dynamic building of PDFs. 

Build and run locally-

```shell
docker build -t forms-generator .
docker run -p 2121:2121 forms-generator
```

### Prototype deployment to Heroku


* Heroku doesn't use container build but Dockerfile has still been kept in place.
* lock file needed by Heroku needs to be kept up to date to avoid missing security patches.
* multiple ways to run gunicorn have been left in place. This needs streamling.
* .python-version is Heroku thing and there isn't a mechanism to keep this in sync with Pipenv



## Licence

The software in this project is open source and covered by the [LICENSE](LICENSE) file.

Individual datasets copied into this repository may have specific copyright and licensing, otherwise all content and data in this repository is [© Crown copyright](http://www.nationalarchives.gov.uk/information-management/re-using-public-sector-information/copyright-and-re-use/crown-copyright/) and available under the terms of the [Open Government 3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/) licence.


### Heroku

The app is also deployable to Heroku using the Python buildpack-

- `Procfile` runs gunicorn against `web_viewer/wsgi.py`, bound to Heroku's `$PORT`.
- `settings/container_config.py` is the default config, shared with the Docker build (override with the `FLASK_CONFIG` config var). Set a `SECRET_KEY` config var.
- `bin/post_compile` downloads the [planning application data specification](https://github.com/digital-land/planning-application-data-specification) at build time so its example payloads are available.
- Dependencies are installed from `Pipfile.lock` and the Python version is set by `.python-version`. Run `pipenv lock` after changing the `Pipfile`.
