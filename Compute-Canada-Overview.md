# Compute Canada Guide
This is an guide help you to use Compute Canada resources.

The video [here](https://www.youtube.com/watch?v=JFFlkPrGFbM&list=WL&index=1&t=854s) is also really helpful.

# Overview
There are two clouds, **Graham Cloud** and **East Cloud**.

Here is an map of the two Clouds:

![ComputeCanada Instance Diagram.pdf](https://github.com/CharlesXu123/mediacat/files/7832381/ComputeCanada.Instance.Diagram.pdf)

1. ### Graham Cloud
Graham Cloud is the bigger one among two.
Access Graham Cloud [here](https://graham.cloud.computecanada.ca/)
  - Login id: pazaleja
  - Pwd: VyZ1hnmlCVjNaKxy



<img width="493" alt="Screen Shot 2022-01-08 at 11 14 42 PM" src="https://user-images.githubusercontent.com/78982364/148669191-83529f9f-33eb-4aa4-a6d7-57392e3c4d2c.png">

This Cloud can have **maximum 10 instances** (*if there is enough VCPUs & RAM left*), **64 VCPUs**, **240GB RAM**, and **11.7TB volume**

Now it have only one instance - **RefactoredMediacat**. It take 40 VCPUs and all 240GB RAM. **So there are 24 unused VCPUs**.



2. ### East Cloud
Access East Cloud [here](https://east.cloud.computecanada.ca/)
  - Login id: pazaleja
  - Pwd: VyZ1hnmlCVjNaKxy
  
<img width="510" alt="Screen Shot 2022-01-08 at 11 24 26 PM" src="https://user-images.githubusercontent.com/78982364/148669363-311fbdf8-2908-416e-8757-0d7b8794bc03.png">

This Cloud can have **maximum 3 instances** (*if there is enough VCPUs & RAM left*), **12 VCPUs**, **45GB RAM**, and **1000GB volume**

Now it have three instances - **Instance1, 2 & 3**. Each takes 4 VCPUs and 15GB RAM. 

## Instance
This is the **RefactoredMediacat** instance in **Graham Cloud**. As an example to demonstrate useful information about instance.

<img width="977" alt="Screen Shot 2022-01-08 at 11 29 13 PM" src="https://user-images.githubusercontent.com/78982364/148669483-e3e5431b-6c24-4d10-95de-960e02bd669d.png">

- ### IP Address 
  You want to access the instance use the **second address** `199.241.167.146` under **IP Address** with `SSH root@199.241.167.146`
  
  The first address `192.168.2.88` is for internal communication.
  
  More information can be found [here](https://github.com/UTMediaCAT/mediacat-docs/wiki/Setting-up-SSH)

- ### Flavor 
  Looking at `p40-240gb` under **Flavor**. 40 means this instance get **40 VCPUs** and 240gb means it use **240GB RAM**. 
  
  You can choose the flavor when set up the instance.
  
  Notice you cannot choose flavor use more VCPUs or RAM than VCPUs and RAM left in your Cloud.
