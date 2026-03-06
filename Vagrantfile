# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  config.vm.box = "rockylinux/9"

  # Nodo Control (Ansible)
  config.vm.define "control" do |control|
    control.vm.hostname = "control.vortizz.local"
    control.vm.network "private_network", ip: "192.168.40.5", virtualbox__intnet: "vortizz_net"
    control.vm.provider "virtualbox" do |vb|
      vb.memory = "1024"
    end
    control.vm.provision "shell", inline: <<-SHELL
      dnf install -y epel-release
      dnf install -y ansible git sshpass
    SHELL
  end

  # Nodo Servidor (DNS y DHCP)
  config.vm.define "server" do |server|
    server.vm.hostname = "server.vortizz.local"
    server.vm.network "private_network", ip: "192.168.40.254", virtualbox__intnet: "vortizz_net"
    server.vm.provider "virtualbox" do |vb|
      vb.memory = "1024"
    end
  end

  # Nodo Cliente (Tomará IP del pool 192.168.40.100-110)
  config.vm.define "client" do |client|
    client.vm.hostname = "client"
    client.vm.network "private_network", type: "dhcp", virtualbox__intnet: "vortizz_net"
    client.vm.provider "virtualbox" do |vb|
      vb.memory = "512"
    end
  end
end
