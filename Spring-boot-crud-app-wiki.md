# Jenkins

### Creating Jenkins pipeline:

1. Create a t2.medium Ec2 instance; 
    1. [https://www.jenkins.io/doc/tutorials/tutorial-for-installing-jenkins-on-AWS/#creating-a-security-group](https://www.jenkins.io/doc/tutorials/tutorial-for-installing-jenkins-on-AWS/#creating-a-security-group)
    2. Add a custom inbound rule for 8080 as mentioned above
2. Associate a Elastic Ip to it
3. Installing and configuring Jenkins:
    1. Install Java:
        
        ```bash
        sudo apt update
        sudo apt install openjdk-17-jre
        java -version
        ```
        
    2. Install Jenkins:
        1. [https://www.jenkins.io/doc/book/installing/linux/](https://www.jenkins.io/doc/book/installing/linux/)
        
        ```bash
        sudo wget -O /usr/share/keyrings/jenkins-keyring.asc \
          https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
        echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc]" \
          https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
          /etc/apt/sources.list.d/jenkins.list > /dev/null
        sudo apt-get update
        sudo apt-get install jenkins
        ```
        
    3. Checking the installation and enabling Jenkins on boot:
        1. 
        
        ```bash
        sudo systemctl enable jenkins
        sudo systemctl start jenkins
        sudo systemctl status jenkins
        ```
        
    4. Jenkins is available at
        1. `http://<your_server_public_DNS>:8080` 
    5. Installing Rancher CLI on jenkins node:
        1. [https://ranchermanager.docs.rancher.com/reference-guides/cli-with-rancher/rancher-cli](https://ranchermanager.docs.rancher.com/reference-guides/cli-with-rancher/rancher-cli)
        2. Commands:
            1. 
            
            ```bash
            wget https://github.com/rancher/cli/releases/download/v2.8.3/rancher-linux-amd64-v2.8.3.tar.gz
            tar -xzvf rancher-linux-amd64-v2.8.3.tar.gz
            cd rancher-v2.8.3/
            chmod +x rancher
            sudo mv rancher /usr/local/bin/
            ```
            
        3. Verifying the installation:
            1. `rancher --version`
    6. Generate the API key and bearer token for the rancher cli

### Set Up GitHub Webhook for Jenkins:

To have Jenkins automatically build when you push to GitHub:

1. Go to **Settings** > **Webhooks** in your GitHub repository you want to run the pipeline for.
2. Click **Add webhook**.
3. For **Payload URL**, use **`http://<JENKINS_URL>/github-webhook/`** (replace **`<JENKINS_URL>`** with your actual Jenkins server's URL).
4. Select **application/json** for the content type.
5. Choose **Just the push event**.
6. Check **Active** and create the webhook.

### Jenkins pipeline Setup

- Create a job
- Select `free style project`
- Give a description
- choose github project
- add the github url 
- choose git as SCM
- add repo url
- choose credentials which are already stored in Jenkins Credentials
- make branch to blank so that it will take the default as main.
- choose github hook trigger.
- then add the docker build job as a shell script
    
    ```bash
    export DB_PASSWORD=$db_password
    mvn clean package
    echo "completed mvn build"
    docker build -t spring_crud_app:latest .
    echo "completed docker build"
    docker login -u $docker_usr -p $docker_pat
    docker tag spring_crud_app:latest uddeepyalamanchili/spring_crud_app:latest
    docker push uddeepyalamanchili/spring_crud_app:latest
    docker image rm uddeepyalamanchili/spring_crud_app:latest
    ```
    
    1. **Export Environment Variable**: The first line exports **`DB_PASSWORD`** as an environment variable that holds the database password, which is be used by the application.
    2. **Maven Build**: The **`mvn clean package`** command cleans the previous build artifacts and compiles the Java project, packaging it into an executable form (like a **`.jar`**).
    3. **Docker Image Build**: The **`docker build`** command creates a Docker image named **`spring_crud_app:latest`** using the Dockerfile in the current directory.
    4. **Docker Hub Login and Image Push**: The script logs into Docker Hub with the specified username and password, tags the built image with a specific repository name, and pushes it to Docker Hub.
    5. **Cleanup**: The final command removes the tagged Docker image from the local machine to free up space after it's been pushed to the repository.

• then next job is to deploy on kubernetes

```bash
rancher login <RANCHER_URL> --token $rancher_tok --skip-verify --context <CONTEXT>
num_pods=$(rancher kubectl get pods --no-headers -o custom-columns=":metadata.name" | wc -l)
echo $num_pods
if [[ $num_pods -gt 0 ]]
then
rancher kubectl delete ingress surveyformingress
rancher kubectl delete deployment surveyformapi
rancher kubectl delete svc surveyformclusterip
fi
rancher kubectl apply -f deployment.yaml
rancher kubectl apply -f clusterip.yaml
rancher kubectl apply -f myingress.yaml
```

• this script will connect to our cluster via rancher, remove the old deployment if exists and deploy with the updated yaml files

# Springboot:

### **Development and Deployment of a Spring Boot Application**

### **Project Initialization and Configuration**

1. **Spring Boot Starter Generation**:
    - Utilize the Spring Initializer available at [https://start.spring.io/](https://start.spring.io/) to create the base structure of the Spring Boot application. This platform facilitates specifying project metadata and adding necessary dependencies, such as database drivers for connectivity.
    - Ensure to include dependencies for the chosen database and JDBC to integrate database operations within the application.
2. **Project Setup in Eclipse IDE**:
    - Download and open the generated project file in Eclipse, treating it as a Maven project. This involves importing the project and resolving any dependencies identified by Maven.
    - Explore Spring Boot basics and setup guides available at [https://spring.io/guides/gs/spring-boot](https://spring.io/guides/gs/spring-boot) and [https://spring.io/guides/gs/rest-service](https://spring.io/guides/gs/rest-service) for RESTful web service implementation.

### **Development of RESTful Services and Data Access**

1. **RESTful API Development**:
    - Follow the guide at [https://spring.io/guides/gs/accessing-data-mysql](https://spring.io/guides/gs/accessing-data-mysql) to create data-accessible RESTful services.
    - Reference the Jakarta Persistence API documentation at [https://jakarta.ee/specifications/persistence/2.2/apidocs/javax/persistence/package-summary](https://jakarta.ee/specifications/persistence/2.2/apidocs/javax/persistence/package-summary) to understand entity and persistence management.
2. **Spring Boot Application Structure**:
    
- Develop the application across several layers, namely Model, Repository, Service, Controller, and Exception Handling:
    - **Model**: Define entity models that reflect database structures.
    - **Repository**: Use Spring Data JPA to abstract database interactions.
    - **Service and Implementation**: Create services to handle business logic.
    - **Controller**: Manage HTTP request mappings and responses.
    - **Exception Handling**: Implement global exception handling for cleaner error management.
- For an architectural overview, refer to internal documentation and guides that explain the layered structure, focusing on components like Hibernate ORM and controller roles.

### **Building and Dockerizing the Application**

1. **Project Compilation**:
    - Use Maven to build the project. Execute **`./mvnw clean package`** on Windows or **`mvn clean package`** on Linux to compile the application and generate an executable JAR file.
    - Execute the generated jar using java.
    - `mvn spring-boot:run`  to the springboot application
2. **Docker Integration**:
    - Dockerize the Spring Boot application following instructions from [https://www.geeksforgeeks.org/dockerize-spring-boot-application-with-postgressql/](https://www.geeksforgeeks.org/dockerize-spring-boot-application-with-postgressql/).
    - Build the Docker image using:
        
        ```bash
        
        docker build -t spring_crud_app:latest .
        ```
        
    - Run the application within a Docker container to ensure isolation and ease of deployment:
        
        ```bash
        docker run -d -p 8080:8080 --name my_spring_app spring_crud_app:latest
        ```
        
    - Manage Docker images efficiently by tagging and pushing them to a registry for accessibility:
        
        ```bash
        docker tag spring_crud_app:latest your_docker_hub_account/spring_crud_app:latest
        docker push your_docker_hub_account/spring_crud_app:latest
        ```
        