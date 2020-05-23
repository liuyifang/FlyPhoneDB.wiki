```bash
chmod 400 shiny-key.pem

ssh -i "shiny-key.pem" ubuntu@ec2-18-209-225-54.compute-1.amazonaws.com

# yifang@Yifangs-MacBook-Pro .ssh % c config 
HOST shiny
     HOSTNAME ec2-18-209-225-54.compute-1.amazonaws.com
     User ubuntu
     IdentityFile /Users/yifang/.ssh/shiny-key.pem

ssh shiny

sudo apt-get update

sudo apt-get install r-base

sudo su - \
-c "R -e \"install.packages('shiny', repos='https://cran.rstudio.com/')\""

sudo apt-get install gdebi-core
wget https://download3.rstudio.org/ubuntu-14.04/x86_64/shiny-server-1.5.13.944-amd64.deb
sudo gdebi shiny-server-1.5.13.944-amd64.deb

# https://docs.rstudio.com/shiny-server/
# Shiny Server Professional v1.5.13 Administrator's Guide
sudo nano /etc/shiny-server/shiny-server.conf

# Disappearing shiny server log 
preserve_logs true;

sudo systemctl restart shiny-server

cd /srv/shiny-server

# sudo mv ~/CLP .

sudo git clone git://github.com/liuyifang/CLP.git

sudo git pull

sudo chown -R shiny:shiny CLP

# debug
sudo cat /var/log/shiny-server/*.log

sudo apt-get install libcurl4-openssl-dev

$ sudo su - shiny
$ R
> install.packages("shinythemes")

Would you like to create a personal library
~/R/x86_64-pc-linux-gnu-library/3.4
to install packages into?  (y/n) y

# R package install dplyr on AWS t2.micro freezing
The issue was that the t2.micro did not have the power to install the dependencies for the script.
It's a lot easier to simply change the instance type than to create a snapshot - see this video - youtube.com/watch?v=KongDsEdboA
```

### Reference
1. [How to deploy Shiny Server with AWS](https://www.youtube.com/watch?v=0h9VOQZX6QM)
2. [Disappearing shiny server log](https://stackoverflow.com/questions/42481165/disappearing-shiny-server-log)
3. [R package install dplyr on AWS t2.micro freezing](https://stackoverflow.com/questions/43715823/r-package-install-dplyr-on-aws-t2-micro-freezing)