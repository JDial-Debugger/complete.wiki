# AWS Deployment 
Note, this requires an AWS account, and this page is for creating your own EC2 instance on the cloud.
For deploying to Matt's instance, contact Matt at kramer22@wisc.edu to get permissions.

To deploy on AWS, edit VagrantFile to contain:

`require 'vagrant-aws'

Vagrant.configure(2) do |config|
  config.vm.define "aws", autostart: false do |aws_vm|
    aws_vm.vm.box = 'dummy'
    aws_vm.vm.provider 'aws' do |aws, override|
      aws.access_key_id = ENV['AWS_ACCESS_KEY_ID']
      aws.secret_access_key = ENV['AWS_SECRET_ACCESS_KEY']
      aws.keypair_name = '<keypair name>'
      aws.instance_type = "t2.micro"
      aws.region = 'us-east-1'
      aws.ami = 'ami-06b5810be11add0e2'
      aws.security_groups = ['launch-wizard-1']
      override.ssh.username = 'ubuntu'
      override.ssh.private_key_path = '</home/secret_folder/key path>'
    end
  end

end
`
You may need to change some of these values in the Vagrant file depending on your AWS EC2 instance.

You will also need to set the following environmental variables to your secret key info provided from AWS:
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY

You will also want to make sure these environmental variables persist past shutting you machine off:
Enter:
`vim /etc/environment`
then add at the end of the file (enter your key data in here):
AWS_ACCESS_KEY_ID="0000000"
AWS_SECRET_ACCESS_KEY="0000000"
Then reload the file:
`touch /etc/environment`

### Now you're ready to put JDial on the cloud
If your EC2 instance is stopped, just navigate to anywhere in the JDial directory and enter:
`vagrant up`
To sync the EC2 instance's files with the files on your machine (i.e. deploy) enter:
`vagrant rsync`
To ssh to your instance, you can either follow the direction given by AWS, or simply enter:
`vagrant ssh`

### Booting the Server on AWS
Make sure you have the proper permissions setup in AWS for the port the server runs on (5000 at this time). 
1. ssh to your instance (see above) and navigate to /vagrant directory
2. Enter: `sh boot.sh` and the server should now be running on the cloud

### Troubleshooting errors on the cloud
If you are having troubles with running JDial on the cloud and it works fine on your machine, try the following:
1. Ssh to the AWS instance and compile all your assets on the cloud
    a. go to /vagrant/backend/suggest and enter `make`
    b. go to /vagrant/backend/trace and enter `make`
    c. go to /vagrant/frontend and enter `gulp build`   
2. If you're getting some VM Disconnected Java exception when generating a trace, give your instance some more time and try again, this is an issue with the JDI VM taking a while to boot up. 