		minikube 

minikube start 
kubectl create deployment mynginx --image=nginx   // create the application 
kubeclt get deployments // veiw the application
kubeclt expose deployment mynginx --type=NodePort --port=80 --target-port=80 // run the application on port 80
kubectl scale deployment mynginx --replicase=4 // creating the copies 
kubeclt get deployments // veiwing the application copies 
kubeclt get pods // veiwing the pods 
kubeclt port-forward svc/mynginx 8081:80 // forwading the taffic from one port to another 

minikube dashboard  // in anouther cmd 

kubectl delete deployment mynginx
kubeclt delete service mynginx
minikube stop 

-------------------------------------------------------------------------
                  running the mul container
create a floder ->docker-compas.yaml
->https://gist.github.com/bradtraversy/faa8de544c62eef3f31de406982f1d42
docker-compose up -d
docker ps
docker-compose stop
docker ps
docker-compose start 

--------------------------------------------------------------------

		nagios 


docker pull jasonrivers/nagios:latest
docker run --name nagiosdemo -p 8888:80 jasonrivers/nagios:latest
localhost 8888-> host -> localhost 

open another cmd admin
docker ps 
docker stop nagiodemo
docker rm nagiodemo
docker images 
docker rmi jasonrivers/nagios 


-----------------------------------------------------------------
		maven java 

file -> new ->other ->maven project -> next -> org.apache.maven 
-> quickstart 1.4 -> next -> com.app.demo(group id) ->nameof project(artificat id) ->finish 

run as -> maven clean -> run as -> maven install ->run as -> maven test 
->run as ->maven build (goals : clean install test ),apply and run 
-> run as -> java application 

new repo -> add. gitignore -> maven -> create repo -> code (copy the url )
open git bush -> git clone url
cd folder 
eclipse workspace ->go to the project -> copy the the files 
-> go to the clone project and past -> git add . 
-> git commit -m "sample maven java"
-> git push 

------------------------------------------------------------------------
		maven web

file -> new ->other ->maven project -> next -> org.apache.maven -> webapp 1.4 -> next 
-> com.app.demo(group id) ->name of project(artificat id) ->finish ->go to pomxml 
-> <dependency>
    <groupId>javax.servlet</groupId>
    <artifactId>servlet-api</artifactId>
    <version>2.5</version>
    <scope>provided</scope>
</dependency>

run as -> maven clean -> run as -> maven install ->run as -> maven test 
->run as ->maven build (goals : clean install test ),apply and run -> run as 
-> run  on server ->tomcat -> finish 

new repo -> add. gitignore -> maven -> create repo -> go back to eplic and click right 
-> show in tereminal -> git init ->ls -> git add . ->git commit -m "sample maven web" 
-> git remote add origin url(code) -> git push -u origin master 



