# Deploy IHM TUSO App

* Login to your portainer
* Click Primary

![image](https://user-images.githubusercontent.com/92359442/200754629-d30cb74b-ae0a-4af8-be7d-354c1c4a7d25.png)

* Create new Stack
* `Stacks` > `Add Stacks` > `ihm-tuso`
* Add this YML

```
version: '3.7' 
 
services: 
  sqlserverdb: 
    image: mcr.microsoft.com/mssql/server:2019-latest 
    restart: always 
    environment: 
      - SA_PASSWORD=Excel-ASP@2022
      - ACCEPT_EULA=Y 
    ports: 
      - "1433:1433"
    networks:
      - ihm-tuso-network
    volumes:
      - tuso_data:/var/opt/mssql   
  
  tuso-api:
    image: excelazmin/tuso-server:${TUSO_API_VERSION?Variable TUSO_API_VERSION not set}
    depends_on:
      - sqlserverdb
    environment:
      - DB_SERVER=sqlserverdb
      - DB_PORT=1433
      - DB_USER=sa
      - PASSWORD=Excel-ASP@2022
      - DATABASE_NAME=TUSO
    deploy:
      restart_policy:
        condition: on-failure
      labels:
          - "traefik.docker.network=traefik-public"
          - "traefik.enable=true"
          - "traefik.constraint-label=traefik-public"
          - "traefik.http.routers.tusoapi.rule=Host(`${API?Variable API not set}`)"
          - "traefik.http.routers.tusoapi.entrypoints=http"
          - "traefik.http.routers.tusoapi.middlewares=https-redirect"
          - "traefik.http.routers.tusoapi-https.rule=Host(`${API?Variable API not set}`)"
          - "traefik.http.routers.tusoapi-https.entrypoints=https"
          - "traefik.http.routers.tusoapi-https.tls=true"
          - "traefik.http.routers.tusoapi-https.tls.certresolver=le"
          - "traefik.http.services.tusoapi.loadbalancer.server.port=80"   
    networks:
      - traefik-public  
      - ihm-tuso-network 
  
  tuso-web:
    image: excelazmin/tuso-web:${TUSO_WEB_VERSION?Variable TUSO_WEB_VERSION not set}
    depends_on:
      - tuso-api
    environment:
        - REACT_APP_API_URL=https://azmin-tusoapi.arcapps.org  
    deploy:
      restart_policy:
        condition: on-failure
      labels:
          - "traefik.docker.network=traefik-public"
          - "traefik.enable=true"
          - "traefik.constraint-label=traefik-public"
          - "traefik.http.routers.tusoweb.rule=Host(`${SITE?Variable SITE not set}`)"
          - "traefik.http.routers.tusoweb.entrypoints=http"
          - "traefik.http.routers.tusoweb.middlewares=https-redirect"
          - "traefik.http.routers.tusoweb-https.rule=Host(`${SITE?Variable SITE not set}`)"
          - "traefik.http.routers.tusoweb-https.entrypoints=https"
          - "traefik.http.routers.tusoweb-https.tls=true"
          - "traefik.http.routers.tusoweb-https.tls.certresolver=le"
          - "traefik.http.services.tusoweb.loadbalancer.server.port=80"
    networks:
      - traefik-public   
      - ihm-tuso-network   

networks:
  traefik-public:
    external: true
  ihm-tuso-network:
    attachable: true         
      
volumes:
  tuso_data:  
```


![image](https://user-images.githubusercontent.com/92359442/200757802-f3bbdbb2-ed25-422a-a5d0-c0a8e492d49b.png)

# Add an Environment Variables 

* `SITE` : `tuso.example.com`
* `API` :  `tusoapi.example.com`
* `TUSO_WEB_VERSION` : `v1.0.0`
* `TUSO_API_VERSION` : `v1.0.0`

![image](https://user-images.githubusercontent.com/92359442/200758217-d8c89e12-ad43-42f8-9f0b-8356b7825546.png)

# Actions

* `Deploy the stack`

![image](https://user-images.githubusercontent.com/92359442/200759018-51efe2be-af62-4976-9437-315d3741d3bf.png)

* Wait a few minutes to run all the services properly

# Wow! Congratulations!! you have done everything successfully.

* Browse your application `tuso.example.com`


![image](https://user-images.githubusercontent.com/92359442/200759612-224dc384-0a59-477c-8924-bf7ef409a811.png)


**Go To:** [Next Page](https://github.com/excel-azmin/IHM-TUSO-PRODUCTION-SETUP/wiki/Restore-Database) to Restore Database
