how to create .gitkeep file in empty folder so git can commit them

open git bash in the folder and following command

touch .gitkeep

Stop and Start docker images
docker compose down -v && docker compose up -d

curl -s -d client_id=trade-ui -d grant_type=password -d username=analyst1 -d password=analyst123 \
  http://localhost:8180/realms/trade/protocol/openid-connect/token | jq -r .access_token
  
Access Token
  
<ACCESS_TOKEN>
  
  
once docker is running, start the service
mvn -pl services/alert-case-service spring-boot:run  

Health check URL
localhost:8081/actuator/health

How to validate pom.xml
mvn -q validate

From root dicrectory (D:\trade-surveillance\trade-surveillance) run following command
docker build -f services/alert-case-service/Dockerfile -t alert-case-service .

How to run docker image
docker run -p 8080:8080 alert-case-service
