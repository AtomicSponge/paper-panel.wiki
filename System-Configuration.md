# wip

### **Assumes Paper is already installed and running as a service.  See [running Paper with systemd](https://github.com/AtomicSponge/paper-systemd) for configuration steps.**

Create a service account:

```
sudo useradd -m -r paperpanel
sudo passwd paperpanel
```

Install server in:
`/home/minecraft/paper/server.jar`

Create group `mcserv`, add both users
```
sudo groupadd mcserv
sudo usermod -a -G mcserv minecraft
sudo usermod -a -G mcserv paperpanel
```

```
sudo chgrp -R mcserv /home/minecraft/paper
sudo chmod -R g+rwx /home/minecraft/paper
```

May also need to set exec on other folders:
```
sudo chmod +x /home/minecraft
sudo chmod +x /home/minecraft/paper
```
Allow paperpanel account to control service:

```
sudo touch /usr/share/polkit-1/rules.d/systemd-minecraft.rules
sudo nano /usr/share/polkit-1/rules.d/systemd-minecraft.rules
```

```
polkit.addRule(function(action, subject) {
  if (action.id == "org.freedesktop.systemd1.manage-units" &&
    action.lookup("unit") == "minecraft.service" &&
    subject.user == "paperpanel") {
    return polkit.Result.YES;
  } 
});
```