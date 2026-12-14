Vagrant.configure("2") do |config|
  # Конфігурація першої віртуальної машини (Ubuntu 22.04 Bento)
  config.vm.define "main_ubuntu" do |web_node|
    web_node.vm.box = "bento/ubuntu-22.04"
    web_node.vm.hostname = "ubuntu-bento-host"

    # Налаштування мережі (приватна IP-адреса)
    web_node.vm.network "private_network", ip: "192.168.56.20"

    web_node.vm.provider "virtualbox" do |vb|
      vb.name = "Node1_Ubuntu_Bento"
      vb.memory = 2048
      vb.cpus = 2
    end
  end

  # Конфігурація другої віртуальної машини (Debian 12)
  config.vm.define "backup_debian" do |db_node|
    db_node.vm.box = "debian/bookworm64"
    db_node.vm.hostname = "debian-db-host"

    # Налаштування мережі (приватна IP-адреса)
    db_node.vm.network "private_network", ip: "192.168.56.21"

    db_node.vm.provider "virtualbox" do |vb|
      vb.name = "Node2_Debian_Bookworm"
      vb.memory = 1024
      vb.cpus = 1
    end
  end
end
