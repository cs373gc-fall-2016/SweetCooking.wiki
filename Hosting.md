#AWS Hosting

Our decision to host the SweetCooking.me dynamic website on AWS was based on the fact that it's more commonly used in industry and a few of our team members already had some familiarity using it.  We followed Amazon's online guides for setting up the server and another online tutorial on how to best configure our server to host the SweetCooking.me website.

##Creating an AWS EC2 Instance

1. Go to aws.amazon.com and create an account.

2. Once you have created an account, go to your EC2 console at console.aws.amazon.com/ec2

3. Select Launch Instance from the console dashboard.

4. Choose Ubuntu as your Amazon Machine Image.

5. Select the t2.micro plan.

6. Add ssh port 20 private (for team configuration) and HTTP port 80 public access (for access via internet browser)

6. Proceed with the default options, making sure to either use the key pair generated with your account or generating a new key pair when prompted.

7. At the end, select Launch Instance to run the AWS instance.

##Configuring EC2 to Host a Flask Application

1. SSH into your instance using the appropriate keys.

2. Install the Apache Webserver and mod_wsgi  
>     $ sudo apt-get update
>     $ sudo apt-get install apache2
>     $ sudo apt-get install libapache2-mod-wsgi
>     Other settings to apache2 config file

3. Install Flask
>     $ sudo apt-get install python-pip
>     $ sudo pip install flask

4. Create a directory for the flask app
>     $ mkdir ~/flaskapp
>     $ sudo ln -sT ~/flaskapp /var/www/html/flaskapp

5. Clone the git repo in the newly created directory

6. Start the apache2 server

##Resolving a Domain Name to the EC2 Instance

1. Go to namecheap.com and make an account for a free domain name.

2. Use Amazon Route53 to map the IP address of the EC2 instance to the domain name

Read the full tutorials for [AWS](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html) and [EC2 server setup](http://www.datasciencebytes.com/bytes/2015/02/24/running-a-flask-app-on-aws-ec2/) 