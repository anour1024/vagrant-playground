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

    # SSH configuration
    # gitlab.ssh.disable_deprecated_algorithms = true

    gitlab.vm.provider "libvirt" do |libvirt|
      libvirt.driver = "kvm"
      libvirt.cpus = 2
      libvirt.memory = 4096
      # Configure CPU mode to match the host CPU for maximum performance
      libvirt.cpu_mode = "host-passthrough"

      # The storage pool must exist prior to creating the disk
      # virsh -c qemu:///system
      # virsh # pool-define-as vagrant dir --target /data/vagrant
      # virsh # pool-start vagrant
      # virsh # pool-autostart vagrant
      libvirt.storage_pool_name = "vagrant"

      libvirt.storage :file, :size => '80G', :type => 'qcow2',
        :bus => 'virtio', :device => 'vdb', :name => 'gitlab_data'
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

    # Enable provisioning with a shell script. Additional provisioners such as
    # Ansible, Chef, Docker, Puppet and Salt are also available. Please see the
    # documentation for more information about their specific syntax and use.
    # gitlab.vm.provision "shell", inline: <<-SHELL
    #   apt-get update
    #   apt-get install -y apache2
    # SHELL
  end
end
