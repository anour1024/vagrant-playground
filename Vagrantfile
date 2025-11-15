# -*- mode: ruby -*-
# vi: set ft=ruby :

# All Vagrant configuration is done below. The "2" in Vagrant.configure
# configures the configuration version (we support older styles for
# backwards compatibility). Please don't change it unless you know what
# you're doing.
Vagrant.configure("2") do |config|
  # Install the libvirt provider plugin
  config.vagrant.plugins = ["vagrant-libvirt"]

  # SSH configuration
  # config.ssh.private_key_path = "~/.ssh/vagrant"
  # Disable deprecated key algorithms
  # config.ssh.disable_deprecated_algorithms = true

  config.vm.define "gitlab" do |gitlab|
    gitlab.vm.box = "generic/ubuntu2204"
    gitlab.vm.hostname = "gitlab.local"

    gitlab.vm.disk :disk, size: "60GB", primary: true
    gitlab.vm.provider "libvirt" do |libvirt|
      libvirt.driver = "qemu"
      libvirt.cpus = 4
      libvirt.memory = 4096
      libvirt.storage :file, :size => '60G', :type => 'qcow2',
       :bus => 'virtio', :device => 'vdb'
    end
    
    # Create a forwarded port mapping which allows access to a specific port
    # within the machine from a port on the host machine. In the example below,
    # accessing "localhost:8080" will access port 80 on the guest machine.
    # NOTE: This will enable public access to the opened port
    # gitlab.vm.network "forwarded_port", guest: 80, host: 8080

    # Create a private network, which allows host-only access to the machine
    # using a specific IP.
    gitlab.vm.network :private_network, ip: "192.168.121.10", 
      libvirt__netmask: "255.255.255.0",
      libvirt__network_name: "vagrant-libvirt", 
      libvirt__dhcp_enabled: true
    # Create a public network, which generally matched to bridged network.
    # Bridged networks make the machine appear as another physical device on
    # your network.
    # gitlab.vm.network "public_network"

    # Share an additional folder to the guest VM. The first argument is
    # the path on the host to the actual folder. The second argument is
    # the path on the guest to mount the folder. And the optional third
    # argument is a set of non-required options.
    # gitlab.vm.synced_folder "../data", "/vagrant_data"

    # Provider-specific configuration so you can fine-tune various
    # backing providers for Vagrant. These expose provider-specific options.
    # Example for VirtualBox:
    #
    # gitlab.vm.provider "virtualbox" do |vb|
    #   # Display the VirtualBox GUI when booting the machine
    #   vb.gui = true
    #
    #   # Customize the amount of memory on the VM:
    #   vb.memory = "1024"
    # end
    #
    # View the documentation for the provider you are using for more
    # information on available options.

    # Enable provisioning with a shell script. Additional provisioners such as
    # Ansible, Chef, Docker, Puppet and Salt are also available. Please see the
    # documentation for more information about their specific syntax and use.
    # gitlab.vm.provision "shell", inline: <<-SHELL
    #   apt-get update
    #   apt-get install -y apache2
    # SHELL
  end
end
