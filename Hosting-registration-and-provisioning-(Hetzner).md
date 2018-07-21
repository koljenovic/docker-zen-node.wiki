Hosting your full node requires you to rent a VPS instance that will run the node and tracker software. You will have to register with a provider of your choice, I will show an example for [Hetzner](https://www.hetzner.com/cloud), as it is the most affordable option at the moment. Please don't use my ssh key if I will not be assisting you with your setup.

## Step 1. - Register
Register with https://www.hetzner.com/cloud and confirm the registration email, sometimes additional account verification is necessary and might take some time.

## Step 2. - Log in
After your registration is verified, log in to your console at https://console.hetzner.cloud/

## Step 3. - Choose project
Hetzner divides servers into projects, very similar to folders, you can choose the "Default" project for your nodes or create a new project. Open the project you chose.

![](https://mangefort.keybase.pub/zenodes/hetzner/provision/default_project.png)

## Step 4. - Add server
Click on the "Add Server" server button.

![](https://mangefort.keybase.pub/zenodes/hetzner/provision/add_server.png)

## Step 5. - Provision the server
Set up the server as shown in the image below. You can name your server any way you like or choose a location of your liking.

![](https://mangefort.keybase.pub/zenodes/hetzner/provision/server_config.png)

## Step 6. - Add SSH access key
Add your SSH keys to the server so you are able to access it without using a password, if somebody will be assisting you in setting up your node ask them to provide you with a key and add that key as well, you can add multiple keys. My SSH key is shown below and you will be copy-pasting in the dialog if I am assisting you with the setup.

![](https://mangefort.keybase.pub/zenodes/hetzner/provision/add_ssh_key.png)

> `ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQDphoOee+48YmYooh0MJLmphwIftt/L7i9bvlEp5e+Grc+G9VGaqEmrmLV+aB0DWQBUoh0brNw6xv9t/FmhpooYoTQGCmdH1Ymm5k9wU7nURW5spLfPFTc+MhUuFPi70KuPy+1uEiUp2bXnEmeVLSZsQ9cSTx2s60EGvOa76PjePLN/tB97MFY3kZG7tzKRraue2+iMAbVA55R7M0ENpeMYxBgWRoZ6ZTu4hmHx7ZIphrgkfWVDPVk0pEgQglOQHjJE9NXMHwz+l59ZJuhGsnnU3FlEDuNDS7l8xbVlXHCVa6bJ1V0c6EgpCNCGhBKi89cSDjAB+NB/DW0iV15IDnZw7eBpHMHbD685tWcfi+2nBBVh1TAoodn3fAUkTd8oc2gn+qF96Fy+Ue73TqZCaIYbrBl4AaAn4G1arkWwZE8YRr6D4ZP8s9B9twMwS7GUm+1Bt4qb8ckgjLyK+reRIdvxRVvHtvlAp1mQ1ofH3ABfnQNWO9pbm5qCS3TDs/9b/LV+qCtX+/I/lpVg6VgqVgOxyBXGwPt/442UqA3AnO/ffdgWPGzSO0aRMLw4gQ4R97uK6jeGJTPFVtXyeKP46w9UpggENfqqnLGPm+3wsv/OwYtmsr7jCH8SJBp2yblSKm4ow4BXt5sMIeUoqKqVNDOCmPdRhXBbtY5jf4WVscMT7w== koljenovic@dragon`

Your dialog will look like the following image:

![](https://mangefort.keybase.pub/zenodes/hetzner/provision/key_dialog.png)

After you have successfully added each key it will show up in red.

![](https://mangefort.keybase.pub/zenodes/hetzner/provision/key_added.png)

## Step 7. - Choose quantity and buy
Now that you have completed all the provisioning steps you have an option to choose to order one or multiple nodes at once, choose the quantity you want and preferably name your nodes something meaningful and easy to manage.

![](https://mangefort.keybase.pub/zenodes/hetzner/provision/qty.png)

Finally you can hit that "Create & Buy now" button to complete the process.

![](https://mangefort.keybase.pub/zenodes/hetzner/provision/buy_now.png)

## Step 8. - Choose quantity and buy
After a short while your nodes should be up and shown listed inside your project, use the displayed IP address to access your node or forward it to the person setting up your node.

![](https://mangefort.keybase.pub/zenodes/hetzner/provision/ip_address.png)