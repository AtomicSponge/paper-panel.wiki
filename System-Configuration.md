### **Assumes Paper is already installed and running as a service.  See [running Paper with systemd](https://github.com/AtomicSponge/paper-systemd) for configuration steps.**
<sub>**If your configuration is different you will need to adjust the steps below accordingly.**</sub>

First create a new user for the service account called `paperpanel`:
```
sudo useradd -m -r paperpanel
sudo passwd paperpanel
```

Create a group `mcserv`, add both users `minecraft` and `paperpanel` to the group:
```
sudo groupadd mcserv
sudo usermod -a -G mcserv minecraft
sudo usermod -a -G mcserv paperpanel
```

Set group ownership on the `/home/minecraft/paper` folder and set the group permissions:
```
sudo chgrp -R mcserv /home/minecraft/paper
sudo chmod -R g+rwx /home/minecraft/paper
```

Set exec on permissions on the `/home/minecraft/paper` and it's home folder:
```
sudo chmod +x /home/minecraft
sudo chmod +x /home/minecraft/paper
```

Allow `paperpanel` account to control the systemd service by creating a polkit rule:
```
sudo touch /usr/share/polkit-1/rules.d/systemd-minecraft.rules
```

Open the file for editing:
```
sudo nano /usr/share/polkit-1/rules.d/systemd-minecraft.rules
```

Enter the following and then save the file:
```
polkit.addRule(function(action, subject) {
  if (action.id == "org.freedesktop.systemd1.manage-units" &&
    action.lookup("unit") == "minecraft.service" &&
    subject.user == "paperpanel") {
    return polkit.Result.YES;
  } 
});
```