#AWS Hosting

Our decision to host the SweetCooking.me dynamic website on AWS was based on the fact that it's more commonly used in industry and a few of our team members already had some familiarity using it.  We followed Amazon's online guides for setting up the server and another online tutorial on how to best configure our server to host the SweetCooking.me website.

##Creating an AWS EC2 Instance

1. Go to aws.amazon.com and create an account.

2. Once you have created an account, go to your EC2 console at console.aws.amazon.com/ec2

3. Select Launch Instance from the console dashboard.

4. Choose Ubuntu as your Amazon Machine Image.

5. Select the t2.micro plan.

6. Proceed with the default options, making sure to either use the key pair generated with your account or generating a new key pair when prompted.

7. At the end, select Launch Instance to run the AWS instance.

- Create AWS EC2 instance
  - Ubuntu with t2.micro plan
  - Added public port 80 for public HTTP access
  - Downloaded RSA private key for ssh access to machine

- We can now connect to our server via ssh!  

##Configuring EC2 to Host a Flask Application

1. SSH into your instance using the appropriate keys.

2. Install the Apache Webserver and mod_wsgi  
>     $ sudo apt-get update
>     $ sudo apt-get install apache2
>     $ sudo apt-get install libapache2-mod-wsgi

3. Install Flask
>     $ sudo apt-get install python-pip
>     $ sudo pip install flask

4. Create a directory for the flask app
>     $ mkdir ~/flaskapp
>     $ sudo ln -sT ~/flaskapp /var/www/html/flaskapp

5. Clone the git repo in the newly created directory

6. Start the apache2 server

- Configure EC2 server to host a flask application
  - Install apache2 web server
  - Change apache2 config file to point to local directory that our flask app will run in
  - Install python-pip
  - Install flask
  - Clone git repo onto our EC2 server
  - Move flask application into local directory that apache2 server is pointing to
  - Start apache2 server
  - Website is up and running!!!

##Resolving a Domain Name to the EC2 Instance

1. Go to namecheap.com and make an account for a free domain name.

2. Use Amazon Route53 to map the IP address of the EC2 instance to the domain name

- Resolve SweetCooking.me domain name to IP address of our server
  - Used Namecheap.com to acquire a free domain name
  - Used Amazon Route53 to map the IP address of the server to the domain name


Read the full tutorials for [AWS](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html) and [EC2 server setup](http://www.datasciencebytes.com/bytes/2015/02/24/running-a-flask-app-on-aws-ec2/) 