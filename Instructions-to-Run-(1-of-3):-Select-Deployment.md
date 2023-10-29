# Instructions to Run (1 of 3)

## Prepare Environment Variables

### Select Deployment

Before you can deploy the application, you must first set your environment variables. This includes Google Oauth, deepgram, and OpenAI API keys. You can use the environment variables as a list of required steps for setting up the project.

### Local Deployment

For deploying the application locally, the following environment variables are required:


------- [local.env] --------

DEPLOYMENT=local  
DJANGO_SETTINGS_MODULE=ai4collab.settings  
DEEPGRAM_API_KEY=\<add here\>  
MIDDLESIGHT_API_KEY=\<add here\> or OPENAI_API_KEY=\<add here\>  
GOOGLE_CLIENT_ID=\<add here\>  
GOOGLE_SECRET_KEY=\<add here\>  

### Deployment Deployment

For deploying the application to a development environment, the following environment variables are required:


------- [development.env] --------

DEPLOYMENT=development  
DJANGO_SETTINGS_MODULE=ai4collab.settings  
SECRET_KEY=\<add here\>  
PSQL_DATABASE_URL=\<add here\>  
ALLOWED_HOSTS=\<add here\>  
DEEPGRAM_API_KEY=\<add here\>  
MIDDLESIGHT_API_KEY=\<add here\> or OPENAI_API_KEY=\<add here\>  
GOOGLE_CLIENT_ID=\<add here\>  
GOOGLE_SECRET_KEY=\<add here\>  


### Production Deployment

Finally, deploying the application to a production environment reqires the following environment variables:


------- [production.env] --------

DEPLOYMENT=production  
DJANGO_SETTINGS_MODULE=ai4collab.settings  
SECRET_KEY=\<add here\>  
PSQL_DATABASE_URL=\<add here\>  
ALLOWED_HOSTS=\<add here\>  
DEEPGRAM_API_KEY=\<add here\>  
MIDDLESIGHT_API_KEY=\<add here\> or OPENAI_API_KEY=\<add here\>  
GOOGLE_CLIENT_ID=\<add here\>  
GOOGLE_SECRET_KEY=\<add here\>  