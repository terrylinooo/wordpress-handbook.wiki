Apache 設定

```
<VirtualHost 127.0.0.10:80>
    ServerAdmin webmaster@wp.local
    DocumentRoot "C:/xampp/htdocs/wordpress"
    ServerName wp.local
    ErrorLog "logs/wp.local-error.log"
    CustomLog "logs/wp.local-access.log" common
</VirtualHost>
```

Vagrantfile

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"
  config.vm.network "private_network", ip: "192.168.33.10"
  config.vm.synced_folder "./wordpress", "/var/www/html"
  config.vm.provider "virtualbox" do |vb|
    vb.memory = "1024"
    vb.gui = true
  end

  config.vm.provision "shell", inline: <<-SHELL
    apt update
    apt install -y apache2 php php-mysql mysql-server
    wget -c https://wordpress.org/latest.tar.gz
    tar -xvf latest.tar.gz
    cp -r wordpress/* /var/www/html/
    chown -R www-data:www-data /var/www/html/
    rm /var/www/html/index.html
    a2enmod rewrite
    service apache2 restart

    sudo mysql -u root <<-EOF
CREATE DATABASE wordpress;
CREATE USER 'wordpressuser'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wordpressuser'@'localhost';
FLUSH PRIVILEGES;
EOF

  SHELL
end
```