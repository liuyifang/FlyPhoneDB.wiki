```bash
ssh -i "shiny-key.pem" ubuntu@18.212.10.215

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

cd /srv/shiny-server

sudo mv ~/CLP .

sudo cat /var/log/shiny-server/*.log

$ sudo su - shiny
$ R
> install.packages("shinythemes")

sudo systemctl restart shiny-server

http://18.212.10.215/CLP/

```