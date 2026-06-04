Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"

  config.vm.define "db" do |db|
    db.vm.hostname = "moodle-db"
    db.vm.network "private_network", ip: "192.168.56.11"
    db.vm.provider "virtualbox" do |vb|
      vb.name = "Moodle-DB-Server"
      vb.memory = "1024"
    end
    
    db.vm.provision "ansible" do |ansible|
      ansible.playbook = "ansible/db.yml"
    end
  end

  config.vm.define "web1" do |web1|
    web1.vm.hostname = "moodle-web1"
    web1.vm.network "private_network", ip: "192.168.56.12"
    web1.vm.provider "virtualbox" do |vb|
      vb.name = "Moodle-Web-Node-1"
      vb.memory = "1536"
    end

    web1.vm.provision "ansible" do |ansible|
      ansible.playbook = "ansible/app.yml"
    end
  end

  config.vm.define "web2" do |web2|
    web2.vm.hostname = "moodle-web2"
    web2.vm.network "private_network", ip: "192.168.56.13"
    web2.vm.provider "virtualbox" do |vb|
      vb.name = "Moodle-Web-Node-2"
      vb.memory = "1536"
    end

    web2.vm.provision "ansible" do |ansible|
      ansible.playbook = "ansible/app.yml"
    end
  end

  config.vm.define "lb" do |lb|
    lb.vm.hostname = "moodle-lb"
    lb.vm.network "private_network", ip: "192.168.56.14"
   
    lb.vm.network "forwarded_port", guest: 80, host: 8080
    
    lb.vm.provider "virtualbox" do |vb|
      vb.name = "Moodle-Load-Balancer"
      vb.memory = "512" 
    end

    lb.vm.provision "ansible" do |ansible|
      ansible.playbook = "ansible/lb.yml"
    end
  end
end