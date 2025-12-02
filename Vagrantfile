Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/bionic64"

  # USE PORT FORWARDING INSTEAD OF PRIVATE NETWORK
  # This avoids Windows firewall issues with host-only adapters
  config.vm.network "forwarded_port", guest: 80, host: 8081

  config.vm.provision "shell", inline: <<-SHELL
    sudo apt-get update
    sudo apt-get install -y apache2
    echo "Hello from Vagrant Git Lab" | sudo tee /var/www/html/index.html
  SHELL
end
