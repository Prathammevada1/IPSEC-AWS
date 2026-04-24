# IPSEC-AWS
So i have made an ipsec tunnel between two instance ec2 which are used as gateway 
in their own subnet.I have provided the ipsec.conf file for configuration and
you need to disable source/destinaition check in aws and make security group rules
to allow ssh from your ip,udp on port 500.udp on port 4500 for NAT-T.By default
the ESP header encrypts the data and doesnt have an destination port NAT-T provides
it port for NAT translation on the other side.


#Download strong swan
sudo apt update
sudo apt install strongswan strongswan-pki -y
# On both gateways-This enables ip forwaring
echo "net.ipv4.ip_forward = 1" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p

You have to ass the ipsec conf in /etc/ipsec.conf and also to add your PSK
in /etc/secrets

#To make NAT forwarding in  gateways
sudo iptables -t nat -A POSTROUTING -s 10.0.1.0/24 -d 10.0.2.0/24 -j MASQUERADE

#To start tunnel
sudo ipsec restart
sudo ipsec up site-to-site

#To verify ipsec
sudo ipsec status
