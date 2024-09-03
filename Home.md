# Welcome to the spring_crud_app wiki!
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