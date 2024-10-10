AWS EC2 Instance Creation
**1.  Go to **Amazon WebService Console****
***
<img width="1470" alt="Screenshot 2024-10-09 at 9 56 28 PM" src="https://github.com/user-attachments/assets/2cbe691d-cf0d-45aa-8ee9-f6351d14a9f6">

**2. Go to EC2 and Launch Instance with**
***
* Choose Ubuntu as OS Image
<img width="676" alt="Screenshot 2024-10-09 at 10 12 31 PM" src="https://github.com/user-attachments/assets/8335ead2-8d11-4e28-914e-461607cbb410">

* Select Instance type (i.e. t4g.nano) and Create Key pair name 
<img width="676" alt="Screenshot 2024-10-09 at 10 13 53 PM" src="https://github.com/user-attachments/assets/44370fb4-228b-428a-8e2e-796535d29d72">


* In Network Setting : Allow HTTP traffic from the internet(To setup an endpoint)
<img width="676" alt="Screenshot 2024-10-09 at 10 15 06 PM" src="https://github.com/user-attachments/assets/13f96dc1-2eac-4e12-abd6-e9d09f83f88a">

**3.Connect EC2 Instance from your Terminal using given command in Connect**
***
<img width="676" alt="Screenshot 2024-10-09 at 10 19 43 PM" src="https://github.com/user-attachments/assets/3a1eb30b-e82e-4a36-a73d-69081a6d63fc">

i.e`ssh -i "key1.pem" ubuntu@ec2-54-221-29-57.compute-1.amazonaws.com`
 
**4.Install Docker on EC2 and Start the Service :**
***
`
sudo yum update -y
sudo yum install docker -y
sudo service docker start
`
***
**5.Pull your Docker Image and run the Container**
`
docker pull your-dockerhub-username/your-image-name
docker run -d -p 80:3000 your-dockerhub-username/your-image-name
`
6.Go to EC2 Instance Description and Copy the Public IPv4 address and run on browser
<img width="1314" alt="Screenshot 2024-10-09 at 10 49 24 PM" src="https://github.com/user-attachments/assets/46dc85f5-3012-4916-a110-aa0eb6eb4d95">
<img width="1314" alt="Screenshot 2024-10-09 at 10 51 27 PM" src="https://github.com/user-attachments/assets/18ab88f4-a660-4473-a4c3-8538dc7cebe2">

