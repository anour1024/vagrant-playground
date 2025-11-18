# -*- mode: ruby -*-
# vi: set ft=ruby :

# All Vagrant configuration is done below. The "2" in Vagrant.configure
# configures the configuration version (we support older styles for
# backwards compatibility). Please don't change it unless you know what
# you're doing.
Vagrant.configure("2") do |config|
  # Install the libvirt provider plugin
  config.vagrant.plugins = ["vagrant-libvirt", "vagrant-hosts"]

  config.vm.define "gitlab" do |gitlab|
    gitlab.vm.box = "bento/ubuntu-24.04"
    gitlab.vm.hostname = "gitlab.local"

    # SSH configuration
    # gitlab.ssh.disable_deprecated_algorithms = true

    gitlab.vm.synced_folder ".", "/vagrant", disabled: true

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
      libvirt.storage_pool_name = "vagrant-gitlab"

      libvirt.storage :file, :size => '80G', :type => 'qcow2',
        :bus => 'virtio', :device => 'vdb', :name => 'gitlab_data', allow_existing: true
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
      libvirt__dhcp_enabled: true,
      auto_config: true

    gitlab.vm.provision "ansible" do |ansible|
      ansible.playbook = "provisioning/gitlab.yml"
    end
  end

  config.vm.define "runner" do |runner|
    runner.vm.box = "bento/ubuntu-24.04"
    runner.vm.hostname = "runner.local"

    # SSH configuration
    # runner.ssh.disable_deprecated_algorithms = true

    runner.vm.synced_folder ".", "/vagrant", disabled: true

    runner.vm.provider "libvirt" do |libvirt|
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
      libvirt.storage_pool_name = "vagrant-gitlab"
      libvirt.storage :file, :size => '50G', :type => 'qcow2',
        :bus => 'virtio', :device => 'vdb', :name => 'runner_data', allow_existing: true
    end

    runner.vm.provision :hosts, :sync_hosts => true

    # Create a private network, which allows host-only access to the machine
    # using a specific IP.
    runner.vm.network :private_network, ip: "192.168.121.11",
      libvirt__network_name: "vagrant-libvirt",
      auto_config: true

    runner.vm.provision "ansible" do |ansible|
      ansible.playbook = "provisioning/runner.yml"
      ansible.limit = "all"
    end
  end

  config.vm.define "gitlab_https" do |gitlab_https|
    gitlab_https.vm.box = "bento/ubuntu-24.04"
    gitlab_https.vm.hostname = "gitlab.local"

    # SSH configuration
    # gitlab_https.ssh.disable_deprecated_algorithms = true

    gitlab_https.vm.synced_folder ".", "/vagrant", disabled: true

    gitlab_https.vm.provider "libvirt" do |libvirt|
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
      libvirt.storage_pool_name = "vagrant-gitlab"

      libvirt.storage :file, :size => '80G', :type => 'qcow2',
        :bus => 'virtio', :device => 'vdb', :name => 'gitlab_data', allow_existing: true
    end
    # Create a forwarded port mapping which allows access to a specific port
    # within the machine from a port on the host machine. In the example below,
    # accessing "localhost:8080" will access port 80 on the guest machine.
    # NOTE: This will enable public access to the opened port
    # gitlab.vm.network "forwarded_port", guest: 80, host: 8080

    # Create a private network, which allows host-only access to the machine
    # using a specific IP.
    gitlab_https.vm.network :private_network, ip: "192.168.121.13",
      libvirt__netmask: "255.255.255.0",
      libvirt__network_name: "vagrant-libvirt",
      libvirt__dhcp_enabled: true,
      auto_config: true

    gitlab_https.vm.provision "ansible" do |ansible|
      ansible.playbook = "provisioning/gitlab-https.yml"
    end
  end
end
