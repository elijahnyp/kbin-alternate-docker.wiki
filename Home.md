This is an alternate kbin docker setup developed to support scalability and running in kubernetes.  

Basic Usage docker compose:
1. clone repo
2. customized variables in docker-compose.yml
3. run with `docker compose up -d`

Basic Usage helm:
1. clone repo
2. copy values.yaml and customize
3. `helm install kbin .\Chart\kbin\ --namespace <some namespace> -f <values.yaml>`


