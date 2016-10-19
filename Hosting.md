#AWS Hosting

Our decision to host the SweetCooking.me dynamic website on AWS was based on the fact that it's more commonly used in industry and a few of our team members already had some familiarity using it.  We followed Amazon's online guides for setting up the server and another online tutorial on how to best configure our server to host the SweetCooking.me website.  The following are all of the steps we took to set everything up:

- Create AWS EC2 instance
  - Ubuntu with t2.micro plan
  - Added public port 80 for public HTTP access
  - Downloaded RSA private key for ssh access to machine

After this we were able to connect to our server via ssh!  

- Configure EC2 server to host a flask application
  - Install apache2 web server
  - Change apache2 config file to point to local directory that our flask app will run in
  - Install python-pip
  - Install flask
  - Clone git repo onto our EC2 server
  - Move flask application into local directory that apache2 server is pointing to
  - Start apache2 server
  - Website is up and running!!!

- Resolve SweetCooking.me domain name to IP address of our server
  - Used Namecheap.com to acquire a free domain name
  - Used Amazon Route53 to map the IP address of the server to the domain name


Read the full tutorials for [AWS](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html) and [EC2 server setup](http://www.datasciencebytes.com/bytes/2015/02/24/running-a-flask-app-on-aws-ec2/) 