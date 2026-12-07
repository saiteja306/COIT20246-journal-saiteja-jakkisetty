
## Task 1: Knowledge Test

![Test SS](./images/week2-task1-ss1.png)

## Task 2: Computer Information View

To validate the OS version, disk size, and CPU, the below screenshot executing the PowerShell commands from the home directory (C:\Users\jakki). In GitHub’s images folder, the space-free screenshots are stored. With predefined units and bytes, it saves the values in the appropriate format in the week02.md file. 

![My PC Info](./images/week2-task2-ss1.png)

This screenshot indicates the PowerShell output about the results for an ASUS TUF Gaming F15 laptop with 8 GiB of RAM and an Intel Core i5-10300H CPU. 

![My PC Info](./images/week2-task2-ss2.png)

This screenshot shows the continuation of Get-ComputerInfo output with 8 logical processors and 4 cores. 

![My PC Info](./images/week2-task2-ss3.png)

This screenshot indicates the physical memory address from the PowerShell command. At the same time, some additional commands are still missing, including OS version and disk size descriptions in this case. 

![My PC Info](./images/week2-task2-ss4.png)

## Task 3: Deploy a Linux Web Server in VirtualBox

Boot Manager is found from the boot screen. While initiating the linux machine it displayed the boot manager and
its version.

Commands used to find the kernel are 

uname -r

cat /proc/version

### Boot Manager & Kernel 

As the boot manager, the very important tool GRUB2 is used for the x86 OpenWrt appliance in VirtualBox. It is addressed shortly after VM startup. The Linux Kernel is loaded here (it checks the right version through boot logs or uname -r in the console, and versions differ by appliance construction).

### My Description 

Inside the host machine, the VMs (Virtual Machines) is made that is referred to as the desktop software. Hence, I can execute separate operating systems protectively. For network and router appliances, OpenWrt is identified as a lightweight Linux OS implemented primarily. It provides flexible networking tools and a web interface. 

### AI Description

<img width="940" height="218" alt="image" src="https://github.com/user-attachments/assets/d1c1f90b-1206-4695-9817-f9ce8c4d285c" />

### Comparison 
Because of the AI phrasing is fairly impactful and indicates firmware, both my and the AI's summaries that illustrate short and virtualisation networking vividly. Here, my description demonstrates the web interface and safe testing vividly. 


## Task 4: Browse to OpenWRT Websites

The displayed screenshot indicates the default OpenWrt example webpage linked at the source address of 192.168.56.2.

![OpenWRT Pages](./images/week2-task4-ss1.png)

The screenshot indicates the Intel i5-10300H CPU, Linux kernel 5.10.161, and OpenWrt 22.03.3 in LuCI System Status. 

![OpenWRT Pages](./images/week2-task4-ss2.png)

This screenshot indicates the storage and memory descriptions in detail. Here, 102.33 MiB storage in total and 106.46 MiB total in memory. 

![OpenWRT Pages](./images/week2-task4-ss3.png)

This screenshot shows that the DNS is 192.168.1.1, Gateway 10.0.3.2., and 10.0.3.15/24 from the captured IPv4 Upstream network settings. 

![OpenWRT Pages](./images/week2-task4-ss4.png)

