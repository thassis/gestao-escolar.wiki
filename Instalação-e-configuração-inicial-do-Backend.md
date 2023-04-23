Você pode iniciar instalando os pacotes iniciais dentro de um ambiente de sua preferência (virtualenv, conda, etc)\
Pacotes necessários:
- **Django**, the package for the framework.
- **Django Rest Framework (DRF)**, the framework for Django to build rest APIs.
- **Django Cors Headers**, a Django app to add CORS headers to the application.
- **Psycopg2**, PostgreSQL Database adapter for python.

Para instalar através do pip, faça:
- `pip install django djangorestframework django-cors-headers psycopg2-binary`

Para instalar através do conda, faça:
- `conda install django djangorestframework django-cors-headers psycopg2-binary`

Observe que as versões atuais sendo usadas são:
- Python == 3.11.*
- Django == 4.2.*
- Django Rest Framework (DRF) == 3.14.*
- Django Cors Headers == 3.14.*
- Psycopg2 == 2.9.3

Referências:
- [Dockerize a Django, React, and Postgres application with docker and docker-compose | by Anjal Bam](https://dev.to/anjalbam/dockerize-a-django-react-and-postgres-application-with-docker-and-docker-compose-by-anjal-bam-e0a)
  - [Github repo](https://github.com/AnjalBam/django-react-postgres-docker)