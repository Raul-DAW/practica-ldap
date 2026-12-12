Vagrant.configure("2") do |cfg|
  cfg.vm.box = "debian/bookworm64"
  cfg.ssh.insert_key = false

  cfg.vm.define "dns" do |dns|
    dns.vm.hostname = "dns.raul.test"
    dns.vm.network :private_network, ip: "192.168.57.5"
    dns.vm.provision :ansible_local do |ansible|
      ansible.playbook = "dns-playbook.yml"
    end
  end

  cfg.vm.define "negocio" do |negocio|
    negocio.vm.hostname = "negocio.raul.test"
    negocio.vm.network :private_network, ip: "192.168.57.7"
    negocio.vm.provision :ansible_local do |ansible|
      ansible.playbook = "negocio-playbook.yml"
    end
  end

  cfg.vm.define "ldap" do |ldap|
    ldap.vm.hostname = "ldap.raul.test"
    ldap.vm.network :private_network, ip: "192.168.57.8"
    ldap.vm.provision :ansible_local do |ansible|
      ansible.playbook = "ldap-playbook.yml"
    end
  end
end