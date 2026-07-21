Vagrant.configure("2") do |config|
  config.vm.box = "generic/oracle9"

  # Define nodes with two separate network paths (subnets)
  nodes = {
    "dc-node1" => { "ip1" => "192.168.56.11", "ip2" => "192.168.70.11" },
    "dc-node2" => { "ip1" => "192.168.56.12", "ip2" => "192.168.70.12" }
  }

  nodes.each do |name, ips|
    config.vm.define name do |node|
      node.vm.hostname = name
      
      # Path 1 (Subnet 56)
      node.vm.network "private_network", ip: ips["ip1"], virtualbox__intnet: "storage_net1"
      # Path 2 (Subnet 70)
      node.vm.network "private_network", ip: ips["ip2"], virtualbox__intnet: "storage_net2"

      node.vm.provider "virtualbox" do |vb|
        vb.memory = "2048"
        vb.cpus = 2
        vb.customize ["modifyvm", :id, "--hwvirtex", "on"]
        vb.name = name

        # Inject an extra 10GB shared storage drive ONLY onto dc-node2 (the iSCSI target)
        if name == "dc-node2"
          shared_disk = File.join(File.dirname(__FILE__), 'shared_iscsi_disk.vdi')
          unless File.exist?(shared_disk)
            vb.customize ["createmedium", "disk", "--filename", shared_disk, "--size", 10240]
          end
          # Attach the disk to the storage controller (Port 1, Port 0 is the OS)
          vb.customize ["storageattach", :id, "--storagectl", "SATA Controller", "--port", "1", "--device", "0", "--type", "hdd", "--medium", shared_disk]
        end
      end
    end
  end
end
