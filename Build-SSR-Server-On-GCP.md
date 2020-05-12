## Build SSR Server On GCP

### Description
This script can help you to build SSR Server with GCP easily, just follow the step

### Requirement
- Some Linux skill

### Step
1. Modify firewall rule  
Let's modify the firewall rules at very first, to avoid any unnecessary trouble.  
[Google Cloud Platform VPC](https://console.cloud.google.com/networking/firewalls/list)  
![](https://i.imgur.com/IZSVI7A.png)

2. Click **`Create Firewall`** Rule and follow the settings below:  
![](https://i.imgur.com/QUAuf8k.png)
**Note : The IP address range is `0.0.0.0/0`, don't write it wrong.**  
![](https://i.imgur.com/bH24Z4M.png)

3. Create Instance  
[Create Instance](https://console.cloud.google.com/compute/instances)  
Click **`Create`**, and select the region that you want to choose  
**Warning : The region you choose might include other costs**  
Then change **`Machine Type`** into **`f1-micro`**, or you can select other type if you want  
![](https://i.imgur.com/qsr2Iqn.png)
Select **`Debian 10`** with `10GB Standard Disk` for **`Boot Disk`**  
Then check the both boxes for firewall, and click `Management`  
![](https://i.imgur.com/Ps9Xvcb.png)
Change `Network interface`  
![](https://i.imgur.com/Lkt7999.png)
Click **`External IP`** and create Static IP  
![](https://i.imgur.com/wdR5xay.png)  
![](https://i.imgur.com/AIuz1vB.png)  
![](https://i.imgur.com/jFYrmqw.png)

4. Install SSR Server
Now we have an instance for SSR Server, let's continue building it  
You can use other terminal tool to connect GCP, here we use GCP SSH Console to manage it  
![](https://i.imgur.com/NfSKU2K.png)  

Install `wget`  
```bash
sudo apt-get install wget
```

If you haven't set password for **`root`** user, you should set it first  
```bash
sudo passwd
```

Then switch user to **`root`**  
```bash
su root
```

Set up **`BBR`**
When finished, it will reboot in 5 minutes automatically
```bash
wget -N --no-cache --no-check-certificate https://raw.githubusercontent.com/carry0987/Linux-Script/master/BBR/bbr.sh && chmod +x bbr.sh && bash bbr.sh
```

Install SSR
```bash
wget -N --no-cache --no-check-certificate https://raw.githubusercontent.com/carry0987/Linux-Script/master/SSR/ssr.sh && chmod +x ssr.sh && bash ssr.sh
```

5. Finish

### Other
You can check the billing here  
[GCP-Billing](https://console.cloud.google.com/billing/)